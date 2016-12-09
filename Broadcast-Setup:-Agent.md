The Kumo Broadcast Agent is a Windows service that enables the distribution of data to local Windows file servers within your domain. It runs as the 'Network Service' user and communicates with the Kumo Portal over HTTPS. The Broadcast Agent is pre-configured to work with your Kumo tenant. It is <em>your responsibility</em> to provision and secure a Windows Server to host the Broadcast Agent.

## Requirements

* Windows Server 2008+, joined to your domain
* .Net 4.5 Framework
* A valid, single-domain SSL certificate that supports both Client and Server Authentication. (This can be the same certificate that is used for the Access Broker.)

## Installation Notes

* To install the Broadcast Agent, simply launch the MSI.
* Once the installation completes, browse to the *Agents > Broadcast Agents* tab of the Kumo Portal. You should see an entry for the machine name of the server on which you just installed the Broadcast Agent.  
  * Verify that the host name and port are correct, check the <em>Enabled</em> box, and <em>Save</em> your changes.
  * Restart the Broadcast Agent service. It will now be able to process Broadcast tasks.
