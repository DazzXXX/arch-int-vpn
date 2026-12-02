# Application

<!-- markdownlint-disable MD033 -->

> [!NOTE]
> **This is a fork of [binhex/arch-int-vpn](https://github.com/binhex/arch-int-vpn),**
> maintained separately after binhex archived his VPN images
> ([announcement](https://github.com/binhex/documentation/blob/master/docker/various/ARCHIVE.md)). It is published as
> `ghcr.io/dazzxxx/arch-int-vpn` (amd64 only).
> It includes two PIA fixes: OpenVPN no longer tries PIA's website/API IPs as
> VPN servers, and the port forward check accepts `.privacy.network` endpoint
> names ([binhex/arch-int-vpn#455](https://github.com/binhex/arch-int-vpn/issues/455)).
> See [CLAUDE.md](CLAUDE.md) for the changes from upstream and how to rebuild.
> Please don't report problems with this fork to binhex.
>
> Original work by binhex, licensed under GPL-3.0.

[Privoxy](http://www.privoxy.org/)

[OpenVPN](https://openvpn.net/)

[WireGuard](https://www.wireguard.com/)

## Description

Privoxy is a non-caching web proxy with filtering capabilities for enhancing
privacy, manipulating cookies and modifying web page data and HTTP headers
before the page is rendered by the browser. Privoxy is a "privacy enhancing
proxy", filtering Web pages and removing advertisements.

OpenVPN is an open-source software application that implements virtual private
network (VPN) techniques for creating secure point-to-point or site-to-site
connections in routed or bridged configurations and remote access facilities. It
uses a custom security protocol that utilizes SSL/TLS for key exchange.

WireGuard is an extremely simple yet fast and modern VPN that utilizes
state-of-the-art cryptography. It aims to be faster, simpler, leaner, and more
useful than IPsec, while avoiding the massive headache. It intends to be
considerably more performant than OpenVPN. WireGuard is designed as a general
purpose VPN for running on embedded interfaces and super computers alike, fit
for many different circumstances. Initially released for the Linux kernel, it is
now cross-platform (Windows, macOS, BSD, iOS, Android) and widely deployable. It
is currently under heavy development, but already it might be regarded as the
most secure, easiest to use, and simplest VPN solution in the industry.

## Build notes

This is an intermediate Docker image which is used as a base image for other
Docker images which require the OpenVPN client.

## Usage

N/A, intermediate image used as a base for *VPN Docker Images.

## Access application

N/A

## Example

N/A, intermediate image used as a base for *VPN Docker Images.

## Notes

N/A
___
If you appreciate my work, then please consider buying me a beer  :D

[![PayPal donation](https://www.paypal.com/en_US/i/btn/btn_donate_SM.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=MM5E27UX6AUU4)

[Documentation](https://github.com/binhex/documentation) | [Support forum](http://forums.unraid.net/index.php?topic=45811.0)
