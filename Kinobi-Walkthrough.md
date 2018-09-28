# Patching _Google Chrome_: a primer

Adding a new software title to Kinobi is a simple, eight-step process.

In this example, we will be creating a patch definition for *[Google Chrome](https://www.google.com/chrome/)*.

## 1. Creating a new software title

A software title is defined by the following criteria:

* Name
* Publisher
* Application Name *(deprecated)*
* Bundle Identifier *(deprecated)*
* Current Version
* ID

**As both *Application Name* and *Bundle Identifier* are deprecated criteria, these fields may be left blank.**

For this example, set:

* *Name* to **Google Chrome**
* *Publisher* to **Google**
* *Current Version* to **69.0.3497.100**
* *ID* to **GoogleChrome**

![Creating a new software title screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/new_software_title.png)

**A new software title cannot be enabled until at least one requirement and one patch has been defined.**

## 2. Adding a software title requirement

Software title requirements are used to determine which computers in your environment have this software title installed, and are defined by a combination of the following criteria:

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

For this example, set *Application Bundle ID* to **com.google.Chrome**.

![Adding a software title requirement screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/new_software_title_requirement.png)

## 3. Creating a software title patch

A software title patch is used to outline software title version information, and one patch is equivalent to one software title version. That is to say, a new patch must be created for each version of the software title in question.

A software title patch is defined by the following criteria:

* Version
* Release Date
* Standalone *(used for reporting purposes only)*
* Minimum Operating System *(used for reporting purposes only)*
* Reboot

For this example, set:

* *Version* to **69.0.3497.100**
* *Release date* to **2018-09-16T00:00:00Z**
* *Standalone* to **Yes**
* *Minimum Operation System* to **10.10**
* *Reboot* to **No**

![Creating a software title patch screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/new_patch.png)

**A new software title patch cannot be enabled until at least one capability and one component has been defined.**

## 4. Creating a patch component

A patch component defines the elements that comprise this software title patch version, and is defined by the following criteria:

* Name
* Version

**At this time, only one element is supported by Jamf Pro.**

For this example, set:

* *Name* to **Google Chrome**
* *Version* to **69.0.3497.100**

![Creating a patch component screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/new_patch_component.png)

## 5. Adding patch component criteria

Capabilities are used to determine which computers in your environment have this specific software title patch version installed. These are defined by a combination of the following criteria:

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

For this example, set:

* *Application Bundle ID* to **com.google.Chrome**
* *Application Version* to **66.0.3359.181**

![Adding patch component criteria screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/new_patch_component_criteria.png)

## 6. Adding computer capability criteria

Capabilities are used to determine which computers in your environment have the ability to install and run this software title patch. These are defined by a combination of the following criteria:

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

For this example, ensure *Operating System Version* is **greater than or equal** to **10.10**.

![Adding computer capability criteria screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/new_patch_capability.png)

## 7. Enabling software title patches

Having created both a software title and an initial patch, and with all criteria now being met, both the patch and software title can be enabled.

From the *Patch* tab within the *69.0.3497.100* patch, select **Enable**.

![Enabling software title patches screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/enable_patch.png)

## 8. Enabling software titles

Return to the *Software Titles* page, and select the **Enable** checkbox next to the newly-created *Google Chrome* software title.

![Enabling software titles screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/software_title_enable.png)

## Next Steps

**Congratulations! You have succesfully added Google Chrome to Kinobi, and provided its latest patch information.**

As new patches become available for Google Chrome, these can be added to Kinobi by following steps 3-7.