## Access Broker

**Installer fails with message, _"Service 'Kumo Access Broker Agent' (KumoAccessBrokerAgent) failed to start."_**

When the Access Broker service starts it attempts to contact the Portal and register itself for use. The service will fail to start if this process can't complete.

* Confirm that the Access Broker VM can reach the public internet. The Access Broker service must be able to contact the portal over HTTPS in order to start.
* Confirm that the Access Broker certificate is valid for Client Authentication and Server Authentication. The Access Broker and Portal perform mutual certificate authentication upon establishing a connection. If the Access Broker certificate is not valid for Client Authentication the mutual certificate authentication will fail.

## Client

**Client starts but fails with message, _"No authentication servers could be found to authenticate your session."_**

Upon starting up the Client requests a list of available Access Brokers from the Portal. If no Access Brokers are available the Client can't authenticate the user session.

* Confirm that an Access Broker has been installed and that the service is running.
* Confirm that an Access Broker has been marked as __enabled__ in the Agents > Access Brokers section of your admin Portal.

**Client starts but fails with message, _"Your session could not be authenticated. Please ensure that your computer is joined to the domain."_**

The Client must successfully connect to and perform domain authentication with an Access Broker prior to fetching a user's storage profile from the Portal.

* Confirm that network connectivity exists between the Client and the Access Broker on the port selected during installation. Firewall rules must be in place to allow inbound TCP connections to the Access Broker on the selected port.
* Confirm that the Client machine is joined to an AD domain.
* Confirm that the Access Broker VM is joined to an AD domain.
* If your institution runs multiple domains, confirm that the Client and Access Broker machines are joined to the same domain, or that a trust exists between the domains to which they are independently joined.