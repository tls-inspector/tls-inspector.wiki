## What Is an HTTPS Proxy?

An HTTPS proxy is a setting on your device that redirects all outbound web requests through a specific server before being sent off to the original destination. HTTPS proxies are often confused for VPNs, however they have a critical difference - unlike most VPNs, HTTPS proxies involve the decryption of protected traffic. This means that traffic which is normally protected from a VPN server is entirely visible to an HTTPS proxy server. This traffic can include secret information such as passwords, and can also be manipulated or replaced.

HTTPS proxies are typically legitimately used by developers or other technicians, and by enterprises for securing devices. However, due to the nature of being able to monitor and manipulate web traffic, they are often used by hackers or other malicious actors.

> [!CAUTION]
> If you are unsure as to why an HTTPS proxy is enabled on your device, seek assistance from Apple Support or a trusted friend. **Avoid using your device unless strictly necessary.**

HTTPS Proxies can be configured for only Wi-Fi and Ethernet connections. Cellular connections such as 5G or LTE cannot have an HTTPS proxy configured on iOS or iPadOS.

## How to Check for and Disable an HTTPS Proxy?

1. Open the "Settings" App on your device
2. Tap on "Wi-Fi"
3. Tap the ⓘ button on the Wi-Fi network you are currently connected to.
4. Scroll to the bottom and tap on "Configure Proxy"
5. Tap "Off" and then tap "Save"

You will need to repeat this for other Wi-Fi networks that you use.

> [!CAUTION]
> If you are unable to disable the HTTPS proxy configuration, your device may have a configuration profile installed that is making the configuration mandatory. If you are unsure as to why this configuration may be present, seek immediate assistance from Apple Support or a trusted friend. Avoid using your device if possible.

## Why Does TLS Inspector Not Support HTTPS Proxies?

TLS Inspector does not allow you to inspect a host when an HTTPS proxy is configured on the device. Trying to inspect a host with a proxy configured will result in the following message being displayed:

<img src="https://github.com/tls-inspector/tls-inspector/assets/1607109/dbd1da7b-b7dd-4e10-b58b-009e6d0627e5" height="400px" />

On iOS, iPadOS, and macOS, apps are encouraged to utilize an Apple-provided programming interfaces (API) to perform HTTP and HTTPS requests. This API is where the HTTPS proxy configuration is applied, and requests are automatically modified.

However, TLS Inspector does not operate at the HTTP or HTTPS layer, instead operating at a layer above it - the transport layer. Therefor, TLS Inspector does not utilize the Apple-provided APIs as part of the inspection process, instead using more generic networking tools. As a result, the HTTPS proxy configuration does not apply to the app.

To avoid possible confusion or misleading results, TLS Inspector refuses to perform an inspection when a proxy is configured. 