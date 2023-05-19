To begin with, you will need at least one proxy server in the form of URIs, such as `ss://...` or `trojan://...`. Usually these are provided by paid services. You may also want to self-host a proxy server, which is out of this wiki's scope. The protocol combos for the proxy servers might not be fully supported by YtFlowCore, hence you are recommended to read through [YtFlowBook] and find out available protocol/transport/obfs/tls plugins and their parameters like `cipher` for Shadowsocks.

> **Note** YtFlow does not host or provide any proxy servers.

## Install YtFlow

Go to [YtFlow releases] page, find a latest prerelease of YtFlowApp (next). In the Assets section, there should be an app package with name like `56263bdbai.YtFlow_x.y.z.0.AppxBundle`. Download the app package, open and click Install.

## Configure VPN connection

A one-time set up is required before YtFlow can start a connection. Go to System Settings app > Network & internet > VPN, create a new VPN connection with:

- VPN Provider: `YtFlow`
- Connection Name: `YtFlow Auto`
- Server name or address: `https://github.com/YtFlow`

and other fields with default values. 

[YtFlowBook]: https://ytflow.github.io/ytflow-book/
[YtFlow releases]: https://github.com/YtFlow/YtFlowApp/releases
