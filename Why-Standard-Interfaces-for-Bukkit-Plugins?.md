# Why Standard Interfaces for Bukkit Plugins?
## The Problem
Did you ever write a plugin and wished to hook into other plugins to use their data and interact with them?
You probably did. Was it _easy_ or _comfortable_ for you as an third party to hook into a foreign codebase, knowing it could change from one day to another and break your plugin?
Well, probably not.

While there are a good amount of plugins that come with a kinda _stable_ and simple, well documented, API - most plugins does not provide this favor and in the end, it is always _the one plugin_ you need right now. Meh.

And you still have another burden to carry, if you want your plugin to support a wide range of other plugins.
You'll have to hook into each one of those plugins and care about more and more integrations that may break tomorrow.

***

## Solve the Problem using Standard Interfaces
Using a Standard Interface can result in something like this:
![](http://i.epvpimg.com/19JTbab.png)
> Plugin names used here are absolutely fictive and does not reference any actually existing plugin that may 
> have the same name!

### The Advantages
* You are programming against **one** interface, not caring about the plugin that stands behind it!
* You **automatically** support every single plugin that implements the interface correctly!
* And on the other side, if your Plugin implements a Standard Interface as a Provider, _every plugin that can talk to the interface, can talk to your plugin_ **without any extra work** on any side!
* You only have to **care about your own plugin** again, instead of worrying about the _potentially changing or breaking API of 20 other plugins_!
* Server Owners can **choose** between your plugin and another, without binding themselves to one of them. If they wish to switch to or from your plugin, they can do this without any losses or pain. **And they will thank you for this!**

***

### "Oh, this sounds like [Vault](https://github.com/MilkBowl/Vault) - I'm doing this for years already!"
Well, yes. Our concept builds upon the spirit of Vault.

**And if you like working with Vaults Standard Interfaces, you'll very probable also like to work with ours!**

Altough, like everything, Vault has its pitfalls and we have learned from them and intensively thought about problems like the [dependency hell](https://en.wikipedia.org/wiki/Dependency_hell) when we created our standard interface concept.

By the way, have you ever used Vault for something else than **Economy**, **Permissions** or **Chat** hooks?
Nope - because it only provides interfaces for these tasks.

But why? There are so many general purpose tasks that can be summarized into a single standard interface.
It won't cover every single possible use case of course, but instead a _sane 95%+ coverage_ of what most plugins would do the same way, anyways.

## Possible Topics for Standard Interfaces
* Homes
* World Management
* Spawns
* Warps
* Item based Economy "Hardware Economy"
* Two- and Three-dimensional Claims (GriefPrevention- or WorldGuard-like freestyle Claims)
* Player Authentication, including 2FA (Something like AuthMe and its many clones)
* Shops
* Quests
* Statistics (not only minigame stuff, but usual player stats and the like)
* Logging & Restores
* Kits
* Plugin Management & Informations and Updates (something like PluginManager, PlugMan or Spiget)
* Database Connection Pooling & Provisioning (Central management of database connectivity)
* Configuration Management (Config files, Configs in databases for Webconfiguration for example, and so on)
* Inventory Menus (Maybe for custom Inventories bound to commands... or as a Developer Library)
* Internationalization (Message files, translations and co. in one place)
* And many more things that may grow far beyond the complexity of the listed examples!

> **Note:** Because of Vault and its wide usage, we _intentionally_ didn't list **traditional Economy**, 
> **Permission** and **Chat Management** in the list above (for now).

***

## It's your choice!
We only _offer_ you an solution for the problems we mentioned (and some more).
If you don't feel affected by these problems or otherwise don't feel the need to, _you don't have to use_ our Standard Interfaces.
We don't mind. ;)

**Our goal and our mission is to make the life of both the developers of Minecraft Addons and the Owners of the Servers using them a bit easier.**