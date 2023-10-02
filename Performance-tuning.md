Blutgang is designed to have **insanely** fast caching and load balancing. Out of the box with no performance tuning, it's up to 3x faster than its competitors. However we can push it even further. In this section we'll go over both general OS level, as well as blutgang specific tweaks we can make to decrease access time and improve performance.

# Tuning Blutgang

When dealing with performance when it comes to Blutgang we are concerned about RPC access and database settings. Our main tool when it comes to RPC access tuning are the `ttl` and `max_consecutive` options.   

## `ttl`

`ttl` is a global option that dictates the acceptable time we wait for an RPC to deliver us an answer before we drop it. If we submit a request to Blutgang that is not cached, we request it from the fastest available RPC. If the RPC does not deliver us an answer within the `ttl` time, we drop it from the active queue and pick a new one. This process is repeated until we find a suitable RPC or until there are no available RPC endpoints.  

There is no *golden* `ttl` value which you should set. It should be set to the highest value you are willing to tolerate. Where a response taking too long to arrive either signals that something has gone wrong with that RPC, or that we want to try with a potentially faster RPC.

It's recommended that you experiment with your setup to find the value that's right for you. For nodes that run on the same machine as Blutgang, the average latency is around ~8ms. For remote nodes it can be as high as ~150ms.

## `max_consecutive`

`max_consecutive` is an option that limits consecutive RPC querries to a node. It is either a global value if set via the CLI, or per individual RPC if using the config file. For reference, this is how a RPC looks like in the config:

```toml
[llama]
url = "https://eth.llamarpc.com" # RPC url
max_consecutive = 10 # The maximum amount of time we can use this RPC in a row.
max_per_second = 0 # Max ammount of queries per second. Note: Does nothing ATM
```

`max_consecutive` gives us the option to adjust load on a per RPC basis, so no RPC gets too overwhelmed. This is especially important if you are using RPC endpoints provided by third parties that will you.

As with `ttl`, there is no golden value for `max_consecutive`. For free public RPC endpoints, you generally don't want values higher than 10. For nodes you have direct access to, it's entirely dependent on what kind of specs it has and what it can handle. You will need to run load testing scripts to fine tune it. We recommend the `spam.py` script inside of the main Blutgang repository and [cryo](https://github.com/paradigmxyz/cryo).

# System tuning

This section talks about how to extract the *absolute maximum performance* for blutgang/your node(s). When talking about optimizing our system, we care about how the OS networking stack, disk and filesystem, Memory and Cache interact with our node and Blutgang. Most users are recommended to skip this section.

As a general checklist for tuning your system, we recommend you practice the following:
- Follow hardware manufacturers' guidelines for low latency BIOS tuning.
- Research system hardware topology.
- Determine which CPU sockets and PCIe slots are directly connected.
- Ensure that adapter cards are installed in the most performant PCIe slots (e.g., 8x vs 16x
etc).
- Ensure that memory is installed and operating at maximum supported frequency.
- Make sure the OS is fully updated.
- Enable network-latency tuned profile, or perform equivalent tuning.
- Verify that power management settings are correct.
- Stop all unnecessary services/processes.
- Unload unnecessary kernel modules (for instance, iptables/netfilter).
- Reboot with low-latency kernel command line.
- Perform baseline latency tests.
- Iterate, making isolated tuning changes, testing in between each change.

## Networking

When tuning network performance for low latency, the goal is to have IRQs be serviced on the same
core or socket that is currently executing the application that is interested in the network packet. This
increases CPU cache hit-rate (see section on perf) and avoids using the inter-processor link.
