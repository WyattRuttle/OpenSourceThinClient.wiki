
# What is OpenVPN?

OpenVPN is Full-featured SSL VPN which implements OSI layer 2 or 3 secure network extension using the industry standard SSL/TLS protocol.


#  **The OpenVPN Advantages.**

1-Easy Setup.

2- No X509 PKI to maintain.


# **The OpenVPN Disadvantage.**

1- Limited scalability (one client, one server) 

2- Lack of Perfect forward secrecy, key compromise result in total disclosure or previous sessions.

3- Secret key must exist in plaintext from on each VPN peer.

4-Secret Key must be exchanged using a per-existing secure channel.


# How to install OpenVPN?

Direct URL

[For Windows](https://openvpn.net/community-downloads/)


[For Debian](https://openvpn.net/community-resources/sig/)


For Linux distribution (Using RPM package).


# Install and Setup.

* First Build binary RPM file

`rpmbuild -tb openvpn-[version].tar.gz`

* Once i have the rpm file, i can install with usual or upgrade.

`rpm -ivh openvpn-[details].rpm`

Upgrade

`rpm -Uvh openvpn-[details].rpm`


# How To?

https://openvpn.net/community-resources/how-to/




