## Sections

[Installation](#installation)  
[Client Configuration](#client-configuration)  
[OS Configuration](#os-configuration)  

## Installation

### Requirements

 - Mac OS 10.9+  
 - [OSXFUSE 2.8.2](http://osxfuse.github.io)
 - The workstation must be [actively joined to your domain]() and have a [valid Kerberos ticket-granting ticket (TGT)]() on login.

### Installation Notes

OSXFUSE is a virtual file system driver for Mac OS X.

[Top](#sections)

## Configuration

### Client Configuration

The Kumo Client executable has a settings file that can be customized to fit your environment. This file is located at `/usr/local/libexec/Kumo.app/Contents/Resources/Settings.json`. The available customizations are listed here.

#### promptForProfile
*Default value*: `true`  
 
If the user does not have a Kumo profile, prompt them to create one. If they accept (by clicking *Setup*) they will be taken to the Kumo portal. The user can also dismiss the prompt (by clicking *Not now*) and optionally elect to not be prompted in the future (see '[allowIgnoreProfilePrompt](#allowignoreprofileprompt)' setting below.) 

#### profilePromptText
*Default value*: `Would you like to configure secure access to your cloud and local files?`  

The message to show users when prompting them to create a profile.

#### allowIgnoreProfilePrompt
*Default value*: `true`  

Allow users to choose to never again be prompted to create a storage profile again. 

[Top](#sections)  

## OS Configuration

### Domain Membership

### Kerberos TGT On Login

[Top](#sections)  