# HTTPS Proxy Support

> [!CAUTION]
> An HTTPS proxy is a configuration on your device that can be used to intercept and monitor network activity on your device. If you are unsure what a HTTPS proxy is and why one configured on your device seek immediate assistance from Apple support or a trusted friend. **Avoid using your device unless strictly necessary.**

TLS Inspector does not allow you to inspect a host when an HTTPS proxy is configured on the device. Trying to inspect a host with a proxy configured will result in the following message being displayed:

<img src="https://github.com/tls-inspector/tls-inspector/assets/1607109/dbd1da7b-b7dd-4e10-b58b-009e6d0627e5" height="400px" />

On iOS, iPadOS, and macOS, the HTTPS proxy setting will automatically proxy all HTTP and HTTPS requests to the configured proxy only if that request was made using Apple's HTTP APIs. This configuration will have no effect on apps that don't use Apple's APIs or those that aren't using HTTP/HTTPS.

TLS Inspector operates at the transport layer of the connection (TLS) rather than application layer (HTTPS). Therefore, the HTTPS proxy configuration has no effect on TLS Inspector and can produce confusing or misleading results as the inspection will bypass the proxy and connect directly to the target host.

**To disable an HTTPS proxy**

1. Open the _Settings_ app on your device
1. Tap on _Wi-Fi_
1. Tap on the Wi-Fi network you're currently connected to
1. Scroll to the bottom and tap on _Configure proxy_ under _HTTP Proxy_
1. Tap _Off_ then tap _Save_ in the top right