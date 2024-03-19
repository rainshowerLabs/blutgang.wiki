# Installation

## Cargo

In order to install Blutgang via cargo, you must have [Rust](https://www.rust-lang.org/learn/get-started) installed.  
To get the latest stable version of Blutgang via cargo run the following command:
```bash
cargo install blutgang
``` 
## Docker

For the latest stable version, pull the `latest` tag:
```bash
docker pull makemake1337/blutgang:latest
```
Tags for individual versions are also available. For version `0.3.2`:
```bash
docker pull makemake1337/blutgang:0.3.2
```
You must provide a config file to the docker container, as well as expose the port specified. Example:   
```bash
docker run -v /full/path/to/config.toml:/app/config.toml --network host makemake1337/blutgang
```

### Helm charts

Helm charts for blutgang are available [here](https://github.com/ethpandaops/ethereum-helm-charts/tree/master/charts/blutgang), courtesy of the ethpandaops team!

## Prebuilt binaries
Prebuilt binaries are available on the [release page](https://github.com/rainshowerLabs/blutgang/releases).

## From source
```bash
git clone https://github.com/rainshowerLabs/blutgang.git
cd blutgang
cargo build --release
```
## `maxperf` builds

If you are optimizing for maximum performance, we recommend installing/compiling with the options below. Compile times will increase, but performance will be more consistent:
```bash
RUSTFLAGS='-C target-cpu=native' cargo build --profile maxperf
RUSTFLAGS='-C target-cpu=native' cargo install blutgang --profile maxperf
```
# Post-install first steps
To check if blutgang was installed properly, run `blutgang --help`. If you see something like:
```bash
Usage: blutgang [OPTIONS]

Options:
  -r, --rpc_list <rpc_list>...
          CSV list of rpcs [default: ]
  -c, --config <config>...
          TOML config file for blutgang [default: config.toml]
  -p, --port <port>...
          port to listen to [default: 3000]
  -a, --address <address>...
          port to listen to [default: 127.0.0.1]
      --ma_length <ma_length>...
          Latency moving average length [default: 15]
  -d, --db <db>...
          Database path [default: blutgang-cache]
      --cache_capacity <cache_capacity>...
          Capacity of the cache stored in memory in bytes [default: 1000000000]
      --print_profile [<print_profile>...]
          Print DB profile on drop
      --compression [<compression>...]
          Use zstd compression
      --flush_every_ms <flush_every_ms>...
          Time in ms to flush the DB [default: 1000]
      --clear [<clear>...]
          Clear cache
      --health_check [<>...]
          Enable health checking
      --ttl <ttl>...
          Time for the RPC to respond before we remove it from the active queue [default: 300]
      --health_check_ttl <health_check_ttl>...
          How often to perform the health check [default: 2000]
  -h, --help
          Print help
  -V, --version
          Print version
```
Congrats! You have Blutgang installed properly!

## Additional notes

Blutgang uses `sled`, an embedded KV database. Make sure you have enough storage to cache incoming queries.
If you're using docker w/ k8s, it's recommended to set up a PVC.
