The recommended way to configure Blutgang is via the config file:
```toml
# Config for blutgang goes here
[blutgang]
do_clear = false # Clear the cache DB on startup
address = "localhost:3000" # Where to bind blutgang to
ma_length = 10 # Moving average length for the latency
sort_on_startup = true # Sort RPCs by latency on startup. Recommended to leave on.
health_check = true # Enable health checking
ttl = 300 # Acceptable time to wait for a response in ms
health_check_ttl = 12000 # Time between health checks in ms

# Sled config
# Sled is the database we use for our cache, for more info check their docs
[sled]
db_path = "./blutgang-cache" # Path to db
mode = "HighThroughput" # sled mode. Can be HighThroughput/LowSpace
cache_capacity = 1000000000 # Cache size in bytes. Doesn't matter too much as you OS should also be caching.
compression = false # Use zstd compression. Reduces size 60-70%, and increases CPU and latency by around 10% for db writes and 2% for reads
print_profile = false # Print DB profile when dropped. Doesn't do anything for now.
flush_every_ms = 24000 # Frequency of flushes in ms

# Add seperate RPCs as TOML tables.
# You can add up to 18446744073709551615 different RPCs
# DO NOT name an rpc `blutgang` or `sled`

[llama]
url = "https://eth.llamarpc.com" # RPC url
max_consecutive = 15 # The maximum ammount of time we can use this rpc in a row.
max_per_second = 0 # Max ammount of querries per second. Doesn't do anything for now.

[ankr]
url = "https://rpc.ankr.com/eth" # RPC url
max_consecutive = 5 # The maximum ammount of time we can use this rpc in a row.
max_per_second = 0 # Max ammount of querries per second. Doesn't do anything for now.
```
To use the config file, use the -c/--config option pointing to the path of a config file:
```bash
blutgang -c ./config.toml
```
If you prefer to use command line arguments, you can find the equivalent CLI options using `blutgang --help`. This is not recommended as you cannot configure individual RPC access settings.

# Using blutgang

If Blutgang started successfully, you will see output similar to this:
```bash
Using config file at ./config.toml...
Sorting RPCs by latency...
https://eth.llamarpc.com: 40414699.6ns
http://redacted:8945: 64087717.5ns
https://eth-mainnet.g.alchemy.com/v2/redacted: 194172905.3ns
Bound to: 127.0.0.1:3000
Reorg detected!
Removing stale entries from the cache...
```

You can now use Blutgang by forwarding your RPC requests to the address provided in the config! In this case: `127.0.0.1:3000`.