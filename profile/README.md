# Net2Share

We are a group of independent developers. We build tools that help people stay connected when their internet is restricted or censored, wherever they live.

Most of our work is about DNS tunnels. They carry traffic inside DNS queries, so they often still work in networks where little else gets through. They are slower than a VPN or a normal proxy, so they are best for the times when those are blocked.

## Where to Start

| You want to | Use |
| --- | --- |
| Run a DNS tunnel server | [DNSTM](#dnstm) |
| Connect to a tunnel from your computer | [`vaydns-client`](#vaydns) for VayDNS tunnels, [DNSTC](#dnstc) for DNSTT and Slipstream |
| Find DNS resolvers that work with a DNSTT or Slipstream tunnel | [dnst-scanner](#dnst-scanner) |
| Give a server without free internet access a way out | DNSTM's [reverse tunnels](https://github.com/net2share/dnstm/blob/main/docs/REVERSE.md) |
| Create SSH accounts that can only open tunnels | [sshtun-user](#sshtun-user) |

A DNS tunnel has two sides: a server with free internet access, which you or somebody you trust sets up with DNSTM, and a client on your computer. For a new tunnel, we suggest VayDNS. We have no app for phones.

## How a DNS Tunnel Works

```mermaid
flowchart TB
    subgraph restricted["Restricted network"]
        direction LR
        app["Browser or app"] <--> client["Tunnel client<br/>DNSTC or<br/>vaydns-client"]
    end

    resolver["Recursive DNS resolver"]

    subgraph open["Open internet"]
        direction LR
        server["Tunnel server<br/>set up with<br/>DNSTM"] <--> web["Websites<br/>and services"]
    end

    restricted <-->|DNS| resolver
    resolver <-->|DNS| open
```

1. An app sends its traffic to the tunnel client, through a port on the same computer.
2. The client puts the data into DNS queries for names below the tunnel's domain, and sends them to a recursive resolver.
3. The resolver passes the queries on to the name server of that domain, which is the tunnel server. So your computer only talks to the resolver, not to the tunnel server.
4. The tunnel server takes the data out and hands it to a proxy or another service, which connects to the internet. The answers come back inside the DNS responses.

To run a tunnel, you need a server with free internet access and a domain with two DNS records: an A record with the address of the server, and an NS record that sends the queries for the tunnel's domain to this server. See [DNS Setup](https://github.com/net2share/dnstm#dns-setup).

> **A DNS tunnel does not make you anonymous.**
>
> - Somebody who watches your network can often notice that you use one, because it sends many unusual DNS queries. With plain DNS, they also see the domain of the tunnel.
> - DNS over HTTPS or TLS hides the domain from your network, but the amount of traffic can still show that you use a tunnel. DNSTC and Slipstream can only use plain DNS.
> - The resolver and everybody between it and the tunnel server always see the domain.
> - Whoever runs the tunnel server can see which sites you connect to, and everything that is not encrypted, such as pages without HTTPS. So use a server of somebody you trust.

## DNS Tunnel Tools

### [DNSTM](https://github.com/net2share/dnstm)

The DNS Tunnel Manager sets up and manages tunnel servers on Linux, with a menu, commands or a config file.

- **Transports:** VayDNS, DNSTT and Slipstream
- **Backends:** a built-in SOCKS5 proxy, SSH, Shadowsocks (with Slipstream only), or any TCP address, such as an MTProto proxy
- **Two modes:** one active tunnel, or several at once behind a DNS router that sorts queries by domain
- **Reverse tunnels:** give a server without free internet access a way out through another server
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

The specification of `dnst://` links, which hold the full configuration of a DNS tunnel, including its passwords and keys. It is stable and open to other projects. DNSTM creates such links, and DNSTC reads those for DNSTT and Slipstream. For VayDNS, `dnstm tunnel share --readable` shows the values for `vaydns-client`, and the login of the SOCKS5 proxy. For a tunnel to SSH, you give the SSH login to the command yourself.

## DNS Tunnel Protocols

### [VayDNS](https://github.com/net2share/vaydns)

Our own DNS tunnel, a fork of DNSTT, and the one that we develop actively.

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

### [sshtun-user](https://github.com/net2share/sshtun-user)

Creates and manages SSH users on a Linux server. They can only open tunnels (SOCKS proxy and local port forwarding), and have no shell. They log in with a password or a key. It also hardens the settings of the SSH server for them, and sets up fail2ban against password guessing. DNSTM installs it and uses it for its SSH tunnel users.

### [go-corelib](https://github.com/net2share/go-corelib)

The Go library that our tools share: menus and other terminal output, detection of the operating system, and download and update of programs.

### [microsocks-build](https://github.com/net2share/microsocks-build)

Builds of the small SOCKS5 server [MicroSocks](https://github.com/rofl0r/microsocks) for Linux. DNSTM used them up to v0.7.1, and has its own proxy since v0.8.0. The repository is archived.

## Diagrams

### Inside a DNSTM Server

```mermaid
flowchart LR
    resolver["DNS resolvers"]

    subgraph server["DNSTM server"]
        subgraph single["Single mode"]
            active["Active tunnel<br/>port 53"]
        end

        subgraph multi["Multi mode"]
            router["DNS router<br/>port 53"]
            t1["Tunnel 1<br/>t1.example.com"]
            t2["Tunnel 2<br/>t2.example.com"]
        end

        subgraph backends["Backends"]
            socks["Built-in SOCKS5 proxy"]
            ssh["SSH server"]
            ss["Shadowsocks<br/>Slipstream only"]
            custom["Any TCP address"]
        end
    end

    resolver --> active
    resolver --> router
    router --> t1
    router --> t2
    active --> backends
    t1 --> backends
    t2 --> backends
    backends --> web["Internet"]
```

A server runs in one of the two modes. Each tunnel uses one transport and one backend.

### How the Projects Fit Together

```mermaid
flowchart LR
    corelib["go-corelib"]

    subgraph programs["Programs that DNSTM or DNSTC install"]
        sshtun["sshtun-user"]
        vaydns["VayDNS"]
        dnstt["dnstt"]
        slip["slipstream-<br/>rust-build"]
    end

    dnstm["DNSTM"]
    dnstc["DNSTC"]

    corelib --> sshtun
    sshtun --> dnstm
    vaydns --> dnstm
    dnstt --> dnstm
    slip --> dnstm
    dnstt --> dnstc
    slip --> dnstc
    dnstm -.->|dnst:// links| dnstc
```

An arrow goes from a project to the one that uses it. The dotted one stands for the links that DNSTM creates and DNSTC imports. DNSTM and DNSTC use go-corelib as well.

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
