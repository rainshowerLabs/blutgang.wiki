# Notes on the license

Blutgang is licensed under the AGPLv3 license. This means that you are required by law to provide the source code of Blutgang, and everything that relies on it.  

In order to use Blutgang without having to provide free access to the entire backend source code, [please contact](https://rainshower.cloud/) us for commercial support.   

If you are a public goods project, that requires a different license in order to incorporate Blutgang, feel free to reach out to us to arrange alternative license options.

# Production use

Out of the box, Blutgang _should not be used exposed directly to the internet_.

If you are using Blutgang built from the public AGPLv3 branch, it will terminate the process upon receiving a HTTP request that contains `blutgang_quit` anywhere. The commercial branch and prebuilt binaries have this check removed.

Blutgang offers no native SSL support, we recommend setting up a NGINX reverse proxy for SSL.