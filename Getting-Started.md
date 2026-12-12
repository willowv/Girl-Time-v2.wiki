# Welcome to Girl Time!
Thanks so much for checking out my modpack. This modpack is a distillation of everything I think is fun about modded Minecraft. It gives a drive that I feel is missing in vanilla minecraft, and adds a lot of fun and color to the world. It's also a place for me to express some feelings about gender and being transmisogyny affected. You don't _have_ to be transfeminine to enjoy this modpack, but that is very much the target audience. For those of you who wouldn't claim that identity, I hope you still have fun, and that some part of it sticks with you.

## Getting Set Up
I recommend using either the [Modrinth App](https://modrinth.com/app) or [Prism Launcher](https://prismlauncher.org/) to download and set up Modpacks. They each have a built in browser for discovering new modpacks, and you can simply type in "Girl Time" under Modrinth to find this one. Note that you will need to have a valid Minecraft account you can log into to play.

Once you have an instance set up, you'll need to do one last finishing step before you launch the game, which is to set up the Java arguments in the instance settings. I carefully chose these arguments to optimize the performance of the pack, and without doing this, you may find things to be unplayable.

### Recommended Java Arguments
These aren't included in the settings exported when building a modpack, so you'll need to add them yourself. They're pretty important!
```
-XX:+UseZGC -XX:+ZGenerational -XX:ReservedCodeCacheSize=512m
```

#### Modrinth App
1. Click the vertical dots button on the instance, and open Settings
2. Go to Java and memory -> Customize
3. Drag the memory allocation slider to 11456 or type it in. This represents ~12GB of RAM allocation.
4. Add the arguments in the provided box. These tell Java to use advanced garbage collection and reserve extra memory for code caching.

<img width="1205" height="758" alt="The Modrinth app Instance Settings menu, open to the Java and memory tab" src="https://github.com/user-attachments/assets/ed3d5078-971c-449c-92a7-c29444d2f00f" />

#### Prism Launcher
1. Edit the instance, go to Settings -> Java
2. Check the box marked Memory and type 11444 into each of the memory usage boxes. This represents ~12GB of RAM allocation.
3. Check the box marked Java Arguments and paste the above arguments in. These tell Java to use advanced garbage collection and reserve extra memory for code caching.

<img width="1340" height="644" alt="The Prism Launcher Instance Settings menu, open to the Java tab" src="https://github.com/user-attachments/assets/5b2e9e6e-207b-4756-8455-e7ca9c68b684" />

## Creating your first world
Choose the difficulty setting you'd like; I recommend turning on Commands for most modpacks in case you encounter something buggy you need to deal with.

The game will run a little slow for a minute or so when you first join your new world while it builds distant terrain. Once it evens out, it'll be really pretty and should run smoothly. If not, make sure you followed the Java settings above, and then if it's still an issue you can file an Issue here on Github.

Here's what it should look like when things are working well!

<img width="1724" height="970" alt="The sun rises over a large body of water, with forests and mountains in the distance." src="https://github.com/user-attachments/assets/123dfac1-9336-44f8-a633-0d1cf9ac8f88" />
