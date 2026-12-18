# ODCDS reading guide

On-demand CDS: a request names a cluster Envoy doesn't have yet, the filter pauses the
request, Envoy fetches that one cluster over xDS, then resumes the request.

Read in this order. Stop at step 5 unless you need the xDS wire details. Links open at the
line in VS Code's Markdown preview (Ctrl+Shift+V). Line numbers are from 2026-12-18.

## 0. Big picture first

- [on_demand_updates_filter.rst](docs/root/configuration/http/http_filters/on_demand_updates_filter.rst): user-facing docs for the filter.
- [on_demand.proto `OnDemandCds`](api/envoy/extensions/filters/http/on_demand/v3/on_demand.proto#L28): the `odcds` config (`source`, `resources_locator`, `timeout`).

## Threading model (keep this in mind everywhere)

- Main thread: control plane. All xDS server communication (subscribe, receive, ACK/NACK),
  the cluster and listener maps, warming, health checks, admin. Its state has no locks.
- Workers: data plane. Each has its own event loop and handles its connections end to end:
  filter chains (like on_demand), load balancing, connection pools, proxying. They read
  config from read-only thread-local snapshots pushed by the main thread.
- Workers never talk to the xDS server, and never to each other. They only `post` tasks to the
  main thread, and the main thread `post`s results back (or uses `runOnAllThreads`).
- A worker only posts the first request for a cluster. Repeats on the same worker wait on
  `cdm_` (per-worker dedup). The main thread dedups across workers with
  `pending_cluster_creations_`, then answers all workers.
- Per-request state (the filter, its callbacks) lives on one worker. Callbacks are posted back
  to that worker's loop, so they never run in parallel with `decodeHeaders()`. Flags like
  `decode_headers_active_` guard against re-entry, not threads.
- The VHDS path uses the same pattern (`mainThreadDispatcher().post` in
  `route_config_update_receiver_impl.cc`, then `thread_local_dispatcher.post` back).

## 1. Filter: where the request pauses and resumes

File: [on_demand_update.cc](source/extensions/filters/http/on_demand/on_demand_update.cc)

- [`createDecodeHeadersBehavior`](source/extensions/filters/http/on_demand/on_demand_update.cc#L58): picks RDS-only or RDS+CDS. Calls `cm.allocateOdCdsApi(...)` with `OdCdsApiImpl::create` or `XdstpOdCdsApiImpl::create`.
- [`RdsCdsDecodeHeadersBehavior::decodeHeaders`](source/extensions/filters/http/on_demand/on_demand_update.cc#L32): route lookup, then the cluster step.
- [`handleOnDemandCds`](source/extensions/filters/http/on_demand/on_demand_update.cc#L209): returns early if the cluster exists. Otherwise sets `StopIteration` and calls `odcds.requestOnDemandClusterDiscovery(...)` (L237).
- [`onClusterDiscoveryCompletion`](source/extensions/filters/http/on_demand/on_demand_update.cc#L361): the callback. On `Available` it calls `recreateClusterInfo()`, then `continueDecoding()`.
- [`onDestroy`](source/extensions/filters/http/on_demand/on_demand_update.cc#L270): resets `cluster_discovery_handle_`, which cancels the callback.

## 2. Interfaces the filter talks to

File: [envoy/upstream/cluster_manager.h](envoy/upstream/cluster_manager.h)

- [`ClusterDiscoveryStatus`](envoy/upstream/cluster_manager.h#L98): `Missing`, `Timeout`, `Available`.
- [`ClusterDiscoveryCallback`](envoy/upstream/cluster_manager.h#L118): `std::function<void(ClusterDiscoveryStatus)>`.
- [`OdCdsApiHandle`](envoy/upstream/cluster_manager.h#L135) and its [`requestOnDemandClusterDiscovery`](envoy/upstream/cluster_manager.h#L159): what the filter holds and calls.
- [`OdCdsApi`](envoy/upstream/cluster_manager.h#L213): the xDS side, with `updateOnDemand(name)`.
- [`allocateOdCdsApi`](envoy/upstream/cluster_manager.h#L568): creates or reuses an `OdCdsApi` per config source.

## 3. Cluster manager: worker to main thread and back (core of ODCDS)

File: [cluster_manager_impl.cc](source/common/upstream/cluster_manager_impl.cc)

- [`OdCdsApiHandleImpl`](source/common/upstream/cluster_manager_impl.h#L508): thin handle, forwards to the cluster manager (`.h` L518-520).
- [`allocateOdCdsApi`](source/common/upstream/cluster_manager_impl.cc#L1795): one `OdCdsApi` per config source hash (`odcds_subscriptions_`).
- [`requestOnDemandClusterDiscovery`](source/common/upstream/cluster_manager_impl.cc#L1823): read this one closely.
  - Worker: adds the callback to the thread-local `cdm_` (L1829). If this worker already asked for the cluster, it stops there.
  - Main thread (`dispatcher_.post`, L1853): skips if the cluster already exists, is already pending (L1870), or is known missing. Otherwise calls `odcds->updateOnDemand(name)` (L1898) and starts the timeout timer.
- [`notifyMissingCluster`](source/common/upstream/cluster_manager_impl.cc#L1914) / [`notifyExpiredDiscovery`](source/common/upstream/cluster_manager_impl.cc#L1919) → [`notifyClusterDiscoveryStatus`](source/common/upstream/cluster_manager_impl.cc#L1924): sends `Missing` or `Timeout` to every worker (`cdm_.processClusterName`, L1950).
- [`postThreadLocalClusterUpdate`](source/common/upstream/cluster_manager_impl.cc#L1330): when the cluster is ready, clears `pending_cluster_creations_` (L1369) and pushes it to workers.

## 4. Per-worker callback bookkeeping

File: [cluster_discovery_manager.cc](source/common/upstream/cluster_discovery_manager.cc), class at [`.h` L39](source/common/upstream/cluster_discovery_manager.h#L39)

- [constructor](source/common/upstream/cluster_discovery_manager.cc#L30): registers for "cluster added" on the worker. When it fires, it calls `processClusterName(name, Available)` (L38). That's how `Available` reaches the filter.
- [`addCallback`](source/common/upstream/cluster_discovery_manager.cc#L65): stores the callback and returns a handle. Dropping the handle removes the callback.
- [`processClusterName`](source/common/upstream/cluster_discovery_manager.cc#L43): runs and clears all callbacks waiting for that name.

## 5. ODCDS API: the xDS subscription for clusters

File: [od_cds_api_impl.cc](source/common/upstream/od_cds_api_impl.cc), classes at [`.h` L48 `OdCdsApiImpl`](source/common/upstream/od_cds_api_impl.h#L48) and [`.h` L104 `XdstpOdCdsApiImpl`](source/common/upstream/od_cds_api_impl.h#L104)

- [`OdCdsApiImpl::updateOnDemand`](source/common/upstream/od_cds_api_impl.cc#L116): first call starts the subscription. Later calls use `subscription_->requestOnDemandUpdate({name})` (L132).
- [`sendAwaiting`](source/common/upstream/od_cds_api_impl.cc#L103): names requested before the subscription was ready.
- [`onConfigUpdate` (delta)](source/common/upstream/od_cds_api_impl.cc#L62): passes clusters to `CdsApiHelper` ([cds_api_helper.cc L18](source/common/upstream/cds_api_helper.cc#L18)), which calls `addOrUpdateCluster`. Requested names in `removed_resources` mean "doesn't exist", so `notifyMissingCluster` (L87).
- [`XdstpOdCdsApiImpl`](source/common/upstream/od_cds_api_impl.cc#L338) and its [subscriptions manager](source/common/upstream/od_cds_api_impl.cc#L143): the ADS / xDS-TP singleton variant (the `kAds` branch in step 1).
- [`ClusterManagerImpl::addOrUpdateCluster`](source/common/upstream/cluster_manager_impl.cc#L839): normal cluster add and warming, shared with regular CDS.

## 6. Optional: xDS layer (where you got lost before)

Shared with VHDS. Treat it as "sends a DeltaDiscoveryRequest" unless you need details.

- [`GrpcSubscriptionImpl::requestOnDemandUpdate`](source/extensions/config_subscription/grpc/grpc_subscription_impl.cc#L80) → [`update`](source/extensions/config_subscription/grpc/grpc_subscription_impl.cc#L85)
- [`NewGrpcMuxImpl::updateWatch`](source/extensions/config_subscription/grpc/new_grpc_mux_impl.cc#L345) → [`WatchMap::updateWatchInterest`](source/extensions/config_subscription/grpc/watch_map.cc#L220) → `trySendDiscoveryRequests`

## 7. Tests (best way to check your understanding)

- [od_cds_api_impl_test.cc](test/common/upstream/od_cds_api_impl_test.cc)
- [xdstp_od_cds_api_impl_test.cc](test/common/upstream/xdstp_od_cds_api_impl_test.cc)
- [cluster_discovery_manager_test.cc](test/common/upstream/cluster_discovery_manager_test.cc)
- [odcds_integration_test.cc](test/extensions/filters/http/on_demand/odcds_integration_test.cc): end to end, filter plus a fake xDS server.

## Flow summary

```
worker: OnDemandRouteUpdate::handleOnDemandCds            (StopIteration)
  -> OdCdsApiHandleImpl::requestOnDemandClusterDiscovery
  -> ClusterManagerImpl::requestOnDemandClusterDiscovery  cdm_.addCallback
     post ->
main:   odcds->updateOnDemand(name)  + timeout timer
  -> OdCdsApiImpl -> subscription -> DeltaDiscoveryRequest
  <- onConfigUpdate -> addOrUpdateCluster -> warming -> postThreadLocalClusterUpdate
     (or removed -> notifyMissingCluster, or timer -> notifyExpiredDiscovery)
worker: ClusterDiscoveryManager -> processClusterName(Available|Missing|Timeout)
  -> OnDemandRouteUpdate::onClusterDiscoveryCompletion    (continueDecoding)
```
