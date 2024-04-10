> [!CAUTION]
> These steps are only for development certificates. Distribution certificates must always be hardware-backed.

## Development Certificate

1. Renew certificate on developer.apple.com
1. Export both the certificate and private key as a PKCS#12 / P12 archive from Keychain Access
1. Extract the private key from the p12 archive: `openssl pkcs12 -in Certificates.p12 -nodes -nocerts | openssl rsa -out dev.key`
1. Extract the certificate from the p12 archive: `openssl pkcs12 -in Certificates.p12 -nodes -nokeys | openssl x509 -outform pem -out dev.crt`
1. Take the base64 contents of the PEM certificate `dev.crt`, remove all newlines, and update the "APPLE_DEVELOPMENT_CERTIFICATE" secret
1. Get the base64 value from the key `base64 -i dev.key | pbcopy` and update the "APPLE_DEVELOPMENT_PRIVATE_KEY" secret

## Provisioning Profile

1. Update the provisioning profiles to use the new development certificate
1. Get the base64 value from the profile `cat TLS_Inspector_Development.mobileprovision|base64|pbcopy` and update the "TLS_INSPECTOR_DEVELOPMENT_PROVISIONING_PROFILE" secret.
1. Do the same for the Inspect Certificate profile