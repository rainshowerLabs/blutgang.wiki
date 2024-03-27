Blutgang was designed to operate under extreme network conditions (public nodes and cafe WiFi networks). As such, it has a very aggressive and very robust system that tries to never serve stale data.

If WebSocket endpoints are provided for every RPC, Blutgang will enable rewriting and keep track of the head via `newHeads`. Most RPC calls your nodes receive will be about the current state of the network. For calls where you can specify what block you want, this will be expressed via the `latest` tag.

Because Blutgang tries to cache as much as possible, we now face a problem. The `latest` tag is not a valid block number. If we want to cache this request, we need to have context about what block `latest` is. Thankfully, we can be kept up to date via the `newHeads` subscription. Alerting us when a new block is produced. We can thus rewrite tags like `latest` and `finalized` to block numbers and cache requests!

Parallel to this Blutgang will also run a health check, pinging every node and checking its status. If nodes are not following the head, or are syncing they will be removed from the active pool. The health module is also responsible for rolling back reorgs.

Something to keep in mind is that slots != blocks. While consensus layer slots are fixed at a 12.5 second interval, they can be missed and thus blocks will not get produced.

## Dropped connections and nodes

If a node ever enters an unhealthy state, it will be removed from the active pool. This process also includes removing all of its WebSockets subscriptions to a healthy node. This process is completely automatic for the end user and requires no action.

If no subscription was received in the window of the expected block time, Blutgang will assume that something went wrong. It will intensify the health checks and stop rewriting until it receives a new block. When things return to a nominal state, Blutgang will start rewriting again.

## WebSockets and unreliable nodes

WebSockets are great because theyre fast and allow for full duplex comms. They also have very weak delivery guarantees compared to http. Because of this, if you're using WebSockets with very unreliable nodes (free public nodes over bad connections), Blutgang may be forced to do more work than it should. Blutgang *should* be able to recover from pretty much any state, but in the case where the infra is unreliable it would be less trouble to not use websockets.