# Package Naming
Similar to the Branches, we also define some rules for the naming of [Java Packages](https://docs.oracle.com/javase/tutorial/java/concepts/package.html) for our Standard Interfaces.

The rules are quite simple, though. We don't want to unnecessary limit you, it's just some basic instructions to ensure a level of consistency across the interfaces, which keeps it easy for developers to work with them.
This leads to better recognition and helps developers getting used to it more quickly.

Our Example Interface is the Spawn Service again - it handles Spawns and is at Version 1.x.x! Now, let's go for it!

All herein used Placeholders will be explained alter on this page! Placeholders are values written _italic_ and surrounded by {curly brackets}.

**The package name of an standard interface should _start_ like this:**
> org.plugin_standards._{name}_._v{semver.MAJOR}_.api

**So, the package of our Spawn Service would be:**
> org.plugin_standards.spawn.v1.api

***
## Placeholders

### _{name}_ 
> A name that is derived from the topic the Service serves. The people will help you to define a **simple and descriptive** name for your interface, together. Just open up an Issue and tell us what you wan't to do. =)

Examples:
* Spawn Service: Access to global and per-world Spawn locations -> _Spawn_
* Home Service: Access to players home locations -> _Home_
* Hardware Economy Service: Currencies bound to items -> _HardwareEconomy_

### _v{semver.MAJOR}_
> This is a reference to Semantic Versioning aka. semver. (See [semver v2.0.0](https://semver.org/spec/v2.0.0.html))
> The MAJOR part of your version number shall be used in the branch name to quickly identify compatible versions of your interface.

For example: If your interfaces' version is 7.3.9, your semver.MAJOR is 7, prefixed with a 'v' character, which means "version". And there you have your version parameter! 

## Basic Examples
Following the previous examples, your packages will look like this:

* **org.plugin_standards.spawn.v1.api** -> Spawn Service, Version 1.x.x
* **org.plugin_standards.home.v3.api** -> Home Service, Version 3.x.x
* **org.plugin_standards.hardware_economy.v0.api** -> Hardware Economy Service, Version 0.x.x

### Important Notes
The Versions 0.x.x are for initial development, as per semver definition (See 4. at https://semver.org/spec/v2.0.0.html) and will definitely be incremented to 1.0.0 when we decide to standardize an requested interface.

You may (and should) use these version numbers when opening pull requests for new interfaces.
On existing interfaces, just increment the relevant PATCH or MINOR versions as needed, before opening a pull request.

## Further Package Structure
How you name your sub-packages after the ".api" part is mostly your decision.

These are the only exceptions, we want to get handled specifically: 
* Models should be kept in the "*.models*" sub-package
* Events should be kept in the "*.events*" sub-package
* Constants and Enums should be kept in the "*.constants*" sub-package
* Exceptions should be kept in the "*.exceptions*" sub-package

This helps other people to quickly find things and learn from your codebase to use it intelligently when programming.

**How you name any other sub-packages you may need, is entirely up to you.**

## Extended Example
We will reuse the Spawn Service as an example again.

* Service Name is *SpawnService*
* Version is 1.0.0

To show the effect of all guidelines in use, we add fictive Models, Events, etc.

**If you followed all guidelines, your package structure should look like this:**

* **org.plugin_standards.spawn.v1.api**
  * **.models**
    * *SpawnPoint.java*
  * **.events**
    * *WorldSpawnSetEvent.java*
    * *GlobalSpawnSetEvent.java*
  * **.constants**
    * *SpawnTypes.java*
  * **.exceptions**
    * *WorldSpawnOutOfWorldException.java*

