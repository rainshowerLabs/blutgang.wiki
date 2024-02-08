# Notes on the license

Blutgang is licensed under the FSL license. This means you are allowed to use Blutgang for internal use, non-commercial use, as well as using for any non-competing Rainshower Labs product. Please read the license for full information, or if unsure, contact us.

***Competing products that launch in between Blutgang release cycles will only count as competing for new versions of Blutgang.***

If the FSL is incompatible for your use case, contact us for a commercial license, which includes: alternative licensing under Apache/3BSD, boutique support, and everything you need to get Blutgang running on your infra!

# Production use

Out of the box, Blutgang _should not be used exposed directly to the internet_.

Blutgang offers no native SSL support. Blutgang also does not internally rate limit users. Please make sure to configure rate limiting and SSL upstream from Blutgang. We recommend setting up a NGINX reverse proxy for SSL. Rate limiting can also be done via NGINX, but depending on how/who you're exposing Blutgang to, other alternatives may be more well suited.