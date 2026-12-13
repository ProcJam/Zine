---
title: Tables for your Table
description: Tabular techniques for play-speed procedures.
authors: [moss-system]
date: 2026-12-13
tags: [analog, ttrpg, tables, dice, pencil-and-paper, OSR]
zine: 2026
---

## TTRPGs? Tables?

<abbr>TTRG</abbr>s (TableTop Roleplaying Games) are fundamentally procedural.
Player(s) follow rules to create a shared narrative, usually relying on dice or other
sources of randomness to keep things from being predictable, and often using
a mix personal of 'house rules' and published rulesets to determine the bounds of play.

TTRPGs are not however, innately generators of anything other than narratives.
Some modules (pre-authored scenarios for play) are intended to follow rigid, scripted storylines.
Others are more or less assemblages of tools and lore, intended for <abbr>GM</abbr>s (Game Master, a player granted authority to play the part of the world.)
to assemble thematic, coherent settings for <abbr>PC</abbr>s (Player Character, the in-game person whom a player interacts with the world through) to explore.

Most modules are somewhere in the middle, where the narrative is still the principal thing that could be said to be generated,
but the handmade scenario is augmented with varying amounts of dynamic variation, driven by the rules and interpreted by the players and GM.
On a personal note, I love modules that do this well, as it lets the GM regain some aspects of a player,
experiencing the fortunes of the players alongside them.

One of the more common forms of procedural generation in TTRPGs is the roll-on table.
A numbered table of options, with the number generally matching one of the sizes of dice availible,
roll the relevant die and consult which entry matched. Very simple and direct, but
highly effective.

There's a lot more that can be done with roll-on tables than a direct roll, so after an introduction
to the iconic Random Encounter Table, and how a redesign can provide drastically more leverage, we'll
explore in lighter detail a variety of other techiques for enhancing tables.

## Random Encounter Tables

One of the most popular and enduring uses of roll-on tables in TTRPGs would be the Wandering Monster table.
Usually tied to a dungeon or similar locale, this table lists monsters that could be stumbled upon at random.
To make the random options feel deliberate, there usually will be a hierarchy of such tables,
a region or biome table providing defaults, overridden by one for the dungeon, and possibly even one for the specific
floor of the dungeon.

### Using Random Encounters

When sufficient time passes, PCs  enter a new room or attract attention, the GM may roll for wandering monsters,
and if there does turn out to be one, roll on the Wandering Monster Table to determine who or what is now present.

This procedure lets the dungeon environment feel more alive, not a collection of static scenes waiting for the
arrival of the PCs to spring to life. Waiting and staying still regains some measure of risk,
and the GM has something to consult for 'who shows up' when the PCs do something noisy.

The difference in difficulty between the different monsters in the table can radically alter the players experience.
A wandering monster table full of high-level threats makes exploration tense and dangerous.
One dominated by easy goblins, but featuring a single giant goblin-eating spider tells a story all itself.

If the unpredictable spike of danger having a lone elite monster in the table is desired,
must we include a lot of weak monsters that end up wasting time?

Some encounter tables will instead include non-monster events. A haunted manor might have
creaks, bumps, and sudden chills, with the ghost at the heart of it the only actual monster in the table.


### Unifying Events into the Hazard Die

Let's take a moment and consider the implications of including events on our wandering monster table.

In a system where we check separately for Wandering Monsters, then which monster is encountered, we could roll an event
and have demanded two dice rolls and the GMs attention for advice on ambiance.
Players only have so much patience and attention for rules, a much smaller budget than when programming.
Having multiple 'check if X occurs' type rolls for the passage of time eats into the mental budget quickly.

We can combine all our duration tracking into one stochastic procedure, using Necropraxis Production's Hazard Die system.

<figure>
<figcaption id="hazard-die"><cite>Hazard Die</cite>, by <a href="https://necropraxis.com/hazard-system/">Necropraxis Productions, 2017</a></figcaption>

| Turn type | 1. Setback | 2. Fatigue | 3. Expiration | 4. Locality | 5. Percept | 6. Advantage |
| --- | ---| --- | --- | --- | --- | --- |
| Combat | Opponents act first or additional encounter (use zone table) | Suffer minor harm (1 HP) if engaged in melee | Expire transient combat conditions (light, burning, etc) | Shift battlefield (or other local change) | Spoor or clue regarding next encounter | Free combat turn |
| Dungeon | Encounter (use zone table) | Rest and consume rations (1/party) or suffer minor harm (1 HP) | Expire transient dungeon conditions | Shift dungeon state (or other local change) | Spoor or clue regarding next encounter | Free dungeon turn |
| Wilderness | Encounter (use regional table) or road/bridge out | Rest and consume rations (1/PC) or suffer minor harm (1 HP) | Expire transient weather conditions | Shift weather or other local change | Spoor or clue regarding next encounter | Free wilderness turn |
| Haven | Encounter (use regional table) | Shortage (1, medicine, 2-3 drought, 3-4 famine, 6 trust) | Clear one or more haven conditions | Advance season or other local change | Foreshadow looming disaters | Full recovery |

</figure>

We can see that each event type is present at every turn type, the table bringing structure to what would otherwise be disparate checks and rolls for what occurs as time passes.
Intuition based on the repeated structure let's the table accelerate play. Players come to know what each roll means quite quickly, especially if they are empowered to roll the
Hazard Die themselves. Shared knowledge leads to PCs being able to anticipates the GMs ruling and act more independently, also speeding up play.

All of these options could be expressed by independent means, and that would yield different results.
The Hazard Die won't drop multiple events on you at once in a desperate multicrisis, but it also
lets you cover a lot of narrative ground with it's lightweight nature.

<aside>
That free dungeon turn is a great moment for those ambient events, though
I know several GMs who use it as prompt for an <abbr>NPC</abbr> (Non-Player Character) to make a remark or
two.
</aside>

There's an advantage over code, in that a GM is fully within her rights to dismiss torches expiring on the first turn in the dungeon.
We interpret the results of rolls back into the narrative. Seeming contradictions can give rise to interesting implications ("Last time I buy a torch off Martyn!")
or dismissed at a higher level without damaging the narrative. Computer glitches are much more arbitrary.

## A Toolbox for Tables

With a worked example of how a table can be leveraged to great effect, now comes a survey of techniques to overcome specific shortcomings of a generic roll-on table.

### Rolling without rolling.

On the blog <cite><a href="https://murkdice.substack.com/p/wounds-without-crunch">Murkdice</a></cite>, a neat little system was proposed, wherein a players damage roll is reused.
A player can add effects to their attacks, with their damage roll determining which subset of effects are availible.
(Roll a 4 for damage, and you can choose the options for 1, 2, 3, or 4)

[Mothership 1E](https://www.tuesdayknightgames.com/pages/mothership-rpg) has a wounds table on page 29 of the <cite>Player's Survival Guide</cite>, breaking down wounds by the damage type and severity.
However, it instructs players to roll on it when the take a Wound. (How much damage you can sustain before taking a Wound is based on your hitpoints.)

Contrasting these systems, we see that Murkdice uses another roll we were already making to power itself; We don't need to roll on the table separately from normal play.
Murkdice's system also places worse wounds on higher numbers. The strike that delivers maximum damage has the ability to choose truly grievous options to inflict.

<aside>
There's advantages to both ways, of course. Mothership forcing players to consult the table and see how lucky they were or weren't can definitely suit it's gritty horror tone.
Murkdice's solution is provided outside of a specific context, but it certainly makes combat punishingly brutal.
</aside>

> If you are going to consistently consult a table at a certain stage of play, see if you can tie the roll on that table to something already present in the moment.


### Nested Dice and Pull-Apart Tables

When we do roll on a table, a straight die roll is (ideally) uniformly random. You can force a certain element to more prominent by assigning it a range, but that can be rather blunt a tool.
If we roll two or more dice and sum them, we gradually approach a normal distribution, with a core of fairly common elements and an increasingly unlikely "long tail" of other results.

Now we aren't limited to strict sums. If our tables are sorted by a relevant metric, we can add modifiers based on the PC's situation. If the table of Bystander Reactions have friendlier
results on higher numbers, the PCs being well-known and liked might make adding a bonus to the role relevant.

Beyond addition, we can also use dice for indexing or nesting. A common structure is the d66 table, which consists of rolling two six sided die.
One of which is read as a category, 1-6, and the other an option within that category, 1-6 as well.

Two advantages fall out of this, the first, and not to be under-estimated, that having a prompt can inspire the author of the table.
The second though, is that it turns each subsection into a table in it's own right.
They can be pulled apart and rolled on separately, mixed together or otherwise manipulated.

This does assume that the two dice are distinct from each other, being different styles or types, or with the decision that the left-most die when they
come to rest is the category. In tossing two dice though, we have made two independent rolls with interdependent readings.

Let's look at a particularly nice example of using this interdepence, Map Crow's Overland Encounter Table.

This table uses a roll of 2 distinct six sided dice and their sum to generate an encounter type, distance from the players, and rough activity.
It leverages both the normal distribution of the sum, heavily weighting encounters to those local to the given area, but still allowing
neighboring regions representation. Small details, like a local faction leader only showing up in ambush, at close range. (only one way to roll 2),
or it's opposite, outside beasts being very likely to already be injured and in retreat. (Or returning from task, after all they are far from home.)

<figure>
  <figcaption id="map-crow-overland-encounter-table">
    <cite>Overland Encounter Table</cite> by <a href="https://www.youtube.com/watch?v=81aC5l6chGM&t=618">Map Crow, 2024</a>
  </figcaption>
  <table>
    <thead>
      <tr>
        <th>Roll</th>
        <th>Type (Sum)</th>
        <th>Alertness (1st)</th>
        <th>Distance (2nd)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1</td>
        <td></td>
        <td>Searching for PCs/High Alert</td>
        <td>Surprise/Ambush</td>
      </tr>
      <tr>
        <td>2</td>
        <td>Local Faction Leader</td>
        <td>Fighting something else/High Alert</td>
        <td>Nearby/Charging Distance</td>
      </tr>
      <tr>
        <td>3</td>
        <td>Travelling NPC</td>
        <td>Searching for something else/High Alert</td>
        <td>Not Far/Bow Range</td>
      </tr>
      <tr>
        <td>4</td>
        <td rowspan="2" colspan="1">Outside Faction</td>
        <td>Undertaking task/Med Alert</td>
        <td>Far off/Outside bow range</td>
      </tr>
      <tr>
        <td>5</td>
        <td>Returning from task/Low alert</td>
        <td>Signs and traces</td>
      </tr>
      <tr>
        <td>6</td>
        <td rowspan="2" colspan="1">Local Faction</td>
        <td>Resting/Low alert</td>
        <td>Retreating/Injure/Slain</td>
      </tr>
      <tr>
        <td>7</td>
        <td rowspan="6" colspan="2"></td>
      </tr>
      <tr>
        <td>8</td>
        <td rowspan="2" colspan="1">Local beasts</td>
      </tr>
      <tr>
        <td>9</td>
      </tr>
      <tr>
        <td>10</td>
        <td rowspan="3" colspan="1">Outside beasts</td>
      </tr>
      <tr>
        <td>11</td>
      </tr>
      <tr>
        <td>12</td>
      </tr>
    </tbody>
  </table>
</figure>

It's a very neat bit of designwork; The distance or alertness tables could easily be grabbed for an improvised roll during play, they have a logical
order to them, which underpins how the summed table works.
(Distance perhaps could be considered ordered by decreasing threat, as opposed to physical distance, but I digress.)

Two takeaways from this.

> When possible, order table entries by a relevant metric, and consider if you can group entries to create subsections with different foci.

> Sum + (optional) modifier is far from the only way to interpret dice. Consider how you can work with probabilities and expectations.


### Stateful Tables

Everytime you throw the dice, you get a fresh, random result, independent of what came before or will come afterwards. However,
that's not always desirable. Having a degree of memory, of a relationship between the last time this procedure was invoked and this
time is preferred, ideally with a minimum of bookkeeping.

Our example technique for this is <cite>Ladder Tables</cite>, courtesy of <a href="https://www.mindstormpress.com/ladder-tables">mindstorm</a>.

In a ladder table, you arrange your entries in increasing order of rarity, the common, day-to-day variation towards the lower nubmers,
and more extreme options towards the higher. You don't need to match a certain number of entries, the ladder table doesn't directly map to the sides of a die.
Two values, one near the top and the other near the bottom, are chosen as the reset points.

To roll on a ladder table, roll two distinct dice of an author chosen size. One is the 'down' die, and the other is the 'up' die.
Whichever rolls the lower value is the direction and number of entries you move, relative to the last entry rolled. (if this is the first time, it's the
lower reset) Matching rolls means no travel, either no new result or a repeated result depending on the author's suggestion.

<aside>Note that ladder tables are one-dimensional. For example, if you have both weather and morale as independently varying values, you can't use the
same ladder table for both. (If you do, it becomes a generalized 'it gets worse' table of weather-and-morale.)
If this isn't what you want, the related technique <cite>Hex Flowers</cite>,
by <a href="https://goblinshenchman.wordpress.com/hex-power-flower/">Goblin's Henchman</a> allows up to three independent axes.
</aside>

You can induce trends with modifiers to the result of the roll, or by changing the size of the two dice relative to each other. Where the reset points
are also influences how much variation there is around in the low or high end, all of which can be utilized with care for an expressive technique.

#### Examples suited for a ladder table

* Stockprices, boom and bust
* Weather (mindstorm suggests using a 100 option table, 25 entries in a season, with a trend to simulate weather for a year.)
* Political sentiment, fickle fame
* Alert level within a disorganized rabble
* Pestilence or some other problem that lies dormant for a while before spiking and subsiding
* Two opposed forces struggling over something, with the ends of the table being results favorable to that side

> If fully independent results feel incoherent, Ladder Tables can provide a sense continuity across time.

### Conditional or Sequential Tables

When I say a conditional table, I mean one that is either invoked conditionally or varies based on the condition of it's invocation.
It's a pretty direct idea, and we have been already using them throughout the examples so far. The [Local Faction](#map-crow-overland-encounter-table)
is a reference to another table, but which one is conditional on what region the PCs are in.

Some other options might be having a table or entries in a table be conditional on time of day,
(Merfolk only patrol the shores while the tide is high) PC actions (opening the portal adds extraplanar loot to the bodies of dead explorers) or
the progress of large scale events. (What would be an argument becomes a fist fight, then a riot as tensions rise.)

A further variant on this is sequential entries. Each time that entry comes up, the next sub-entry is used, conditional on the PCs not finding a way
to resolve the situation. Consider a random NPC table in a gothic horror setting, with decreasingly subtle signs that something is Very Wrong with them,
until the final, shocking transformation.

Two examples of these techniques include <cite>The Waking Of Willowby Hall</cite>, pg. 11 by <a href="https://questingblog.com/">Ben Milton</a>, which has a separate encounter table for how far the epononymous hall has been roused from it's dormancy.

In the Mothership module <cite><a href="https://questingblog.com/">A Pound of Flesh</a></cite>, three separate crisis for the space stion Prospero's Dream have rough timelines established in the opening pages. Throughout the rest of the text and tables, little annotations and sidebars note how things vary as each crisis progresses.

### Dynamic Tables

In the cases we have looked at so far, the entries on the tables, dynamic as they are, have been penned by the author, not the GM. This doesn't have to be
the case. Events during play can certainly prompt changes to tables, most of which are simple matters of GM adjudication.
The PCs have stopped the ACMD outbreak on Prospero's Dream, there's no need to consult the contingencies for it anymore.

However, what if the table is meant to be filled by the GM or players.
A common example is rumor tables for modules, which generally come pre-filled, but the PCs will generally themselves either resolve the mystery
that has everyone discussing something or prompt events which spark further gossip. Eventually the table will be outright outdated.

For our example here, I'm going to write out a procedure for a dynamic rumor table, based on personal experience. If I could point
at any specific inspiration, it would be <cite>The Alexandrian</cite>'s <a href="https://thealexandrian.net/wordpress/48552/roleplaying-games/hexcrawl-tool-rumor-tables-part-3-restocking-your-rumor-table">article on restocking rumor tables</a>.

<figure>
<figcaption>
Dynamic Rumor Table Procedure.
</figcaption>

Stock the rumor table, sorted with the more common or staler rumors towards the lower numbers on the table. Mark all as Session 0, and decide the die to be used for the rumor table.

If you are a module author, you would provide the initial stock, if you are a GM you might write your own rumors or merge together the most compelling rumors from relevant modules.

When something rumor worthy occurs, add it to the 'top' of the table. It's okay if this pushes the table past a certain number of entries.

When a rumor is required, roll on the table and find which rumor is selected. Add modifiers if the PCs are performing diligent research or have good contacts.
Write down the session number present session number, and think how the
situation might have evolved in the intervening time. Consider adding 'big fish story' effects of exageration, especially if the players aren't consulting rigorous sources.

If it's no longer noteworthy, cross it out. I'd only remove it fully if I have space issues, seeing what those out-of-the-loop might know is handy.

Every few sessions cull the least interesting rumors in the bottom half of the table if it has grown overlarge.

</figure>

<aside>
Justin Alexander is right, the players love hearing echoes of their actions resounding through the world.
</aside>


### Depth Crawls

If I didn't bring up depthcrawls in a procgen publication about TTRPG tables, I'd be incredibly remiss.

A style of module centered on the generation and exploration of an environment, live, at the table.
The structure was created by <a href="https://cavegirlgames.blogspot.com/">Emmy "Cavegirl" Allen</a>
for <cite>The Gardens Of Ynn</cite> and <cite>The Stygian Library</cite>, and others have followed her example.
(<cite>The Vast In The Dark</cite>, <cite>A Rasp Of Sand</cite> and <cite>Downcrawl</cite> all come to mind.)

In a depth crawl, a large number of points of interest are organized in increasing 'depth', an abstraction of the breadth of exploration.
Players start at depth zero, and can choose to 'go deeper', rolling to see what point of interest they encounter next, adding their depth as modifier after incrementing it.
They can also retreat to prior rooms and their depths, and from there 'go deeper' again. If they get lost or flee blindly, they move to a random, deeper depth, without
establishing a connection to known rooms.
Some points of interest will include various connections to prior rooms, which is the principal way to find their way back to known territory.

Tables of events, modifiers to locations, random monsters and more all can optionally have depth as a modifier to tie them into the progression.
Other things can be tracked, for example, the Stygian Library has progress, which tracks how close the PCs are to finding the book or information that brought
them into the Library in the first place.

This process creates a graph of nodes, a semi-abstract map.
Many depthcrawls have an element of ephemerality in their lore, subsequent journeys don't find the same terrain, which
eases any burden for making an environment that bears up to sustained play.
If the scenario could be expressed well with a depthcrawl, it can add a vast amount of variety and replayability, but it
requires a structural commitment not all can make.

## Outro

The basic idea of a roll-on table is already powerful in it's own right.
Many modules have needed none of these techniques to provide very dynamic experiences.
Making rules for the joy of creating intricate mechanisms that capture precise
details of the scenario can stifle the creativity of the GM when they are
trying to bring your creation to life at the table.

A sparing hand should definitely be employed, but I hope that these examples
show both a measure of the impact a table can have, and how expressive they
can be.

Now go forth and (1. Make something, 2,3. Browse other jam entries, 4,5. take up TTRPGs, 6. have a lovely day) 