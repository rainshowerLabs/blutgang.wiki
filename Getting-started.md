# Installation

## Cargo

In order to install Blutgang via cargo, you must have [Rust](https://www.rust-lang.org/learn/get-started) installed.  
To get the latest stable version of Blutgang via cargo run the following command:
```bash
cargo install blutgang
``` 
## Docker

Using docker with blutgang will impact performance by ~2-10%. Because of this we don't recommend docker where performance is critical. 

For the latest stable version, pull the `latest` tag:
```bash
docker pull makemake1337/blutgang:latest
```
Tags for individual versions are also available. For version `0.1.0`:
```bash
docker pull makemake1337/blutgang:0.1.0
```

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