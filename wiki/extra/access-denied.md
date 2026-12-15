---
title: External internet access
redirect_from:
    - /access-denied
---

This article is about the message `External internet access denied` (or `Access denied`) when trying to access SABnzbd and how to solve it.

# Introduction

When your SABnzbd is exposed (open) to the internet without a username and password, it could give a person with bad intentions the ability to download files to anywhere on your system that SABnzbd can access.
On Windows, such a person would also be able to download a script and execute it to gain full control over your system.

If you try to access SABnzbd and you get `External internet access denied`, the cause is that you or the software/services that you are using are trying to access SABnzbd from a device on the internet.
By default, because of the security reasons mentioned above, SABnzbd refuses such connections from sources on the internet.

# Quick fix for `External internet access denied`

If you want to give devices on the internet access to the full SABnzbd interface, go to [General](/wiki/configuration/{{site.wiki_version}}/general) page of the Config,
and at `External internet access`, select `Full Web interface`  or `Full Web interface - Only external access requires login`.

# Definition of internet versus non-internet/local

Internet is defined as "a public IP address". That access is denied by default.

Local means a private IP address (`192.168.x.x`, `10.x.x.x`, `172.16.x.x` to `172.31.x.x` and IPv6 `fc00::/7`). The same address can also show up in IPv6 notation, such as `::ffff:172.17.0.1`, which SABnzbd treats as `172.17.0.1`. Access from your LAN, virtual machine, docker container, or similar will not lead to `External internet access denied` unless [`local_ranges` have been defined](#define-local-ranges).

# Check your logging

If your client gets "External internet access denied", and you don't understand that, check your SABnzbd GUI or sabnzbd.log for the exact logging.
You will see the IP address of the client which is refused. For example

`Refused connection from: 1.2.3.4:51234 [curl/8.2.1]`

Especially with virtual machines, docker, tunnels, proxies and IPv6, you might see a different IP address than you expected. 
Anyway: allow External Access, if you trust that access. Or add that IP range to SABnzbd's local_ranges.

## Behind a reverse proxy

The proxy tells SABnzbd who the real client is with the `X-Forwarded-For` header.
SABnzbd then checks that client, not the proxy, against `External internet access`.
So if your proxy is reachable from the internet, a visitor coming through it is on the internet too, even when the proxy itself runs on your local network.

To allow that, two things are needed:

1. SABnzbd must trust the header from your proxy. This requires `verify_xff_header` on the [Special](/wiki/configuration/{{site.wiki_version}}/special) page of the Config.
   A proxy on your local network is trusted by default; a proxy elsewhere must be listed in `xff_trusted_hosts`.
2. `External internet access` on the [General](/wiki/configuration/{{site.wiki_version}}/general) page must allow internet clients.
   Choose `Full Web interface - Only external access requires login` and set a username and password.
   Only choose `Full Web interface` if the proxy itself already requires a login.

Step 1 alone is not enough: it only lets SABnzbd see the real client, which is then still refused by step 2.

### X-Forwarded-For received while verify_xff_header is off

```
X-Forwarded-For received while verify_xff_header is off, turn it on and list 172.17.0.1 in xff_trusted_hosts
```

`verify_xff_header` is enabled by default, but installations set up before version 4.6.0 may still have it off.
Since version 5.2.0 such a request is refused, because SABnzbd cannot tell who the client behind the proxy is.
Enable `verify_xff_header` and check `External internet access` as described above.
The address in the message is that of your proxy. If it is on your local network, there is no need to add it to `xff_trusted_hosts`.

### X-Forwarded-For received from ..., which is not in xff_trusted_hosts

```
Refused connection from: 203.0.113.7:51234 [curl/8.2.1] - X-Forwarded-For received from 203.0.113.7, which is not in xff_trusted_hosts
```

The proxy is not on your local network, or `xff_trusted_hosts` is set and does not include it.
Add the address (or network) of the proxy to `xff_trusted_hosts`, no restart is needed.
Listing hosts replaces the default trust of the local network (loopback is always trusted), so also list the proxies on your local network that you already use.
For a proxy outside your network this is only logged at info level, so check `sabnzbd.log` if you do not see it in the warnings.

Only list the addresses of your own proxies. Anyone connecting from a trusted address can put any address in the header, including a local one, and so bypass `External internet access`.
Never list broad ranges such as `0.0.0.0/0`, `::/0` or `::ffff:0:0/96` (all IPv4 addresses).

See [How to hide SABnzbd behind a Reverse Proxy](/wiki/extra/howto-reverse-proxy#xff) for details.


# Advanced options
## Commandline parameter

From the command line, you can set `External internet access` with:

```
--inet_exposure <0..5>  Set external internet access
```

## Setting in `sabnzbd.ini`

The relevant setting in sabnzbd.ini is `inet_exposure`, with these values:

```
    0 = No access (default)
    1 = Add NZB files
    2 = API (no Config)
    3 = Full API
    4 = Full Web interface
    5 = Full Web interface - Only external access requires login
```


## Only allow API access from the internet

If you only want to give access to the API interface (so no Web access), select one of the first "API" options in the SABnzbd's WebGUI.
If you don't know what this means, don't use this option.


## Define local ranges

For the very advanced users: on the [Specials](/wiki/configuration/{{site.wiki_version}}/special) page of the Config you can define your own local ranges if you want to overrule what SABnzbd defines as local. Make sure to read the documentation on how to specify them.

## Disabling the error message

If you just want to disable the error message, you can do so by turning off `api_warnings` on the [Special](/wiki/configuration/{{site.wiki_version}}/special) page of the Config.
