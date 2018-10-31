# Why standard interfaces for Bukkit Plugins? 
Did you ever write a plugin and wished to hook into other plugins to use their data and interact with them?
You probably did. Was ist _easy_ or _comfortable_ for you as an third party to hook into a foreign codebase, knowing it could change from one day to another and break your plugin?
Well, probably not.

While there are a good amount of plugins that come with a kinda _stable_ and simple, well documented, API - most plugins does not provide this favor.

And you still have another burden to carry, if you want your plugin to support a wide range of other plugins.
You'll have to hook into each one of those plugins and care about more and more integrations that may break tomorrow.

**But there is hope!**
Look at this gem, [Vault](https://github.com/MilkBowl/Vault)!
Vault follows a very similar concept but with the same target - making the life of developers and server owners easier by providing unified, standard interfaces that all plugins can hook into, either as _provider_ or _consumer_.
Vault currently provides standard interfaces for (virtual, single currency) Economy, Permissions and Chat Handling. These are widely used by thousands of plugins, and by now there are also many integrations for lots of different Economy, Permsission and Chat Plugins.
Some of these integrations are provided by the plugins directly or has been added to Vault, so the next version of Vault ships with integrations for _your_ plugin included! Not bad, hm?

**We want to build upon this great concept and even take it some steps further!**
In Vaults docs is a statement that says they wish to extend in the future. They did not really extend it, though, which could have different reasons.

We suspect the major problem is, that they are _locked_ in the [dependency hell](https://en.wikipedia.org/wiki/Dependency_hell) at some point.

See this [Issue](https://github.com/MilkBowl/Vault/issues/527) from 2014 for example. The 1.7.x Era began.

UUIDs became a thing and Vault had to update their interfaces to keep getting used by "modern" developers.
But how would they do this without breaking older plugins?
Well, they came across with a solution, but its still not adapted by all plugins, so they can't let go of some deprecated methods without losing integration with these older plugins.
In the issue i linked above, you can find this quote which really nails it:
> Vault can't update until all implemented plugins update. Its that simple.

Overall, Vault made a great step forward and saved many developers and many server owners a lot of hassle and headaches, because they gave both the best thing about Bukkit Plugins back. **Choice!**

**We learned from its pitfalls and extended the concept to ensure long term stability and integrity of our interfaces, _without_ blocking or delaying advancements.**

We aim to provide several general purpose interfaces for things like Warps, Homes and Spawnpoints for example.
These topics are quite simple and there are thousands of plugins providing such functionality - nearly always the same way, but you still would have to hook into all of them, if you wish to work with their data.

Such simple tasks should not require such a hassle.

We want to stop this by providing _simple_ and _sane_ standard interfaces that will cover the vast majority of everyday use cases.

**Our mission is to simplify the communication between minecraft addons like plugins in order to fullfill the goal of making the life of developers and server owners easier - again!**