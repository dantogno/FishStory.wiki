# 12/16/2019
## David
Project kickoff! At least we wanted it to be, except we had some unexpected issues with the team installing FRBDK. As a result, Vic decided it was time to move to .Net Core to circumvent the need for installing XNA. Once we get this worked out we will re-officially launch the project. In the meantime, we can do a little preproduction. Also, Jared is working on building a story editing tool for FlatRedBall, which will also hopefully be ready by the time we relaunch.
* I've never done a project journal with multiple authors. Maybe subheadings for each author under each day will work to clarify the voices.

# 12/17/2019
## David
We've come up with a first draft of a project [manifesto](https://github.com/dantogno/FishStory/wiki/Manifesto) and an [outline](https://github.com/dantogno/FishStory/wiki/Game-and-Story-Outline) for the game.

# 12/20/2019
## David
* We've been sorting through art from a [Patreon creator](https://www.patreon.com/finalbossblues/overview) to use in the project. One possibility to make creating the game's environment less time consuming is to have the whole world be one scene, a single outdoor environment. I want to try and find art for all of the main NPCs and the player before we officially re-launch the project this Monday.
* I would love to let the player choose (or be randomly assigned) a character of varying age / gender, which could play into the sacrifice variables. But it's probably best to just pick one set player character art for now.

# 12/23/2019
## David
* What time period should the game be set in? In part, it makes sense to let the art we have available inform this. I think the setting should be somewhat rural, as it's meant to be a fishing town. Kat had an idea where the town could be inaccessible for part of the year, for weather reasons. Or alternatively, the player just can't afford to leave initially.
* David: I don't think it's important to be super low-tech, but I also don't think it should be futuristic. It seems like the stereotypical cult town is rural / low-tech, presumably because cults can't have people knowing too much about science, the news, etc. 
* David: Another question is the player character's backstory. Why are they newly in town? What is their goal? Maybe we can let the player decide for themselves from a few choices based on how they respond to questions from NPCs. Retired, stranded, vacation, etc.
* We decided to use the ["Future Fantasy"](https://finalbossblues.itch.io/future-fantasy) set because it seemed to be the only one that had any diversity in its character sprites and also included plenty of "modern" tiles and characters, that seem like they would work in a 20th century environment, not just scifi. Also, this is among the largest, well organized sets in the annual Patreon dumps from what I could perceive. 
* We decided on player character art: ![](https://i.imgur.com/W3lyLws.png)
  * This was generic enough to allow the player to impress a wide variety of qualities onto the player character.
  * We are still interested in allowing the player to be assigned or choose from a variety of character demographics, which factors into the sacrifice in the game's story.

## Kat
* I think having more characters would be more interesting than having only a few with deep backstories/interactions, but my mind can be changed. I think having a few more side characters at the expense of uber-long branching dialogue in other places will help it feel more like a town, and would give us more opportunities to explore the idea of different groups of people being affected by the "curse" thing.
* I think time period can be pretty vague given the art style, so long as we avoid any of the assets that are high-fantasy or similar. Also, lots of cult-type stories take place during 60s/70s, and I'm not against that.

# 12/26/19
## David
* I'm trying to figure out how the tileset works and practice putting together various building and environment art configurations with the tiles. I found this [link to the asset pack promotional store page](https://finalbossblues.itch.io/future-fantasy) which has some screenshots that might help (we got the files from Patreon and to my knowledge they did not include any such previews).
* What color should the church be? We have some color options. What color should the other buildings be? It might make sense for the church to stand out.
* How big should the church be? I think it should feel like a centerpiece of the town, as the religious sacrifice is the focal point of the story. But I don't want it to feel CRAZY big or like a mega church kind of thing. This also relates to how we geographically situate the church.
* What symbol should go on top of the steeple? There are some options. I feel like we should pick one that is not obviously connected with a major religion so that we can freely define the characteristics of our fictional religion without direct association to real religions.
* I was driving in Indiana today and saw a church that seemed to match our tileset art. Could be useful as a reference for layouts.
    [![](https://i.imgur.com/TezUZ8B.png)](https://maps.app.goo.gl/Q8BpCHuNER6BoHTb9)
* Here's a screenshot of the game. I think we should scale everything up to 200%, it's too small. But then again, maybe it's just too small on high pixel density monitors?
    ![](https://i.imgur.com/aJ61TEh.png)

# 12/27/2019
## David
* I got a decent church built with our tiles. It's pretty close to the reference! There's one small visual artifact due to the tileset not supporting this exact configuration. I could manually add the missing tile to fix it down the road if it bugs us.
    ![](https://i.imgur.com/dAgUnF7.png)
* In retrospect, this was a good first task because it helped reacquaint me with Tiled.
* Now I think the next task is to define the town itself more. I think I'll work on a top down map sketch just to help understand what needs to be in the town and come up with some basic layout ideas to workshop. Here are my thoughts on what we need in the town:
    * Market area
    * Housing area(s)
    * Church
    * Harbor
    * Spot to get the fish ID'd (government / administrative building?)
    * Distinct spots to fish (different habitats). We have some different water types (poison water, deep water, etc.) to find spots for. 
        * Harbor
        * Docks
        * Cliffs
        * Sewer / dump
* We also need to figure out a gimmick for keeping the player in the town. This is to explain why the player doesn't just decide to leave if they determine that the town is creepy.
    * Kat had some ideads about this. For one, it will help if it's an island as opposed to a lake town.
    * We could have some reason that the island is only accessible part of the year, either because of limited boat transport out, difficult weather, etc.
* I also want to look into setting up tile rules / terrain generation in Tiled so that it's faster to build roads / paths / shoreline, etc.

# 12/28/2019
## David
* I added a bunch of tiles that had the art necessary but were missing from the tileset. I'll show an example. This may be part of the 8x8 pixel vs 16x16 px question that came up the other day. My screenshots may not be pixel perfect here but don't worry I tried hard on the real tilesheet...
    * ![](https://files.gitter.im/vchelaru/StoryMonthly/6Law/image.png)
      * So you can above there's a 9 tile setup here to get all the proper tiling.
    * ![](https://files.gitter.im/vchelaru/StoryMonthly/U4tf/image.png)
      * But you can see above here, there are only 4 tiles...
      * If this were chopped into 8x8 px tiles, it would have all 9 tiles necessary. But in our 16x16 tileset, we are missing the middle edges. (The center tile is provided elsewhere with a variety of variations, in 16x16 format, which is clear as it is just one tile by itself!)
    * So I've been copying and pasting the center edge section to make that missing piece and add it to our tileset, which seems to tile correctly now:
      * ![](https://files.gitter.im/vchelaru/StoryMonthly/aKnJ/image.png)

## Jared
* I made some fishing animations for our player character, by combining the fishing animations of a different character that had them with the character art desired.  It doesn't look perfect, but it doesn't stick out either.  
    ![](https://i.imgur.com/4XlPMcJ.png)

      +

    ![](https://imgur.com/w1ilhOx.png)

      =

    ![](https://i.imgur.com/H7yVDWo.gif)

* The more difficult task was to create a new animation for fishing up/down in our cardinal directions, but no animation existed to copy and making something from scratch is difficult when you're not an artist.  This is my best attempt, only a single frame each for now with hope they won't stick out much from the existing art.

    ![](https://imgur.com/NarfBkr.png)

# 12/30/19
## David
* I created wireframes for the UI today. We are just going with basic lists to save time on creating icons for each item.
    * [Inventory](https://docs.google.com/drawings/d/1wf8hTtpewOiO-bV0SYsd-a-Wm0y3aWkGEv_cvsHZ6Gc/)
    * [Shop](https://docs.google.com/drawings/d/1dBItD-wWw5TQLxUfaM9bvbVAphQqXD8_FTFiC7--xAs/)
* Also, we decided we won't have time to have gamepad support for the UI on this game, as it requires a change to FRB.Forms that we don't have time for on this game.
* I had a good design discussion with Vic about how fishing loot tables should work.
    * We want distinct geographic areas to have their own loot tables. But I was concerned about how to set it up: since we will likely resuse the same water tiles for areas with different loot tables, we can't just add tile properties in Tiled to our water.
    * Vic mentioned that we can make unique tiles for each loot table that will be placed on a designated layer that will not ultimately draw in the game. This way the visual facade of the water is separate from the data connecting a tile to the loot tables. 
    * We also discussed how bait should work. Should the properties of bait be universal, or specific to each loot table / section of fishable water?
    * There was concern that if the rules were not universal, it could become impossible for players to discern the right combinations of bait and location to find a given fish without UI.
    * But we do want to preserve a sense of exploration and experimentation for players.
    * We will try to use narrative cues, like NPCs suggesting things to try.
    * We will also try to maintain consistent rules, like bass like earthworms and sharks like minnows. But the exact weight of catching a fish with a specific bait could vary based on the specific area the player is fishing.
    * Another concern is visually designating boundaries in an ocean of water tiles. If I tell the player to fish by the big tree in the southwest to find a shark, just how far away from the big tree can you be? Obviously we can make the zone quite large, but at some point it needs to stop and that exact boundary will not be visible.
    * It could be a nice touch to create border zone / transitional loot tables that have lower odds of getting the shark by the big tree, as well as lower odds of whatever rare fish may be connected to other bordering zones. This would be something I'd consider adding later as a polish element if we have time.
    *  Here is an [example of how the loot table data](https://docs.google.com/spreadsheets/d/1t7uZ2iwgW8eP8dDk4oyq543eU8qtKkyGMC1Fgar2iuM/edit?folder=1IwB5TIeR8-CZsrfnppm912LbSxSY8zLR#gid=0) can be organized.
* Spent some time thinking about environment collision today.
    * ![](https://files.gitter.im/vchelaru/StoryMonthly/elIE/image.png) In this situation, I'd like the player to pass through part of the top of the building, as it's more realistic and helps with usability (wider paths).
    * But if we let the player pass through too far, they can become completely obscured by the tiles drawing in front of them. This is problematic and we'd have to come up with a solution for calling out their position while concealed behind things. Since we don't have a ton of time, I'd prefer to avoid that.
    * So we're going to make the hitbox on the buildings allow for the player to go 1 tile deep, keeping their head revealed, like the image below:
    *  ![](https://files.gitter.im/vchelaru/StoryMonthly/lzKs/image.png)
* We might not have time for day / night, but if we do, I'd like to have an homage to
    ![](https://legendsoflocalization.com/wp-content/uploads/2013/10/castlevania-horrible-night-2.png)
    * I know everyone hates that screen but I think it would be amusing plus it would give a clear distinction about when counts as night, etc. It makes more sense in our game than Simon's Quest.

# 12/31/2019
## David
* Someone in FRB chat asked about the title of the game. For some reason I thought of the movie title "Under the Silver Lake." I like that movie but it has little to do with our game for now at least! But the cadence and sound of the title do feel like a good match. Maybe we could name the game "Under the [adjective] [water noun]."
* What is the name of this island / town? I'll probably need to refer to it in dialog...
* How long does the festival last? AKA, how many story days does the game take place over?
* It would be cool if, in addition to choosing your gender / age, you could choose your backstory (wealthy vacationer, fishing enthusiast, vagabond). Then your starting gear would change (more money, good fishing equipment, lucky coin? respectively). I have no idea what a lucky coin does but we can think of something :) If you are wealthy, you can check into a nicer living accommodation, otherwise that could be something you could save up for buying.

# 1/2/2020
## Kat
* Name Ideas
    - Ensomme / Ensomm (Ensom is "lonely" in Norwegian)
    - Havond (hav = sea, ond = evil)
    - Havville / Haville (hav = sea, ville = general town sound)
* I was thinking Norwegian because of Midsommar but we can go in a different direction.

## David
* Happy new year! We named the town Ensomme.
* I started scripting the beginning of the game in a "MainLevel.cs" file. I'm somewhat concerned this will explode and become tough to follow / manage if the whole game is scripted in one function. As it grows and more structure to the game emerges, I will continue to think about how organize the script logic.
* Normally I would crusade against magic strings/numbers and try to use serialized data from our CSVs in script / dialog, but we don't have good systems for that setup and we are trying to get this game done in a month, so progress will be prioritized 🤷‍♂ 

# 1/3/2020
## David
* We had a discussion the other day about the best way to prioritize my work, and we settled on simply building the game in order based on what the player will experience. I think this is smart considering our short timetable. I don't want to spend a bunch of time building stuff that never gets used because we ran out of time. This is also a good way to make sure we don't accumulate too much unfinished "debt" that we won't have time to clear up.
* I'm working on replacing the test npc with real art. 
    * It doesn't seem like we have a lot of material for idle animations. So do we have them walk in place (could look weird), or just stand there motionless (world feels static)?
    * **Vic:** We could do either walk in place or play the frame of animation where neither leg is in front. I like both approaches. Walk in place reminds me of Dragon Warrior :)
    * Yeah, even if it's unrealistic, static characters make the world feel dead and motion helps draw attention to the NPCs. So I say we do something like walk in place unless the "neither leg in front" approach looks good?
* My default, unconscious, "just get stuff done" reaction was to make the Mayor a man and the festival coordinator a woman. But in the spirit of diversity, I'm going to invert those roles today.

# 1/4/2020
## David
* I was trying to decide on what art to use for what NPC, and how to organize the vendor layout in the town for both story and player convenience purposes. I wanted to move the identifier NPC closer to the church (to play up his relationship to the church--and also the funny Diablo allusion), but then he's farther form the dock and the fish monger / bait vendor, which would force a lot of annoying walking around for the player. My solution is to create multiple of the same type of vendors. So I can have fish mongers easily accessible throughout the level, etc.
* This also helps give more NPCs a role in the town (Kat had a point that more NPCs make the town feel more real and lively). 
* I'm also going to move the church down a bit so that you can see it easier from the player start. I want it to feel like a central part of the town, not out in the outskirts. But I also want it to remain at the top of the map for symbolic and layout purposes (it blocks a huge portion behind it and can only face forward, so it makes sense to have the sea behind it).
* I might also experiment with making the "town square" larger. This will allow me to put the festival coordinator booth in on the square (a central location for story and usability) without blocking the player path through town (the booth would block a huge part of the square in it's current, small form).
* I also want to add a clear path from the church down to a cliff area where the people can walk down for the sacrifice ceremony and toss someone off. We can have bones and other stuff here to fish up.
![](https://files.gitter.im/vchelaru/StoryMonthly/7nx3/image.png)

## Jared
* I've spent the last few days doing the boring work of adding our static images to animation sequences and frames for our NPCs so they can walk around as scripted.  
* The content we are working with has a walk up/down/left/right for each character, but it is only the farmer with any action frames, props or diversity in available art.  He'll at least be able to idle by digging/wiping his brow, and can exhibit emotions like looking guilty.

![Farmer digging as idle animation](https://imgur.com/VbkpCmu.gif)

![Farmer looking guilty animation](https://imgur.com/6S6r47R.gif)
* If we had more time I'd love to find a way to animate the static artwork we have for our other characters, non-player characters and player character both; in past projects I've separated all the pieces of static art into layers (face/hair/neck/body/arms/legs/hands/feet), then positioning the individual components via keyframe recording in Spriter, but that process takes considerable time per character and results in large amounts of content to maintain.
* A better approach would be to animate the layer-components procedurally by treating them as sub-objects of the NPC-parent.  This would reduce the necessary assets, but would take the same time in the process of separation and even more time in coding a system for dynamic animation, but we could theoretically apply any procedural animation to any NPC with sub-objects for a body so it may be an ideal to shoot for in the long-run.
* Lastly, if we had unlimited time to work on this project I'd love to find some way to create animations via Machine Learning by using a model trained to apply human-directed cues to static artwork in a method similar to the one described in [this research paper](https://gfx.cs.princeton.edu/pubs/Willett_2018_AMI/willett_2018.pdf).
* For now, we're either going to use walk-in-place for everyone so the're not simply standing still...
![Running in place animation](https://imgur.com/dBAjXCv.gif)

* I also coded a quick, simple breathing-simulation by stretching the height/width of the static frames with per-character breathing-rates to see if the team would prefer this approach instead.
![Simulated breathing animation](https://imgur.com/qjcF0UI.gif)

# 1/5/2020
## Vic
So this is definitely not a "told you so" but for the sake of education...
We have fishing in place with a single loot table.
And so far I'd say I've spent ~3 nights.
If I were to work on the game every single night, that would be 10% of the time spent on fishing which was supposed to be "just push the button and get a fish" but it's prob realistically 15% of my time on the game, and then there's the design time of defining bait, fish, loot tables, etc.
I don't know how much of an impact it will have on the game quality but I'd say there's a good chance that it will have an impact on it, and that we prob could in the end have made a better game if we did just the story (assuming we do cut it off at 1 month)
Anyway, that's my evaluation/prediction, will be interesting to see how it goes.
As of tonight we're 2 weeks done, which means I prob should be wrapping up all core systems in the next half week to week.
* **David**: (I wanted to respond to this)
    * I'm very grateful we have fishing, because I think the project would be very difficult for me to make entertaining without it! I can elaborate.
    * Not just because it puts a lot of pressure on writing to carry, which, for sake of argument we can pretend I could have managed, but because the way the affordances and aesthetic qualities of the top-down RPG aesthetic demand more than that of something like Twine or even Bitsy. For example, in Twine, I can write anything, describe any visual or act, with no expectation of it being visually portrayed. But in the top-down RPG aesthetic, at a certain point audiences expect the visuals to align with the text. I can imagine moments where the visuals downright contrast the text, which is problematic for suspension of disbelief, etc.

# 1/6/2020
## David
* I realize I overlooked some complexity / features required by the identification NPC. The game can work without this element. In fact, I think it's fair to question its value.
    * Pros:
        - A good role for an NPC in the town that connects with the story
        - Also creates a role for the black market vendor
        - Fun Diablo allusion
        - In theory, the game mechanic of revealing a treasure can be fun, though it probably requires presentation or additional complexity elements (fun animations to build suspense and fanfare, etc.) to fully realize.
    * Cons:
        - Development complexity
        - Extra step for player to do

* I started [a doc for planning and tracking the NPCs](https://docs.google.com/document/d/1wANOyatosk-EsJQ8KHqjwqfdSqt0vXALR5QBZEsqJq0/). This will help me collaborate with Kat and keep things straight. It will also help us conceptualize relationships and motivations for NPCs.
* I also started a [story beat document](https://github.com/dantogno/FishStory/wiki/Story-Beats). The main purpose is to outline the simplest / easiest to implement story that conveys the central premise of the game (someone is sacrificed based on the fish tally) in a way that is not immediately clear and instead gradually revealed.

# 1/7/2020
## David
* I'm trying to come up with fish, then I'll think of bait. Then I'll populate the stores.
* The fish are meant to represent who to sacrifice. So I need to come up with some "Guess Who" type categories of people based on the character art we're using, and then try and come up with fish that could represent those categories.
* Category ideas:
    1. Age - young, middle, old
    1. Sex - M,F
    1. Visitor or resident
    1. Facial hair
    1. Hair color (bald, blonde, brown, black)
    1. Job? Work for the church, work for the government, vendor?
    1. Socioeconomic status? Working class, upper class, poor?

* Researching bait and fish. I suppose we have to use saltwater because of the island setting. Which is a bummer because we miss out on cool bait like nightcrawlers and leeches.
* It's really hard to figure out what fish should represent each category! I'm trying to find some on the nose names that are still reasonably plausible to fish with bait. For the harder ones, I'll have to come up with a description with subtle hints. For example, the shark can represent youth; it's description can be something about how sharks never stop moving and resist aging.
* I originally had earthworms, then nightcrawlers (sounded cooler and I believe more accurate for fishing) but then I realized these are freshwater bait and for salt water people use blood worms and sand worms. Right now I have blood worms as the specific bait item the player can buy, but I wonder if just generic "worm" is better... Being specific adds a bit of extra fishing contextual vibe, but generic may raise fewer questions among players and allow us to generalize more about which fish eat the "worm."

# 1/12/2020
## David
* I worked out with Kat which NPC will live where, mainly based on narrative logic and layout convenience. Also considering ease of implementation (what houses we already have) and visual quality / variety.
* The player is in a trailer. I made the player's trailer be the only home with an open door, to try and signify this is the only one you can interact with / enter.
* I wanted a central position for this, since you might need to access it from any spot on the map. I also wanted to make the door feel easy to reach, but I think a way to deal with this is to just make the entire trailer interactive and not require super specific positioning to maintain quick ease of use for the player no matter their route of approach.
* I also made the player trailer have a distinct red roof to stand out and be easy to describe in text.
* The outsiders live in trailers, assigned by the town. This includes the conservationist, the player, and two other visiting fishermen. Also the black market npc is in a trailer. I may move his out away from town a bit more. He can have the black roof to represent "black" market 🙄 

* The black market vendor sells for less (since you can skip IDing, and to motivate player to ID). But I like the idea of the BM vendor being more convenient. I thought about moving him closer to where the player might fish, but that too variable, and it could get confusing if you are trying to find him and he's not where he used to be. Maybe he follows you around as you fish?

* I just want to make sure people have got all the required fishing gear and understand how to fish before they start advancing days. So I could make an NPC give you the keys to the trailer only if you have caught at least one fish?

* What player-facing terminology should we use for "identifying" fish? I think it makes sense as some sort of beuracratic tabulation. Like you have to have it inspected or tagged before you can sell it legally.
We could pour on the churchy cult stuff by saying it has to be "blessed" before it can be sold.
* Vic: If you dont' want to go that extreme, it could be a fishing quota thing.
Like to prevent overfishing.
* David: That's reasonable. I'm still not sure what they would call it in the game. Do we still call it "identify" but say that's why you have to have it identified?
* Vic: Hm, it is tricky because before you identify it you don't know what it is
So maybe like "You have to record your catch with us. As a bonus we'll even tell you what type of fish it is"
* David: Record is a good name.

* Vic: Huh, which makes me wonder if the sign should be a sign or if it should be like a log book.
"Here you can see the fish you've caught."
* David Antognoli @dantogno 16:14
Yeah, but I think a sign is easier to see for the player
We have art that looks kind of like a bulletin board
* Victor Chelaru @vchelaru 16:15
Makes sense.
* David Antognoli @dantogno 16:15
I'm also torn about whether we should fake some stuff to make it look like NPCs are catching fish
* Victor Chelaru @vchelaru 16:15
lol "I'll be sure to carve what you have caught into this sign. Don't worry, I'm good at carving"
* David Antognoli @dantogno 16:15
haha

# 1/13/2020
## Jared
* Didn't quite get it done tonight, but I started adding the night/day cycle.
* Gotta get a better light texture for the streetlights, but the baseline logic is in.
![](https://files.gitter.im/vchelaru/StoryMonthly/5qtE/RNHZ4J4dFO.gif)
* **David:** I like this effect and I see how it adds to the game. But I partly worry about this having a bit of a feature creep ripple effect that I don't know if I have time to react to. I'll explain:
   1. Does this create expectations for distinct loot tables for day vs night?
   1. Does this create expectations of distinct NPC behavior for day vs night?
   1. Do we have to handle what happens if the player does not "go to bed" for the night?
* However, I absolutely want to have a night scene for the game's finale, so at a minimum we can use it there. And we could use it as a purely aesthetic element if we are comfortable with NO answers for the items I listed above.

## David
* I feel like the player needs something to earn / save money to buy other than bait. A perceived goal. Better fishing pole could be an intermediary option. A better house would work too. But I'm not sure we have time for any of that. What could be easy to throw in?
* **Jared:** A ticket off the island?

* If a character "mysteriously disappears", I could have the free bait you get from the festival coordinator have some weird description text like, "Is that a fingernail?"

* How do we teach the player the controls? Maybe some starting screen? We just  need to teach the interact button and the inventory menu button (I think?)

* Well I finally feel like we're firing on all cylinders here!
I guess what I mainly mean is that, at this point, I feel like I know enough about how shit works, plus we have a good enough "plan", plus we have enough of the tools / features built that time I spend on the game really results in playable / finished content. Also it helps my perception of the game being done quite a bit now that the UI looks a million times better, haha

# 1/14/2020
## Jared
* I took some screenshots of the before-after of adding nine-slices, and the finished night-time effect
* This is the dialogue of our game using the default, un-styled Forms that the FRBDK helpfully provides in signature Red

![](https://imgur.com/iazKCf8.gif)

* This is the dialogue after implementing a nineslice of the UI included, and the [Casual Encounters font by Anna Anthropy](https://w.itch.io/world-of-fonts)

![](https://imgur.com/mHD13iQ.gif)

* And this is polished dialogue, with some minor UI changes, and the [the night time effect](https://imgur.com/5fqKWHC.gif)

![](https://imgur.com/5fqKWHC.gif)

* Lastly, Vic also added some helpful on-screen control help

![](https://imgur.com/nAPBYY1.gif)

# 1/15/2020
## David
* We will break up the level script into separate functions organized by day. This should make it easier to debug / test specific days by allowing us to run specific day functions more easily.