# Branch Naming
Each Service shall have their own branch and follow the given layout.
Any placeholder used below is displayed _italic_ and surrounded by curly brackets {} - they will be explained later on this page.

**The name of an branch should look like this:**
> api/_{name}_/_v{semver.MAJOR}_


***
## Placeholders

### _{name}_ 
> A name that is derived from the topic the Service serves. The people will help you to define a **simple and descriptive** name for your interface, together.

Examples:
* Spawn Service: Access to global and per-world Spawn locations -> _Spawn_
* Home Service: Access to players home locations -> _Home_
* Hardware Economy Service: Currencies bound to items -> _HardwareEconomy_

### _v{semver.MAJOR}_
> This is a reference to Semantic Versioning aka. semver. (See [semver v2.0.0](https://semver.org/spec/v2.0.0.html))
> The MAJOR part of your version number shall be used in the branch name to quickly identify compatible versions of your interface.

For example: If your interfaces' version is 7.3.9, your semver.MAJOR is 7, prefixed with a 'v' character, which means "version". And there you have your version parameter! 

## Examples
Following the previous examples, your branch names may look like this:

* **api/Spawn/v1** -> Spawn Service, Version 1.x.x
* **api/Home/v3** -> Home Service, Version 3.x.x
* **api/HardwareEconomy/v0** -> Hardware Economy Service, Version 0.x.x

### Important Notes
The Versions 0.x.x are for initial development, as per semver definition (See 4. at https://semver.org/spec/v2.0.0.html) and will definitely be incremented to 1.0.0 when we decide to standardize an requested interface.

You may (and should) use these version numbers when opening pull requests for new interfaces.
On existing interfaces, just increment the relevant PATCH or MINOR versions as needed, before opening a pull request.

