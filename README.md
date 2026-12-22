# V2Scale

V2Scale is an Android client based on [v2rayNG](https://github.com/2dust/v2rayNG) with built-in Tailscale or Headscale connectivity. It combines proxy access and tailnet access in a single VPN connection.

## Features

- Configure proxy servers, subscriptions, and v2rayNG routing rules.
- Connect to a tailnet and use MagicDNS.
- Route selected domains and subnets through the tailnet.

## Getting started

1. Install the APK for your device's architecture and open the app.
2. Add a proxy profile or import a subscription.
3. To access your tailnet, open "Tailnet" in settings and configure a connection to Tailscale or your Headscale server.
4. Configure the necessary routing rules and start the VPN. Confirm the system connection request when prompted for the first time.

## License

The project is distributed under the [GPL-3.0](LICENSE) license. The `libv2scale` component is distributed under [LGPL-3.0](libv2scale/LICENSE); dependencies have their own licenses.
