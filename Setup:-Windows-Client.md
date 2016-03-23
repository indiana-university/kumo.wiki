<pre>
foo <b>foo</b> foo
</pre>

## Installation

### Requirements

 - Windows 7+ or Windows Server 2008+, joined to your domain  
 - .Net 4.5 Framework

### Installer Flags

 - `NOSTARTUP`: The installer will by default create a Kumo Client startup item for all users of the system. Use this flag to prevent the creation of the startup item. If you use this flag, we've documented some strategies to launch the Kumo Client when a session starts.

### Notes

In addition to the client executable, a [virtual file system driver](https://www.eldos.com/cbfs/spec.php#product) will be installed.

## Configuration

### Client Configuration

The Kumo Client executable has a settings file that can be customized to fit your environment. This file is located at `C:\Program Files (x86)\Indiana University\Kumo\Client\Client.exe.config`. The available customizations are listed here.

#### drivesToUse
*Default value*: `ijklmnopqrstuvwxyz`  

Specify the unreserved drive letters for your environment.  The client will select from this list and exclude any drives letters that are currently in use.
    
#### cleanUpTempData
*Default value*: `true`  

The client caches data in a per-user temp folder (nominally c:\Users\<USER>\AppData\Local\Temp). When closing, the client can optionally attempt to clean up this temporary data.

### enforceExcelTimestampFlush
*Default value*: `true` 

Excel timestamps files in such a way that it can erroneously detect 'phantom edits' for files stored on network drives. This manifests as a jarring message to the user that someone else may have made changes to their file, even when no one else is working on it. The cloud-facing drives are seen as network drives by Windows and are subject to this behavior. This option applies a registry key to HKCU that resolves this behavior in most cases. [More info](http://support.microsoft.com/kb/2553073).
 
#### minAutosaveInterval 
*Default value*: `10` (minutes)  

Some applications, notably Microsoft Access, save data in such a way as to not immediately trigger a file upload. Those applications frequently flush data to disk, and we can interpret that as a signal to autosave a user's work. This setting modifies the minimum delay, in minutes, between autosaves. Set the interval to '0' in order to disable autosaving. Please note that setting this interval too low can degrade the user experience.  

#### promptForProfile
*Default value*: `true`  
 
If the user does not have a Kumo profile, prompt them to create one. If they accept (by clicking *Setup*) they will be taken to the Kumo portal. The user can also dismiss the prompt (by clicking *Not now*) and optionally elect to not be prompted in the future (see '[allowIgnoreProfilePrompt](#allowignoreprofileprompt)' setting below.) 

#### profilePromptText
*Default value*: `Would you like to configure secure access to your cloud and local files?`  

The message to show users when prompting them to create a profile.

#### allowIgnoreProfilePrompt
*Default value*: `true`  

Allow users to choose to never again be prompted to create a storage profile again. 

### Auto-start Configuration

If you elected to install the Kumo Client with the `NOSTARTUP` flag, or startup items are disabled in your environment, you will need to do some extra work to ensure that the Kumo Client launches when the user's logs in. Two strategies are documented here based on whether your environment has [UAC](http://windows.microsoft.com/en-us/windows/what-is-user-account-control#1TC=windows-7) enabled.

#### With UAC *Disabled*

Open or create a login script and add the following script to the end of it.  This command launches the Kumo client and leaves it running in the background.

    start "" "c:\Program Files (x86)\Indiana University\Cloud Storage\Client\client.exe"

#### With UAC *Enabled*

UAC poses challenges when mapping a drive due to the fact Windows will in certain circumstances perform this operation with an elevated privilege token.  In this case the drive will be mapped but not visible to the user.  We’ve engineered the following solution to launch the client with the correct token:  
  
First, create a cmd script to run the following command.  You can store this script anywhere on the host machine.  In this example we’ll save the script to c:\login.cmd.  

```
start "" "c:\Program Files (x86)\Indiana University\Cloud Storage\Client\client.exe"
```

Next, create a scheduled task to run that script at user login.  This task can be imported from the XML shown in Figure 1.  A few notes:  
 1. Line 5: change the Author to a user in your domain  
 2. Line 9: change the Command path to reference to location of the script in step 1.  
 3. Line 14: change the GroupId to ‘<YOUR DOMAIN>\Domain Users’ in order for the script from step 1 to be executed as the logged-in user.  

<pre>
&lt;?xml version="1.0" encoding="UTF-16"?&gt;
&lt;Task version="1.2" xmlns="http://schemas.microsoft.com/windows/2004/02/mit/task"&gt;
  &lt;RegistrationInfo&gt;
    &lt;Date&gt;2012-08-14T14:42:47.4641918&lt;/Date&gt;
    &lt;Author&gt;<b>IU-CV-XAIDMPTST\Administrator</b>&lt;/Author&gt;
  &lt;/RegistrationInfo&gt;
  &lt;Actions Context="Author"&gt;
    &lt;Exec&gt;
      &lt;Command&gt;<b>C:\login.cmd</b>&lt;/Command&gt;
    &lt;/Exec&gt;
  &lt;/Actions&gt;
  &lt;Principals&gt;
    &lt;Principal id="Author"&gt;
      &lt;GroupId&gt;<b>ADS\Domain Users</b>&lt;/GroupId&gt;
      &lt;RunLevel&gt;LeastPrivilege&lt;/RunLevel&gt;
    &lt;/Principal&gt;
  &lt;/Principals&gt;
  &lt;Triggers&gt;
    &lt;LogonTrigger&gt;
      &lt;Enabled&gt;true&lt;/Enabled&gt;
    &lt;/LogonTrigger&gt;
  &lt;/Triggers&gt;
  &lt;Settings&gt;
    &lt;MultipleInstancesPolicy&gt;Parallel&lt;/MultipleInstancesPolicy&gt;
    &lt;DisallowStartIfOnBatteries&gt;true&lt;/DisallowStartIfOnBatteries&gt;
    &lt;StopIfGoingOnBatteries&gt;true&lt;/StopIfGoingOnBatteries&gt;
    &lt;AllowHardTerminate&gt;true&lt;/AllowHardTerminate&gt;
    &lt;StartWhenAvailable&gt;false&lt;/StartWhenAvailable&gt;
    &lt;RunOnlyIfNetworkAvailable&gt;false&lt;/RunOnlyIfNetworkAvailable&gt;
    &lt;IdleSettings&gt;
      &lt;StopOnIdleEnd&gt;true&lt;/StopOnIdleEnd&gt;
      &lt;RestartOnIdle&gt;false&lt;/RestartOnIdle&gt;
    &lt;/IdleSettings&gt;
    &lt;AllowStartOnDemand&gt;true&lt;/AllowStartOnDemand&gt;
    &lt;Enabled&gt;true&lt;/Enabled&gt;
    &lt;Hidden&gt;false&lt;/Hidden&gt;
    &lt;RunOnlyIfIdle&gt;false&lt;/RunOnlyIfIdle&gt;
    &lt;WakeToRun&gt;false&lt;/WakeToRun&gt;
    &lt;ExecutionTimeLimit&gt;P3D&lt;/ExecutionTimeLimit&gt;
    &lt;Priority&gt;7&lt;/Priority&gt;
  &lt;/Settings&gt;
&lt;/Task&gt;
</pre>

