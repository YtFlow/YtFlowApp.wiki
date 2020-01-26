# Installation
For sideloaded packages, see https://docs.microsoft.com/en-us/windows/application-management/sideload-apps-in-windows-10 .

# Configuration
Launch YtFlow app UI for configuration. In `Config` page, the default remote configuration will be used when connecting.

# Connect
Desktop users using v0.0.4 or later may connect the proxy directly through app UI. Otherwise, you may set up the VPN connection manually.

Go to <a href="ms-settings:network-vpn">Settings - VPN</a>, create a new VPN connection with:
- VPN Provider: `YtFlow`,
- Connection Name: `YtFlow Auto`,
- Server name or address: `any`.

Then, <del>select the VPN connection and click `Connect`.(only applicable for v0.0.3 or older)</del> switch on/off the VPN proxy through app UI.