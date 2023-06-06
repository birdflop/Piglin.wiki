In order to optimize the server performance, several changes have been made which could alter the way mob farms work. The most notable changes are as follows:
* The hostile mob cap is per-player rather than per-world.
* The entity cramming limit is set to 8.
* The soft despawn range is 28 and the hard despawn range is 96.
* The view distance is 4.
* Villagers will run their acquirepoi behavior 25% as often as vanilla.
* A chunk will only save up to 1 hopper minecart, 1 of any individual projectile, and 16 of any individual passive mob type. Any extras will despawn when the chunk is unloaded.
* Entities that are far from players tick less often. See [DAB](https://www.google.com/url?q=https%3A%2F%2Fdocs.pufferfish.host%2Fsetup%2Fpufferfish-fork-configuration%2F&sa=D&sntz=1&usg=AOvVaw1LkgZfIJb0cGK5sLJH5mPT) for more information.
* We use [alternate current](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2FSpaceWalkerRS%2Falternate-current&sa=D&sntz=1&usg=AOvVaw0TNAmvk_2JBueckrWaC32C) redstone.
* Piglin runs on [Purpur](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2FPurpurMC%2FPurpur&sa=D&sntz=1&usg=AOvVaw1Gp9PLM4cYaVGsLsQc2HS7) which might slightly toy around with technical details but aims to be as close to vanilla as possible.