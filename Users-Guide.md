# The Main View

<img src="https://raw.githubusercontent.com/wiki/tls-inspector/tls-inspector/tlsinspector_main_page.png" height="400px" />

On the main view of TLS Inspector you'll find a text field for performing an inspection, a list of hosts you recently inspected, as well as access to app information and options through the "..." button.

## Inspect a Host

To inspect a host you need to provide either a host name or IP address. TLS Inspector supports the following name and address types:

- Fully qualified domain name `www.google.com`
- Non-qualified domain name `home`
- IPv4 addresses without a port `192.168.1.1`
- IPv4 addresses with a port `192.168.1.1:8443`
- IPv6 addresses without a port `fe80:acab::1`
- IPv6 addresses with a port `[fe80:acab::1]:8443`  
  _Note: when a port is specified, the IPv6 address must be wrapped in brackets as per the example above._

### Advanced Inspection

<img src="https://raw.githubusercontent.com/wiki/tls-inspector/tls-inspector/tlsinspector_advanced_inspection.png" height="400px" />

Tapping the gear icon on the query text field will open the Advanced Inspection view. This view lets you specify advanced connection parameters for inspecting a host.

- **Domain Name or IP Address**: The domain name or IP address requested for inspection. If no value is provided in the _Host IP Address_ field, the app will connect to the host specified by the value in this field. This field controls the value of the _Server Name Indication_ extension of the TLS handshake.
- **Port**: Optionally specify the TCP port to connect to. Defaults to 443 and takes precedence over any port that's specified in the _Domain Name or IP Address_ field.
- **Host IP Address**: Optionally specify the IP address to connect to. If omitted, the _Domain Name or IP Address_ field's value is used.
- **Use IP Version**: Optionally force the use of IPv4 or IPv6, or let your device decide.

## Manage Recently Inspected Domains

<img src="https://raw.githubusercontent.com/wiki/tls-inspector/tls-inspector/tlsinspector_recently_inspected.png" height="400px" />

From the main view, you can quickly re-inspect any host you have previously inspected. TLS Inspector will save up-to 5 of the last successful inspections on your device.

You can swipe to delete any of the individual hosts should you wish to delete them. You may disable this feature in the application options view, which is described further in this document.

# Certificate Chain & Connection Information

<img src="https://raw.githubusercontent.com/wiki/tls-inspector/tls-inspector/tlsinspector_certificate_list.png" height="400px" />

Once TLS Inspector has finished inspecting a host, the details of the connection are presented to you. This page contains the following information:

- The trust result of the connection
- The certificates presented by the server, and any matching root CA certificate from the system
- Details about the TLS connection, including the protocol version and ciphersuite

The certificates are ordered from most specific to most generic, with the first certificate being the "server" or "leaf" certificate and the last certificate (if present) typically being the root CA certificate. TLS Inspector supports inspecting hosts with up-to a maximum of 10 certificates.

When TLS Inspector is collecting the certificate chain, it asks your iOS device for the appropriate root CA certificate from its collection. Do note, however, that sometimes the exact root CA certificate picked by your device may differ than what you see on other devices. This is typically due to Cross Signing, which is a standard industry practice and not a concern.

## HTTP Headers

<img src="https://raw.githubusercontent.com/wiki/tls-inspector/tls-inspector/tlsinspector_http_headers.png" height="400px" />

If TLS Inspector detects that you're inspecting an HTTPS server, the app will also show any HTTP headers presented by the server to the app during inspection.

# Certificate Details

<img src="https://raw.githubusercontent.com/wiki/tls-inspector/tls-inspector/tlsinspector_certificate_details.png" height="400px" />

If you tap on any of the certificates presented by the host during inspection, you can view detailed information about that certificate.

_Tip: You can customize what types of fingerprints are shown here in the app's options_

# Configure TLS Inspector

<img src="https://raw.githubusercontent.com/wiki/tls-inspector/tls-inspector/tlsinspector_options.png" height="400px" />

From the main view you can access TLS Inspector's options by tapping the "..." button in the top left.

## General

- **Remember Recent Lookups**: Controls if the app will remember the last 5 recent lookups. Turning this off will delete all lookups.
- **Show HTTP Headers**: Controls if the app will try to fetch HTTP headers when inspecting a host.
- **Show Tips**: Controls if the "Did You Know?" section appears on the main view.

## Certificate Status

- **Query OCSP Responder**: Controls if the app will perform an OCSP check against supported certificates. OCSP has slight privacy implications, but is an industry standard.  
  _Note: Turning off this setting does not fully prevent any OCSP check from occurring. Your device may still perform a check as part of certificate validation, which is beyond our control._
- **Download & Check CRL**: Controls if the app will download certificate revocation lists and check for matching certificates. Enabling this option will result in larger data usage by the app.

## Fingerprints

Options in this section control which types of fingerprints are shown when viewing a certificates details.

## Advanced Options

**Warning:** the controls in the Advanced Options page are meant only for experienced users. Incorrect settings can prevent TLS Inspector from working correctly or may cause the app to return invalid results.

### Crypto Engine

Controls which engine is used when connecting to the target host.

- **Apple - Modern**: Uses Apple's proprietary Network Framework. This is the default framework used by Apple in Safari and by most third-party apps.
- **Apple - Legacy**: Uses Apple's proprietary SecureTransport library. This is a legacy library that does not support newer TLS versions.
- **OpenSSL**: Uses the open-source OpenSSL library. OpenSSL is widely used by many applications and servers and offers greater controls than Apple engines.

If OpenSSL is selected, you can also specify the ciphers accepted by TLS Inspector. Accepted values are described in the [OpenSSL documentation](https://www.openssl.org/docs/man3.0/man1/openssl-ciphers.html).
