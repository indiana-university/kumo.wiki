The Kumo Access Broker Agent is a Windows service that provides integrated, domain-level authentication of Clients connecting to the Kumo service. It runs as the 'Network Service' user and communicates with the Kumo Portal and installed Clients over HTTPS. Like the client, the Kumo Access Broker Agent is pre-configured to work with @member. It is <em>your responsibility</em> to provision and secure a Windows Server to host the Access Broker Agent. 

## Requirements

* Windows Server 2019 or newer, joined to your domain *(older versions back to Windows Server 2012 R2 are still supported, but no longer recommended for new deployments)*
* .NET Framework 4.8
* Server should Support TLS 1.2 See [instruction for Adding TLS 1.2 Support on Windows Server and Installing .NET Framework 4.8 Runtime](https://github.com/indiana-university/kumo/wiki/Troubleshooting#adding-tls-12-support-on-windows-server-and-installing-net-framework-48-runtime)
* **A valid, single-domain TLS certificate for the Access Broker's hostname with the Server Authentication EKU (`1.3.6.1.5.5.7.3.1`).** Any publicly trusted CA (e.g., InCommon / Sectigo). **Client Authentication EKU is no longer required** as of version 2026.7.7 (see note below).

### Note on certificate requirements (applies to version 2026.7.7 and later)

Prior to version 2026.7.7, the Access Broker required a single certificate carrying **both** Server Authentication and Client Authentication EKUs. This dual-EKU requirement was no longer compatible with the direction of the public CA ecosystem:

- CA/Browser Forum Baseline Requirements (ballot SC-080) prohibit public CAs from including the Client Authentication EKU on newly-issued publicly trusted TLS certificates.
- Google's Chrome Root Program policy enforces this for publicly trusted TLS certificates issued after March 15, 2027.

**Starting with Access Broker Agent 2026.7.7**, the Broker authenticates to the Kumo Portal via an HMAC-SHA256 signed request header instead of mutual TLS (mTLS). The practical implications:

- Only **Server Authentication** EKU is required on the Broker's local TLS certificate.
- Any SC-080-compliant publicly trusted TLS cert (InCommon, Sectigo, DigiCert, etc.) satisfies the requirement — no dual-purpose cert, no separate client-auth cert.

**If your current certificate is approaching expiration:** upgrade your Access Broker Agent deployments to 2026.7.7 or later *before* renewing the certificate, so your new Server-Authentication-only certificate is accepted.

## Recommended System Configuration

We recommend that you provision at least two Access Brokers, each with 2+ virtual cores and 4+ GB memory. Multiple Access Brokers will allow for simple load balancing and redundancy.

## Installation Process

1. Make sure the TLS certificate for the Broker's hostname (FQDN) is already installed in the `LocalMachine\Personal` store with an accessible private key. The installer auto-detects the certificate — you do not need to pick one. 
2. Start the Access Broker installation by double-clicking the downloaded MSI installer package.
3. You'll be asked to confirm the broker's hostname (FQDN) and the port the Broker should listen on. The installer will automatically select the matching certificate from the Local Machine store and then apply the following system changes:
   - The 'Network Service' account will be granted read access for the selected SSL certificate.
   - The 'Network Service' account will be granted listening rights on the selected port.
   - The selected port will be bound to the selected SSL certificate (via `netsh http add sslcert`).
4. The Access Broker will attempt to start as the final installation step. If it starts the installation will finish successfully.
5. Once the Access Broker has started and the installation has completed, browse to the *Admin > Access Brokers* tab in the Kumo Portal. You should see an entry for the machine name of the server on which you just installed the Access Broker.
6. Verify that the host name and port are correct, check the <em>Enabled</em> box, and <em>Save</em> your changes.
7. Restart the Access Broker service. It will now be able to authenticate Client requests.
        
Installation errors will be logged with the Windows Application log under the source 'Kumo Access Broker Agent'. If you experience problems during installation please refer to our <a href="https://github.com/indiana-university/kumo/wiki/Troubleshooting#access-broker">Troubleshooting</a> document.

You can disable the Access Broker at any time by unchecking the <em>Enabled</em> box.

## Ports

The Access Broker will open a single TCP port (9091 by default) to receive HTTPS traffic from clients. You must ensure that this port is open to receive inbound traffic on all firewalls that sit between your deployed Clients and Access Brokers. Additionally, you will need to make sure the Access Broker agent can send requests to your Kumo portal.

## Updating Certificates

When the SSL certificate associated with your Access Broker approaches expiration, do the following — **you do not need to uninstall or re-run the installer**:

1. Install the new certificate into the `LocalMachine\Personal` store. The new certificate must have the Broker's hostname (FQDN) as its Common Name (CN), include the Server Authentication EKU, and have an accessible private key.
2. Restart the **Kumo Access Broker Agent** service (`Restart-Service KumoAccessBrokerAgent` from an elevated PowerShell prompt).
3. On startup, the service automatically detects the new certificate, updates the `netsh http` SSL binding on the configured port, and re-registers with the Kumo Portal.
4. Once the service is running, the old certificate may be removed from the store if desired.

If both the old and new certificates for the same hostname are present in the store, the Agent selects the one with the most recent **NotBefore** date.