# Net2Share

We are a group of independent developers. We build tools that help people stay connected when their internet is restricted or censored.

Most of our work is about DNS tunnels. They carry traffic inside DNS queries, so they often still work in networks where little else gets through. They are slower than a VPN or a normal proxy, so they are best for the times when those are blocked.

**Guides and documentation are on [net2share.com](https://net2share.com), in English and [Persian](https://net2share.com/fa/).**

## Where to Start

| You want to | Use |
| --- | --- |
| Run a DNS tunnel server | [DNSTM](#dnstm) |
| Connect to a tunnel from your computer | [`vaydns-client`](#vaydns) for VayDNS tunnels, [DNSTC](#dnstc) for DNSTT and Slipstream |
| Find DNS resolvers that work with a DNSTT or Slipstream tunnel | [dnst-scanner](#dnst-scanner) |
| Upload fast from a server on a restricted network | DNSTM's [reverse tunnels](https://net2share.com/dnstm/reverse/) |
| Create SSH accounts that can only open tunnels | [SSH Tunnel Users](#ssh-tunnel-users) |

A DNS tunnel has two sides: a server with free internet access, which you or somebody you trust sets up with DNSTM, and a client on your computer. For a new tunnel, we suggest VayDNS. We have no app for phones.

## How a DNS Tunnel Works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/how-it-works-dark.svg">
  <img src="images/how-it-works-light.svg" alt="An app on your computer uses the tunnel client. The client sends DNS queries through the restricted network to a DNS resolver. The resolver passes them on to the tunnel server, which is set up with DNSTM and connects to the internet.">
</picture>

1. An app sends its traffic to the tunnel client, through a port on the same computer.
2. The client puts the data into DNS queries for names below the tunnel's domain, and sends them to a recursive resolver.
3. The resolver passes the queries on to the name server of that domain, which is the tunnel server. So your computer only talks to the resolver, not to the tunnel server.
4. The tunnel server takes the data out and hands it to a proxy or another service, which connects to the internet. The answers come back inside the DNS responses.

To run a tunnel, you need a server with free internet access and a domain with two DNS records: an A record with the address of the server, and an NS record that sends the queries for the tunnel's domain to this server. See [Set the DNS records](https://net2share.com/dnstm/#1-set-the-dns-records).

> **A DNS tunnel does not make you anonymous.**
>
> - Somebody who watches your network can often notice that you use one, because it sends many unusual DNS queries. With plain DNS, they also see the domain of the tunnel.
> - DNS over HTTPS or TLS hides the domain from your network, but the amount of traffic can still show that you use a tunnel. DNSTC and Slipstream can only use plain DNS.
> - The resolver and everybody between it and the tunnel server always see the domain.
> - Whoever runs the tunnel server can see which sites you connect to, and everything that is not encrypted, such as pages without HTTPS. So use a server of somebody you trust.

## DNS Tunnel Tools

### [DNSTM](https://github.com/net2share/dnstm)

The DNS Tunnel Manager sets up and manages tunnel servers on Linux, with a menu, commands or a config file. [Documentation](https://net2share.com/dnstm/)

- **Transports:** VayDNS, DNSTT and Slipstream
- **Backends:** a built-in SOCKS5 proxy, SSH, Shadowsocks (with Slipstream only), or any TCP address, such as an MTProto proxy
- **Two modes:** one active tunnel, or several at once behind a DNS router that sorts queries by domain
- **Reverse tunnels:** fast uploads from a server on a restricted network, through another server. They might also help if that server cannot reach any DNS resolver.
- **Sharing:** `dnst://` links with everything a client needs, including passwords. Send them only to people who may use the tunnel.
- **Setup:** creates keys and certificates, systemd services and firewall rules, and manages SSH tunnel users

### [DNSTC](https://github.com/net2share/dnstc)

The DNS Tunnel Client manages the tunnels on your computer, with a menu or commands. It is at an early stage: there is no release to download yet, so you install it with Go.

- Connects to DNSTT and Slipstream tunnels with SOCKS5 and SSH backends, and to Slipstream with Shadowsocks. It does not support VayDNS yet.
- Imports tunnels from `dnst://` links
- Offers one local SOCKS5 port for your apps, and lets you switch the tunnel behind it
- Runs in the background as a systemd service on Linux. On macOS and Windows, the tunnels work only while `dnstc daemon run` is running in a terminal.
- Downloads the tunnel programs it needs: those of DNSTT and Slipstream on Linux, only that of DNSTT on macOS, and none on Windows. There, download them yourself, and give DNSTC their paths in environment variables such as `DNSTC_DNSTT_PATH`.

### [dnst-scanner](https://github.com/net2share/dnst-scanner)

Tests a list of DNS resolvers and finds those that a tunnel works with. It checks if they answer, if they reach the tunnel's name server, and if data gets through a real DNSTT or Slipstream tunnel. The checks can run one after another, and the results are sorted by speed. For VayDNS, only the first two checks work. The Slipstream test does not work if the proxy has a password, and the proxy of DNSTM has one by default. You build dnst-scanner from source.

You need a list of resolvers to test, for example public ones and those of your own network.

### [dnst-url-spec](https://github.com/net2share/dnst-url-spec)

The specification of `dnst://` links, which hold the full configuration of a DNS tunnel, including its passwords and keys. It is stable and open to other projects. DNSTM creates such links, and DNSTC reads those for DNSTT and Slipstream. For VayDNS, `dnstm tunnel share --readable` shows the values for `vaydns-client`, and the login of the SOCKS5 proxy. For a tunnel to SSH, you give the SSH login to the command yourself. [Read it on the website](https://net2share.com/dnst-url-spec/)

## DNS Tunnel Protocols

### [VayDNS](https://github.com/net2share/vaydns)

Our own DNS tunnel, and the one that we develop actively. [Documentation](https://net2share.com/vaydns/)

- Works over DNS over HTTPS, DNS over TLS, and plain DNS over UDP or TCP
- Encrypts the traffic between client and server, and checks the server by its public key
- Can use many DNS record types, in case a network filters some of them
- Ignores forged DNS answers, and reconnects by itself after an outage
- Has releases for Linux, macOS and Windows, also for some OpenWrt routers, and a Docker image

Its message format is not the one of DNSTT. Up to v0.4, VayDNS has a compatibility mode for original DNSTT clients and servers. v0.5 will remove it.

### [dnstt](https://github.com/net2share/dnstt)

A mirror of [DNSTT](https://www.bamsoftware.com/software/dnstt/), the original by David Fifield, with programs for Linux, macOS and Windows. They are built from the signed releases of the original project. DNSTT encrypts the traffic between client and server, and checks the server by its public key.

### [slipstream-rust-build](https://github.com/net2share/slipstream-rust-build)

A copy of [slipstream-rust](https://github.com/Mygod/slipstream-rust) with programs for Linux. The original project has ended, and this repository has its final version. Slipstream encrypts the traffic with TLS, but the client checks the server only if it has the certificate of the server. The links of DNSTM contain it.

## Other Tools

### [SSH Tunnel Users](https://github.com/net2share/sshtun-user)

Creates and manages SSH users on a Linux server. They can only open tunnels (SOCKS proxy and local port forwarding), and have no shell. They log in with a password or a key. It also hardens the settings of the SSH server, for all logins, and sets up fail2ban against password guessing. DNSTM installs it and uses it for its SSH tunnel users. [Documentation](https://net2share.com/sshtun-user/)

### [go-corelib](https://github.com/net2share/go-corelib)

The Go library that our tools share: menus and other terminal output, detection of the operating system, and download and update of programs.

## Diagrams

### Inside a DNSTM Server

In single mode, one tunnel is active:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/single-mode-dark.svg">
  <img src="images/single-mode-light.svg" alt="DNS resolvers send the queries to port 53 of the server, where the active tunnel listens. It hands the traffic to its backend, which connects to the internet.">
</picture>

In multi mode, several tunnels run at once behind a DNS router:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/multi-mode-dark.svg">
  <img src="images/multi-mode-light.svg" alt="DNS resolvers send the queries to port 53 of the server, where the DNS router listens. It passes each query on to the tunnel of that domain. The tunnels hand the traffic to their backends, which connect to the internet.">
</picture>

Each tunnel uses one transport and one backend.

### How the Projects Fit Together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/projects-dark.svg">
  <img src="images/projects-light.svg" alt="DNSTM on the server installs SSH Tunnel Users, VayDNS, DNSTT and Slipstream. DNSTC on your computer installs DNSTT and Slipstream. DNSTM creates dnst:// links, and DNSTC imports them.">
</picture>

The dotted line stands for the links that DNSTM creates and DNSTC imports. DNSTM, DNSTC and SSH Tunnel Users are built with go-corelib.

## Contributing

Contributions are very welcome. People in restricted networks depend on these tools, and we are a small team.

### How You Can Help

- **Test the tools**, above all in restricted networks, and tell us what works and what does not
- **Report bugs and suggest features** in the issues of the project
- **Write code:** pick up an open issue, or review an open pull request
- **Improve the documentation**, write guides, or translate them

### Working with Issues

The designs in our issues are **drafts and first ideas**. Before you implement one:

1. **Reply to the issue**, so that others know you are working on it
2. **Try the idea by hand** to see if the configuration and the flow work, before you write code
3. **Comment** to refine the design, ask questions or propose something else
4. **Update the issue** with what you found out

If something is missing or broken and there is no issue for it, please **open one**.

### A Note on Code Quality

We use AI agents a lot to develop faster. We review the code before we merge it, but it is not perfect. Pull requests that clean up or improve the code are very welcome.

### Staying Anonymous

If you need to protect your identity, our guide shows how to contribute with a separate GitHub account, SSH key and git configuration. It does not hide your IP address from GitHub.

**[Read the guide: Staying Anonymous While Contributing](https://github.com/net2share/.github/blob/main/STAYING-ANONYMOUS.md)**
