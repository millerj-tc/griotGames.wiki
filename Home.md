# Feedback/thoughts:

## STAGE DESIGN

- left pool vs right pool? Submit two rosters for contest?

- More disqualifiers -- break stages into phases (prep, earlygame, teamfight, etc.) where stats/moves consistently matter in the same way. Maybe this is how you create the win con spread. If you get swept in 80-100% of a given phase across all locations then you insta-lose. So you have to be winning somewhere to advance.

- line up N+1 prizes in array in descending order of value (N = characters per team), assign one to each character in order (so theoretically you can get 2 to 1 advantages). Then you don't know $leftsiders/$rightsiders for HighestWin().

- challenges with ranked stats (NPCs) allow you a lot more flexibility for stat checks that don't have to be relative between teams. Bonus for being >1 MEAN+STD or <1 MEAN-STD (move through challenge more quickly.) Bonus for winning Charisma stage could be recruiting NPC (and npc also has certain preferences where they will always side with x.) You don't explicitly need an NPC I guess, you could just know that X stage requires you to at least be above Y character...

## OTHER POWERS

- charisma + stakes win over powerful characters/NPCs

- consumable attacks/moves that have types that interact with other moves/game objects

- character "trumps": Gerard has low power, but wins power contests vs x,y,z with special output text

- power that act more like magic FX? (skip stages/checks?)

## INLINE CHOICES

- first have non-contest puzzles (recruitment) that define pool. Then have different "events"/challenges that you can submit separate rosters for. Only people who put in a lot of time will have access to higher level events and will have to split their time. Maybe even require certain number of simulation runs to access higher level events. Or submit a comp that beats certain semi-optimized comps.

- have the sidequests happen alongside but independent of the "conflict" stages, so that they are never affected by the other team's choices. both players get same symmetrical choice at unlocked stages. Need function for computer to randomly choose choice

- build people's confidence by letting them play the "prequalifiers" (pre-tournament storylines?) -- non competitive puzzles where you get to know the characters with less output text and maybe fewer character choices. this also lets you put more complexity into the "tournament simulation" because people can learn some things in the prequalifiers.

_- i think it would be less overwhelming and more interesting if there was a wider spread of win con increment requirements (output lengths). Then you could tell which matchups were more competitive and which were stomps which would make you feel more accomplished for finding the more exciting matchups. It could also be a clue if there were "key characters"(/items/whatever) that you needed to access the more difficult stages so you could tell which roster choices have a higher baseline_

_- stages have "side objectives" that other stats can get, increasing hope?_

_- drop downs that only become available after passing certain checkpoints? Combine roster and "inline" (output) choices. _

## OUTPUT CHANGES

- turn stats into moves with a ranked value that outputs when they use it and sometimes gets special text. 

- location/stage specific clue dialog

## CHANGE OVER TIME MECHANICS

- people like figuring out relationships. Make relationships change over time.

- characters with energy that depletes over time, power that builds over time.

- early game/late game characters/stats and experience/scaling?

## SUBMISSION/INFO/AWARDS/ETC.

- Change it so that there are are progressively released "levels" that you can solve. Each one feeds into the large puzzle at the end. Each one end on a cliffhanger -- acquire an item and you're like "oh what can I do with this?"

- You could have the submission process be a string that is output and copied to clipboard automatically and the pasted into submission form.

- submission button let's you choose bug or submission

- let people "unlock" character bios like Kingdom Hearts etc. (start short)

- put out stats about who gets to which check points/uncovers which stats/fills in journals, etc

- some other side quests like completion %, speed running, maybe even circlestory voting on characters motivations or unknown mysteries.

- allow some elements to be known completionist quests, but some things unknown so it's a surprise for the most dedicated grinders.
- you could have the evaluation mechanism treat the characters more like AI with deterministic behaviors ("moves") that they use in certain situations?

# LINKS
https://belief-driven-design.com/decouple-your-code-with-dependency-injection-77b8d39cc93/

https://www.yegor256.com/2018/09/18/fear-of-coupling.html