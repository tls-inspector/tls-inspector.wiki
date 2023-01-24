# History of TLS Inspector

TLS Inspector is an iOS and iPadOS application for inspecting TLS server certificates. The core principle of this app is to be a simple, little tool that surprises users with its features and abilities.

TLS Inspector, originally named _Certificate Inspector_, was created by [Ian Spence](https://twitter.com/ecnepsnai) after discovering that the free WiFi offered on a [BC Ferries](https://en.wikipedia.org/wiki/BC_Ferries) vessel was performing HTTPS interception, also known as a "Man in the Middle (MITM)" attack. Although this was likely due to a misconfiguration, Ian wanted to verify if it was malicious. After searching the app store for tools that could be used to inspect the certificates of a website, Ian found that that only option was unsatisfactory. Being familiar with the OpenSSL software library, Ian felt that he could write an app to meet his needs.

Work began on [March 30th 2016](https://github.com/tls-inspector/tls-inspector/commit/beda80cc2cf3c075a47ecfa56e41c337e2770971) and 12 days later, April 11th, version 1.0 was released to the public on the app store.

In 2017 the app, now called TLS Inspector, caught the attention of cryptologist [Kenn White](https://twitter.com/kennwhite), who reached out to Ian and provided invaluable feedback. After a short and intensive development cycle, TLS Inspector graduated from a small proof-of-concept into the tool it is today, with release 1.5 being the first where the app gained widespread use.

Today, Ian continues to improve on TLS Inspector while sticking close to his original goal, but now also a new goal: social good.