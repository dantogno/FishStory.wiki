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

# 1/16/2020
## Vic
* Got cliff art and collision in: 
![](https://files.gitter.im/vchelaru/StoryMonthly/x7oC/image.png)

# 1/19/2020
## Jared
* You can't see it, but I've been working on adding sound effects, choosing appropriate music and balancing volume levels.  I'll be tweaking it some more, but it's nice to have a couple passes in.  

* David described the sound effect he wanted for dialogue appearing as a typewriter, so I used a few different typewriter sound effects from a [free pack](https://forum.unity.com/threads/released-pro-sound-collection-by-gamemaster-audio.370972/) offered by [GameMaster Audio](https://www.gamemasteraudio.com/).  I have it play a random one with every new keystroke, and it sounds good enough for now, but I would like to revise this and have the current sound effect end when the text stops incrementing.

* I also managed to figure out a way to use the coordinates of the idle frame of the NPCs to generate a 16x16 pixel portrait of the NPC currently being spoken to.  It only took about three Gum components, and eight total lines of code over three classes, and works automatically for every NPC so I'm rather happy with it!  I do wonder what will happen when players 'speak' to a sign now, though....
![Portrait of a Nun in Blue](https://imgur.com/RhrCnMp.png)

![Portrait of a Boy in Red](https://imgur.com/oKGLtUl.png)

* I was worried this character would be off-screen off-center due to his cane, but it actually features well
![Portrait of a Man with Cane](https://imgur.com/rF9g16T.png)

* Looks like talking to the sign results in the portrait of the last NPC you spoke with - will have to fix that tomorrow, though

# 1/22/2020
# David
So my thoughts about the typewriter effect in dialog boxes is that it's meant to sort of emulate the pace of spoken dialog.
Do you think text for a sign should just appear instantly?

Victor Chelaru @vchelaru 23:32
Hm.

David Antognoli @dantogno 23:33
I'm having a hard time thinking of how other games do it

Victor Chelaru @vchelaru 23:33
That's a question I haven't thought about before.

David Antognoli @dantogno 23:37
In earthbound it looks like the typewriter happens for signs
that's good enough for me to not bother changing it in our game lol

# 1/25/2020
## David
* Day 1: establish setting and characters
* Day 2: characters ask you not to catch specific fish
* Day 3: Conservationist gone missing and more insidious

* Working with Kat to figure out an outline of the ending.
* We're gonna use this grim reaper art for "cultist" townsfolk. Everyone is in this garb except the priestess, and the person sacrificed. This can help sell the cult premise.
* Procession from church down to sacrifice cliff. Can use fades to black to sell time passing and movement rather than showing the full walk if we don't have animation or it takes too long to watch the full walk.
* Fade to black, splash, gurgle, or male / female scream?
* Ending only needs priestess and whoever is sacrificed dialog
   * If priestess is selected, nun takes over as new priestess (in this case she will not have the grim reaper garb)
   * Conservationist can never be selected because she dies in the story line

* There's a tension between nuance and making sure people "get it"

* We need to come up with threshold for number of specific fish caught that cause specific NPCs to have alternative dialog
* Choose one character to represent each category of fish (e.g. bald, blonde, male, beard, etc).

* In hindsight, I think we should have made a CSV for NPCs with name, associated fish, isClassRepresentative, etc. At a minimum it would help mitigate typos.

# 1/26/2020
## David
* I'm working on loot tables. It occurs to me that the relative rarity of fish, combined with the economics of the bait and fish prices will determine the outcome of the games ending on any average playthrough. 
* I could mitigate this by making everything equally rare with equal sale prices, which would make the outcome essentially random. That doesn't seem great either.
* I think the best solution is to make it very likely to catch certain fish in certain areas so that the player can pick up on this and have more agency about the type of fish they want to catch. I'll also try to have NPCs indicate where to catch what.
* That said, I do think players like the loop of earning more money to get better bait to get bigger fish to earn more money, so I do want to somewhat accommodate that with the prices, etc.
* I'm going to link opposite traits (mother/father, etc.) to opposite loot zones (north/south, etc.).

# 1/29/2020
## David
* I'm concerned about the usability of our fishing process. Especially because you can lose bait if you cancel early or do it wrong, and if you run out of bait / money the game will be less fun.
* I think a clear animation for fishing will help players understand that they are fishing and not to spam buttons to figure out why they can't move (and then lose bait). This is tough because we did not have art for that.

# 2/3/2020
## David


David Antognoli @dantogno 12:01
@Cabrill do you think it would be feasible to add the fishing line animation to all four fishing animation directions? dantogno/FishStory#145

Jared Bagley @Cabrill 12:34
Yeah, I don't know how good it will look, but the attempt itself is easy enough. I'll give it a try and let you be the judge.

Jared Bagley @Cabrill 12:55
Alright, let me know 👍

David Antognoli @dantogno 13:55
@Cabrill wow that was fast! I think the up one works, the down one needs maybe 3x as long of a line due to the southern cliff shoreline we're using:
 ![](https://files.gitter.im/vchelaru/StoryMonthly/tHDB/image.png)
I'm not sure how it works but I hope that doesn't cause problems due to the tight packing of the sprites on the sprite sheet?

Jared Bagley @Cabrill 14:07
I'm going to have to think on that. I think my attempt at animation will look really weird at that length, doubly so if fishing from the docks.

David Antognoli @dantogno 14:37
I know in some games they don't draw the line and just draw a bobber that animates like it's on the water. That could solve some issues.
But our side view fishing line does look good most of the time IMO.

Jared Bagley @Cabrill 14:38
Yeah, the problem is that the height is variable so it's difficult to make it look good regardless of where the player is standing. Even if I put in a dynamic length on the line, I'd still need some way to know what length is required to look good.
Same goes with a bobber. I'd need to know what tile to place it on, and I think right now we've got a hack in place that says that cliff-side IS the water.

Victor Chelaru @vchelaru 14:38
@Cabrill why is it variable height?

Jared Bagley @Cabrill 14:38
Because a cliff looks higher than a dock.

Victor Chelaru @vchelaru 14:38
If facing down, won't the player always be "up one level"?
Oh
So it's only on the dock...
I see.
And if you make it always longer, will it look weird on the dock?

Jared Bagley @Cabrill 14:39
Yeah
Or, at least that's my assumption.

Victor Chelaru @vchelaru 14:40
I see.
But.

Jared Bagley @Cabrill 14:40
I was thinking a hack of if Player.X > Dock.X, then use short animation.
Otherwise, use long fishing-line animation.

Victor Chelaru @vchelaru 14:40
WeirdnessOfLongLengthOnDock < WeirdnessOfFishingIntoCliff ?

Jared Bagley @Cabrill 14:40
Guess I can implement it and try it out.

Victor Chelaru @vchelaru 14:40
Yea, or even put a new tile shape collection the same as we do for water
So you're not hardcoding stuff.
Lots of options.

Jared Bagley @Cabrill 14:41
Right.

David Antognoli @dantogno 15:11
Yeah I think we can live with the long cast on the dock if we need to.

David Antognoli @dantogno 15:20
lol concept art:
 ![](https://files.gitter.im/vchelaru/StoryMonthly/q6ki/image.png)
 ![](https://files.gitter.im/vchelaru/StoryMonthly/ShsP/image.png)
It's kind of weird but I think I'm OK with it. If you wanted to go hardcore with the dock Y hack I won't stop you :) Or if you want to do the bobber.

* There's a little bit of an annoying corner I've designed myself into where the black market vendor doesn't buy on the first day in order to force the player to use the identifier and not mess up the ability to ID 3 fish and complete the trailer key quest. However, now that the townsfolk can go to bed for the night, once the identifier goes to bed, the player is stuck with fish that can't be sold and will go bad the next day.
* Maybe the black market vendor should not appear until night. On the first day, I can have him appear as soon as the player has the festival key and it is past a certain hour.

* Well, the townsfolk wake up and go to bed at various times now while not onscreen. Hopefully this doesn't make them too hard to find! The extra immersion is nice though.

# 2/9/2020
## David
New TMX...I mean, maybe but there may be all kinds of consequences.
What are you trying to do?

David Antognoli @dantogno 17:26
We need to script the ending
of the game

Kat @katkeller 17:26
And yeah I was thinking about the ending. I was thinking in terms of dialogue, I can write three versions (one for if the priestess is chosen, one for the player, and one for everyone else) and then we can swap out important info like the person's name in code?

David Antognoli @dantogno 17:26
And it might be easier to be able to place all the NPCs in tiled rather than right a bunch of code moving them

Victor Chelaru @vchelaru 17:26
I can almost guarantee if you do that, stuff will act weird.

David Antognoli @dantogno 17:26
haha ok

Victor Chelaru @vchelaru 17:26
is it a new area?

David Antognoli @dantogno 17:26
no

Kat @katkeller 17:26
which thing? the dialogue switching?

David Antognoli @dantogno 17:27
no loading a new level

Victor Chelaru @vchelaru 17:27
Yea new TMX would probably cause issues.

Kat @katkeller 17:27
ahhh okay cool

David Antognoli @dantogno 17:28
@katkeller yeah I think we can do something like that, let's try and get it looking decent with just one version first, and then expand from there
@katkeller what time should the player be woke up for the ceremony on day 4?
If we want it dark out, it needs to be early

Kat @katkeller 17:29
cool that works for me. I'll write dialogue for the ending along the lines of what I was thinking and then we can change it if need be
hmmm
maybe like 3 AM? Witching hour?

David Antognoli @dantogno 17:30
is that the witching hour?

Kat @katkeller 17:30
i think
maybe not

David Antognoli @dantogno 17:30
I'm not an expert haha
oh yeah look at that: https://en.wikipedia.org/wiki/Witching_hour

Kat @katkeller 17:31
yeah it seems like it is in some cultures

# 02/16/2020
## David
* It occurs to me that the characters with the most traits are most likely to be chosen for sacrifice. We should try to make it relatively even.
* It occurs to me that if two characters share the same traits, but one has more traits than the other, the character with fewer traits might be impossible to be chosen. That seems like we might need to fix it.
* Could add a bit more randomness to the final choice? Probably better to try and balance.
* We didn't set up items very well so we can't have items that have the same name with different descriptions. So we need to come up with various names for the messages in bottles
    * "message in blue bottle," etc.

# 02/23/2020
## David
* I've been working on the ending. One realization: each line needs data about the speaker. I'm having to manually set the portrait for the dialog in our cut scenes, and it's a pain. I think we should have set up a CSV for each character with info about the display name, portrait, traits, etc.
* Found a [drowning](https://freesound.org/people/sarson/sounds/144201/) sound on FreeSound.org. It's kind of feminine, which is problematic since it will be used for any character. I could edit it. I think I'm just going to throw it in there for the sake of speed and getting this thing out the door. If it comes up in playtesting, I can revisit it.
* Right now, if you catch one of every fish, the game chooses the identifier because of the traits of facial hair and youth. He's old! Could be a bug. But also I might need to look at the traits and come up with some special cases or just totally rethink the logic...
* The ending waits for a sound effect to finish before loading the title screen
if the volume was not on
it would probably appear like the game is frozen for several seconds
(it's just a black screen with the sound effect playing, by design)
I guess ideally if the player hit the interact button a few times it would just load the title screen immediately
but I'm not sure it's worth it
I should probably just use a shorter sound effect, lol
* We ended up addressing this by playing an animated watery glow effect in the corner once the sound effect starts to indicate visually that something is still happening.
* My new question is, should we show credits during this sequence? It's somewhat morbid, but could work and be "heavy" lol

# 4/8/2020
It's been a while since I've written an update, just because paid work has picked up and left me little time to work on this project. **All of the dialog is in!** I conducted a [playtest](https://github.com/dantogno/FishStory/wiki/Playtest-observation-on-4-4) that went pretty well.

The big takeaway I had was that we need a way to motivate players to speak with each character each day. The meat of the game is talking to NPCs, and if players don't do that, they miss a lot. We've discussed implementing something similar to Fire Emblem Three Houses where we will put notifications above the heads of NPCs that have new dialog. 