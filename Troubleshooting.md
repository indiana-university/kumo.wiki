## Access Broker

#### Installer fails with message, _"Service 'Kumo Access Broker Agent' (KumoAccessBrokerAgent) failed to start."_

When the Access Broker service starts it attempts to contact the Portal and register itself for use. The service will fail to start if this process can't complete.

* Confirm that the Access Broker VM can reach the public internet. The Access Broker service must be able to contact the portal over HTTPS in order to start.
* Confirm that the Access Broker certificate is valid for Client Authentication and Server Authentication. The Access Broker and Portal perform mutual certificate authentication upon establishing a connection. If the Access Broker certificate is not valid for Client Authentication the mutual certificate authentication will fail.

#### Installer fails with message, "NET Runtime version : 4.0.30319.0 - This application could not be started. This application requires one of the following versions of the .NET Framework: .NETFramework,Version=v4.8 Do you want to install this .NET Framework version now?"

* You need to install the .NetFramework version 4.8 in your Access Broker servers and try re-install the AB agent.

## Client

#### Client shows message on startup, _"An error occurred while sending the request."_

* Confirm that the machine running the Client has internet connectivity.

#### Client shows message on startup, _"No authentication servers could be found to authenticate your session."_

Upon starting up the Client requests a list of available Access Brokers from the Portal. If no Access Brokers are available the Client can't authenticate the user session.

* Confirm that an Access Broker has been installed and that the service is running.
* Confirm that an Access Broker has been marked as __enabled__ in the Agents > Access Brokers section of your admin Portal.

#### Client shows message on startup, _"Your session could not be authenticated. Please ensure that your computer is joined to the domain."_

The Client must successfully connect to and perform domain authentication with an Access Broker prior to fetching a user's storage profile from the Portal.

* Confirm that network connectivity exists between the Client and the Access Broker on the port selected during installation. Firewall rules must be in place to allow inbound TCP connections to the Access Broker on the selected port.
* Confirm that the Client machine is joined to an AD domain.
* Confirm that the Access Broker VM is joined to an AD domain.
* If your institution runs multiple domains, confirm that the Client and Access Broker machines are joined to the same domain, or that a trust exists between the domains to which they are independently joined.

#### You have an existing storage profile but the Client prompts you to create one

When a user logs into the Portal the institution's IdP sends a username with which we associate the user's storage profile. When the Client attempts to fetch that profile it authenticates with an Access Broker, at which time the user's AD User Principal Name (UPN) is resolved. The UPN resolved by the Access Broker match the username sent by the IdP in order for the Client to receive the appropriate storage profile. If they are not the same the Portal will not return a storage profile and the user will be prompted to create one. In that case will need to modify your IdP configuration to send usernames in the same format as AD UPNs.

To determine the username sent by your IdP:

1. Browse to https://*your-kumo-portal*/Claims.
1. Note the value in the *Username* field. **This is the username sent by the IdP.**

To determine the UPN resolved by your Access Broker:

1. Launch a Kumo client as a user for whom you'd expect a storage profile to exist.
1. RDP to your Access Broker server
1. Open Windows Event Viewer and browse to the *Application* logs.
1. Filter to logs for the service *KumoAccessBrokerAgent*
1. Look for log entries of the format "Successfully completed task 'fetch authentication token for *UPN*'"
1. Of those log entries find that appears to correspond with your account. **This is your AD UPN.**

#### Windows: You have an existing storage profile but nothing seems to happen on Windows login

By default a startup item is created for all users that will automatically launch the Client on login. In some system configurations the startup item will be ignored and the Client will not be launched. You can confirm that the Client has launched by checking for a *Kumo Client* process in the Task Manager.

It's also somewhat common for the client to be launched with elevated privileges, even if the user is not logged in as an administrator. As a result the storage can be mounted in such a way that it is not visible/available in the user's desktop session. The Kumo Client is able to detect that this is happening and will log it to the Windows Application log with the message, *The Kumo client has been launched with elevated permissions. If the user's desktop session is running with normal permissions then the drives mounted by Kumo will not be visible in Windows Explorer.*

The best way that we've found to resolve both of these scenarios is to launch the Client using a Scheduled Task that executes immediately after login. Please refer to [Client Setup: Windows](https://github.com/indiana-university/kumo/wiki/Client-Setup:-Windows#with-uac-enabled) for information on how to create and configure this Scheduled Task.

#### Windows: No drives are mapped and you see the error *“A volume has been accessed for which a file system driver is required that has not yet been loaded”* in the Windows Application event logs

This occurs when our vended virtual file system driver does not get installed properly. This can be resolved by uninstalling and reinstalling the client on the affected machine.