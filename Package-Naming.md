# Package Naming
Like we did with the Branches, we also define some rules for the naming of the [Java Packages](https://docs.oracle.com/javase/tutorial/java/concepts/package.html) for our Standard Interfaces.

The rules are quite simple, though. We don't want to unecessary limit you, it's just some basic instructions to ensure a level of consistency across the interfaces, which keeps it easy for developers to work with them.
This leads to better recognition and makes it somewhat routinised over time for developers.

Our Example Interface is the Spawn Service again - it handles Spawns and is at Version 1.x.x! Now, let's go for it!

All herein used Placeholders will be explained alter on this page! Placeholders are values written _italic_ and surrounded by {curly brackets}.

**The package name of an standard interface should _start_ like this:**
> org.plugin_standards._{name}_._v{semver.MAJOR}_.api

**So, the package of our Spawn Service would be:**
> org.plugin_standards.spawn.v1.api


### This page is a draft and NOT COMPLETE YET! More content follows soon!