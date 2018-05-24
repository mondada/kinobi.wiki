Patch definitions contain information regarding a software titles version history, installation components, dependencies, capabilities, and more.

For more information, see [*Jamf Pro External Patch Source Endpoints*](https://www.jamf.com/jamf-nation/articles/497/jamf-pro-external-patch-source-endpoints) on Jamf Nation.

![Jamf patch defintion diagram](https://github.com/mondada/kinobi/blob/master/docs/images/definitions.svg)

*Each box represents a data object. Green boxes indicate a required objects, while blue boxes indicate optional objects.*

## Software Titles

A software title is defined by the following criteria:

* Name
* Publisher
* Application Name *(deprecated)*
* Bundle Identifier *(deprecated)*
* Current Version
* ID

Software titles are also defined by the following objects:

* Extension Attributes *(optional)*
* Requirements
* Patches

Software titles **must** have at least one requirement object and one patch object defined in order to be valid.

### Requirements

Software title requirement objects are used to determine which computers in your environment have this software title installed, and are defined by a combination of the following criteria:

* Application Bundle ID
* Application Title
* Application Version
* Architecture Type
* Boot Drive Available MB
* Drive Capacity MB
* Make
* Model
* Model Identifier
* Number of Processors
* Operating System
* Operating System Build
* Operating System Name
* Operating System Version
* Optical Drive
* Platform
* Processor Speed MHz
* Processor Type
* SMC Version
* Total Number of Cores
* Total RAM MB

**Extension Attributes (EAs) can also be used as a criteria. Each EA will appear as a separate selectable criteria. These EAs must be created separately to those within Jamf Pro.**

**The operators presented are dependent on the selected criteria, and an alert will be shown if an operator has been changed as a result of a change in criteria.**

### Patches

A software title patch object is used to outline software title version information, and one patch object is equivalent to one software title version. 

A software title patch object is defined by the following criteria:

* Version
* Release Date
* Standalone *(used for reporting purposes only)*
* Minimum Operating System *(used for reporting purposes only)*
* Reboot

Patches are also defined by the following objects:

* Components
* Dependencies *(unsupported)*
* Capabilities
* Kill Applications *(optional)*

Software title patches **must** have at least one patch component object and one patch capability object defined in order to be valid.

#### Patch components

A patch component object defines the elements that comprise the software title patch, and is defined by the following criteria:

* Name
* Version

**At this time, only one element is supported by Jamf Pro.**

#### Patch capabilities

Capabilities objects are used to determine which computers in your environment have the ability to install and run this software title patch. These are defined by a combination of the following criteria:

* Application Bundle ID
* Application Title
* Application Version
* Architecture Type
* Boot Drive Available MB
* Drive Capacity MB
* Make
* Model
* Model Identifier
* Number of Processors
* Operating System
* Operating System Build
* Operating System Name
* Operating System Version
* Optical Drive
* Platform
* Processor Speed MHz
* Processor Type
* SMC Version
* Total Number of Cores
* Total RAM MB

**Extension Attributes (EAs) can also be used as a criteria. Each EA will appear as a separate selectable criteria. These EAs must be created separately to those within Jamf Pro.**

**The operators presented are dependent on the selected criteria, and an alert will be shown if an operator has been changed as a result of a change in criteria.**

**Capabilities are typically defined by *Operating System Version*, and this should match the minimum operating system defined in the patch.**