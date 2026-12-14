# Awesome DNS

> A curated list of awesome DNS resources.

## Table of Contents

- [Awesome DNS](#awesome-dns)
  - [Table of Contents](#table-of-contents)
  - [RFCs](#rfcs)
  - [Servers](#servers)
  - [Caches](#caches)
  - [Tools](#tools)
  - [Libraries](#libraries)
    - [C](#c)
    - [Java](#java)
    - [Golang](#golang)
    - [Python](#python)
    - [Node.js](#nodejs)
    - [Ruby](#ruby)
  - [References](#references)
  - [License](#license)

## RFCs

- [DNS Camel Viewer](https://powerdns.org/dns-camel/)

## Servers

- [BIND](https://www.isc.org/downloads/bind/) - BIND is open source software that enables you to publish your Domain Name System (DNS) information on the Internet, and to resolve DNS queries for your users.
- [Power DNS](https://www.powerdns.com/) - PowerDNS, founded in the late 1990s, is a premier supplier of open source DNS software, services and support.
- [Unbound](http://unbound.net/) - Unbound is a validating, recursive, and caching DNS resolver.
- [NSD](https://www.nlnetlabs.nl/projects/nsd/) - NSD is an authoritative only, high performance, simple and open source name server.
- [Knot DNS](https://www.knot-dns.cz/) - Knot DNS is a high-performance authoritative-only DNS server which supports all key features of the modern domain name system.
- [dnspod-sr](https://github.com/DNSPod/dnspod-sr/) - A faster recursive dns server from DNSPod.
- [CoreDNS](https://coredns.io/) - CoreDNS is a DNS server that chains plugins, written in Go. It is a [Cloud Native Computing Foundation](https://cncf.io) graduated project.

## Caches

- [djbdns](http://cr.yp.to/djbdns.html)
- [pdnsd](http://members.home.nl/p.a.rombouts/pdnsd/) - pdnsd is a DNS cache. Security history: Remotely exploitable buffer overflow; fixed in 1.1.7a (2002.01.18).

## Tools

- dig
- nslookup
- [DNSPerf & ResPerf](https://nominum.com/measurement-tools/) - DNSPerf and ResPerf are free tools developed by Nominum that make it simple to gather accurate latency and throughput metrics for Domain Name Service (DNS).
- [QuorumProof SPF Record Checker](https://quorumproof.com/tools/spf-checker/) - Free browser lookup and draft validator for SPF TXT records, include chains, and RFC 7208 DNS lookup limits.

## Libraries

### C

- [adns](https://www.chiark.greenend.org.uk/~ian/adns/) - adns is a resolver library for C (and C++) programs, and a collection of useful DNS resolver utilities.
- [ldns](http://www.dnsjava.org/)
- [c-ares](https://c-ares.haxx.se/) - c-ares is a C library for asynchronous DNS requests (including name resolves)

### Java

- [dnsjava](http://www.dnsjava.org/) - dnsjava is an implementation of DNS in Java.

### Golang

- [miekg/dns](https://github.com/miekg/dns) - DNS library in Go
- [StackExchange/dnscontrol](https://github.com/StackExchange/dnscontrol) - Synchronize your DNS to multiple providers from a simple DSL

### Python

- [rthalley/dnspython](https://github.com/rthalley/dnspython) - A powerful DNS toolkit for python.

### Node.js

- [trevoro/node-named](https://github.com/trevoro/node-named) - DNS Server in node.js

### Ruby

- [alexdalitz/dnsruby](https://github.com/alexdalitz/dnsruby) - Dnsruby is a pure Ruby DNS client library which implements a stub resolver.
- [socketry/rubydns](https://github.com/socketry/rubydns) - RubyDNS provides a simple Ruby DSL for DNS servers.

## References

- [http://cr.yp.to/djbdns/other.html](http://cr.yp.to/djbdns/other.html)
- [http://www.faqs.org/rfcs/dns-rfcs.html](http://www.faqs.org/rfcs/dns-rfcs.html)
- [https://www.isc.org/community/rfcs/dns/](https://www.isc.org/community/rfcs/dns/)
- [https://github.com/msimerson/NicTool](https://github.com/msimerson/NicTool)

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
