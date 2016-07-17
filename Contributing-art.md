# Mods / skins

Javelin's look is super easy to change! After you download and unzip the game you will find a folder called `avatars` in your Javelin directory. All of the game art assets are here and each of them is a PNG image (32 pixels wide by 32 pixels tall). If you modify any of these images simply starting the game again will already take the changes into account.

## File organization

The vast majority of the files inside the `avatar` folder are monster images. These files usually are the name of the monster in question in all lowercase and without spaces. For example: `purpleworm.png`. When there are many images for the same group of monsters the following helps keep the files together when browsing the folder: `spider.png` `spidersmall.png` `spiderbig.png`.

Besides the monster images there are also other types of images in this folder:

* **[[Locations]]** are places the player can visit on the world map. For example: `locationtown.png`.

* **Overlay** are images that are drawn on top of other images to represent temporary circumstances. For example: `overlayupgrading.png`.

* **Terrain** are images that are used as the game background and for the environment during battles. For example: `terrainforestfloor.png`.

* **Dungeon** images are used when drawing the inside of a dungeon - for example: `dungeonfloor.png` and `dungeonwall.png`. Images show during battles inside dungeons are considered *terrain* images instead. Images related to the dungeons in the seven Temples are also organized here.

# Art direction

Javelin right now is a bit of a mess in the visual aspect due to using several sources for art, many with differing styles. It would be great to create an entire new set of images with a single style but that would be a pretty big task. Instead just picking individual files that can be improved or created from scratch is a much simpler task and is enough to bring the game forward step-by-step.

In a broader sense I see two art styles Javelin can aspire to: one is fantastic and colorful like [circa-1990 Dungeons and Dragons](http://www.thievesguild.cc/images/art/0001.jpg) (more examples [here](http://triplecrit.com/wp-content/uploads/2012/03/Old-School-Adventurers.jpg) and [here](http://www.stannexmart.com/wp-content/uploads/2012/10/ADnD-DungeoneersSurvivalGuide01.jpg)). The other is a grittier, more realistic and serious tone most games seem to be going for nowadays (such as triple-A games like [The Witcher](https://i.kinja-img.com/gawker-media/image/upload/s--HQZCPSev--/c_scale,fl_progressive,q_80,w_800/18g58580918btjpg.jpg) and [Skyrim](http://www.geforce.com/sites/default/files-world/screenshots/elder-scrolls-v-skyrim/screenshot-2.jpg)). Of course Javelin is not a 3D game but hopefully this comparison makes some sense.

My personal preference is the more colorful and fantastic style because: 1. it is different from most games nowadays and variety is good, 2. it was a cool art style that was pretty much forgotten and deserves to be resurrected and 3. it's more similar to older video-games from which Javelin draws a lot of inspiration from, like Final Fantasy and Phantasy Star.

Having said this much: I'm not an artist and I'm not the one to decide what style is best for the game. Since Javelin is still beginning we don't have to make this decision yet but it is an important thing to keep in mind while producing art since the ultimate goal is to have an unique, unified look-and-feel for the entire game.

As more opinions about long-term artistic goals for the project come up this page should be kept updated.

# Priorities

Artists can and should work on whatever they feel like doing. Here are a few suggestions in no particular order:

1. The **monster** images we have are pretty OK for now. We already have a ton of monsters to work on and supporting new monsters is not always easy. A few of the images can certainly be improved - for example: current Medusa and Ghaele avatars are quite different from what they should look like on D&D. Googling for "d&d monster-name" will usually show you a ton of images as inspiration and you can [read more about each type of monster here](http://www.d20srd.org/indexes/monsters.htm). There are also some images that are shared by more than one type of monster, is this case new tiles would be welcome: [[Shared monster images]]. The next batch of monsters to be implemented is probably going to be this one and all of them require images before they can be featured in-game: [[Monsters with reach]].

2. It would also be cool to have summer/winter/autumn/spring variations for all the world **terrain** images.
	
3. World **[[locations]]** could be largely improved (you can find more information about each type of location in this link).

4. The current **maps** are pretty simple which on one hand is good because they are easier to create and change when necessary but on the other hand makes the game visually boring. One simple idea to improve maps is to make each of them more visually unique - most maps use the same tree for example (`terraintree.png`) but if each map features it's own type of tree, ground and obstacle tiles it would make each of them feel more unique.

5. There is currently only one image that represents a **town**, regardless of its size. It would be nice though to have images for towns of different sizes (from smaller to bigger): hamlet, village, town, city... The exact number of images would be up for the artist that takes this task to decide because it's dependent on what can be done with the current 32x32 tile size (and available time to spend on this task). One detail here is that even now towns have two states (images): one when holding a tournament and other used normally (when no tournament is happening). The artist will either have to create additional tournament images for each size of town or a `locationtournament.png` that will work regardless of town size.

6. There is a subsystem for **resources** planned, loosely similar to ones found in the Heroes of Might and Magic games, which the player can just walk by and collect to enhance their economy (like [the gold, wood, ore and sulfur cauldron you can see on this image](http://cs408616.vk.me/v408616864/7946/_AWmyEHsosQ.jpg)). It's also a throw-back to the Civilzation series and Master of Magic where nearby resources will enhance your town's productivity. In Javelin certain types of terrain would generate resources at regular intervals if conditions are right. These would be: wood (forest), ore (mountains), fish (sea), game/herd (plains), crops/farm (hills). The idea is that when a resource is available the entire terrain tile would change - for example, a normal hill tile would become a "farm" hill tile - until the player picks up the resources. Not only this makes for an interesting change from normal points of interest in the map (like towns, dungeons, etc. which are overlays) but it also makes the entire world map look a lot more interesting, rich and varied - hopefully becoming less "static" and "plain" as resources are generated. Programming-wise this should be very easy to create but the alternate terrain tiles are the prerequisite here.

7. _(This is partly done but can be greatly improved)_ Now that **Temples** are a big part of the game it would be nice to make them distinct from each other (and normal dungeons) visually. This should be pretty simple to do: just creating alternate `dungeonfloor.png` and `dungeonwall.png` files should be enough (for example: `dungeonfloorfiretemple.png` and `dungeonwallearthtemple.png`). Some of the existing files can even be leveraged for this purpose (like `terrainforestfloor.png` could be used as `dungeonfloorearthtemple.png`). Of course if an artist wants to go ahead and produce variant Chest, Stairs, Fountain and other images for Temples as well it would be welcome. You can read more about temples in the [[Locations]] page.

# The future

Javelin 2.0 is going to be a total rewrite of the user-interface code, providing players with a much more modern interface ([like this one](https://a.fsdn.com/con/app/proj/megamek/screenshots/screenshot_jungle.jpg)) and support using the mouse as well as gamepads while playing. This is a lot of work but has to be done relatively soon. Since this will require rewriting a lot of screen code many of the more visual changes will be delayed until 2.0 to prevent them from having to be rewritten when making the change from the 1.x series to 2.0. Of course, if these features are high priority or easier to do without needing a later rewrite they won't have to wait until 2.0.

# Useful resources

Free game art collection (big download using the "download zip" button): https://github.com/saniv/free-game-art

TomeTik tiles library http://pousse.rapiere.free.fr/tome/

# Recommended preferences for artists

See [[Development options]] for more information. Below are the suggested settings for artists. The lines can be enabled and disabled by putting and removing a hash character (#) at the start of the line.

The last two can be disabled and altered as needed.

`cheat.combat=false`

`cheat.gold=9000`

`cheat.world=show`

`cheat.garrison=clear`

`cheat.period=noon`

`#cheat.monster=orc`

`#cheat.map=forest.Dense`