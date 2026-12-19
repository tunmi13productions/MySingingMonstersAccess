# Statue islands: Wublins, Celestials and Amber Vessels

On the natural islands you breed monsters on the island itself. Three special islands work differently: Wublin Island, Celestial Island and Amber Island. Their monsters start as statues or Vessels, and you bring them to life by Zapping eggs into them, eggs you bred on your other islands. This guide covers how that works, what the mod says along the way, and which parts I haven't been able to test yet.

All the game text quoted here is the game's own. Where I say a part is untested, it really is: if you get there before I do, a UI dump (Control+Shift+D) from that screen helps a lot.

## How Zapping works

The idea is the same on all three islands.

1. A statue (or Vessel) has an egg list: the eggs it needs, and how many of each. The game calls it the Egg Inventory.
2. You breed one of those monsters on another island, as usual.
3. When the egg is ready, instead of sending it to the Nursery, you Zap it to the statue. A Zapped egg can't be taken back out.
4. When the list is full, the monster wakes up (Wublins), is revived (Celestials), or becomes an egg you incubate (Vessels).

Each statue has a time limit. On Wublin and Celestial Island the clock starts with the first egg you Zap in. The game warns you, for example: "Once the first egg is Zapped into this Wublin Statue, you will have only 3 days to finish filling it before it resets! Continue?" On Amber Island the clock starts as soon as you place the Vessel.

If the time runs out, the statue expires. You can then fill the rest with diamonds, or take the coin value of the eggs you put in and start again (on Amber Island you get Relics instead of coins and the Vessel is thrown away).

Two islands can't Zap at all: the game blocks it from Seasonal Shanty and Mythical Island.

## A statue is a monster that's asleep

In the game's menus a statue is just a monster. Nothing calls it a statue until you read its help text.

- You buy one in the Market's MONSTERS tab like any other monster, for example "Scargo, 3,000 Coins" on Wublin Island. It's placed as a statue.
- On the island it's in the Monsters group of Control+Shift+O, with a name of its own like any monster ("Tecciz, Scargo").
- Selecting it gives HELP, INFO, MOVE and INVENTORY, instead of FEED. INVENTORY opens its egg list. The game also shows a WAKE UP button, greyed out until the list is full, and the mod leaves greyed-out buttons out of the Tab list.

The mod adds the word "statue" to what it says, so you can tell a sleeping one from an awake one.

## Before you Zap: check what a statue needs

Go to the statue's island (Control+Shift+M, Map) and press Control+Shift+O. Statues are in the Monsters group. Each one says its name, what it will become, and its egg list, for example:

"Gullp, Brump, statue, 0 of 8 eggs: Fwog 0 of 2, Furcorn 0 of 6"

Once the first egg is in, the time left is added at the end, and if it ran out you hear "time ran out".

I write down what every statue needs before I start breeding. To plan before you buy, statue-egg-lists.md has every Wublin's, Celestial's and Vessel's list, with prices and time limits. breeding-guide.md says how to breed each monster on the first five islands.

I've heard this on Wublin Island. Celestials and Vessels are asked the same way in the game, so they should read the same, but I haven't checked them yet.

## Zapping an egg

1. Breed the monster on its own island.
2. When it says "Breeding Structure, breeding finished, egg ready" in Control+Shift+O, press Enter on it. A screen opens, for example "You've bred Bowgart", with the buttons Close, WAIT, SPEED UP and ZAP.
3. Tab to ZAP and press Enter.
4. A list opens: "Select the Wublin you want to Zap this egg into" (or Celestial, or Vessel).
5. Tab through it. Each statue is one item, for example "Zap into Tezzla, 2 of 6 eggs, 1 T-Rox still needed, 47 hours left". The "still needed" part says how many of the egg I'm zapping that statue wants. Press Enter on the one you want.
6. The first egg into a statue gets the time-limit warning above; answer Yes.

Each statue also has "Inventory for Tezzla", which opens its egg list. A statue that ran out of time says "Tezzla, expired", and pressing Enter on it just tells you to go and reset it. If you have more than one of these islands, there's a tab for each, for example "Wublin tab, showing" and "Celestial tab".

The list gives the statue's name, not what it becomes, so check Control+Shift+O on the statue's island if you need to know which is which.

If no statue needs the egg, the game says "None of the Wublins currently on Wublin Island need this egg." If you don't have a statue placed at all, it says so and the egg can go to the Nursery as usual.

## Wublin Island

Wublin Island runs on Electricity. Its Wublins are statues that wake up once you've Zapped in every egg on their list. When one is full, the game tells you: "Your Wublin is ready to wake up! Would you like to go to Wublin Island?"

- Some statues only appear at certain times of the year.
- Rare and Epic Wublins evolve from a Wublin you already have, again by Zapping eggs. "Your Wublin is ready to evolve!" means one is full.
- If a Wublin expires, the game says "This Wublin has expired! Go to Wublin Island to reset the Monster and try again!" On Wublin Island you then choose to fill the remaining eggs with diamonds, or collect their coin value and try again.

Untested: the screens on Wublin Island itself, where you wake a full statue (WAKE UP), fill the rest with diamonds (FILL REMAINING) or reset an expired one (COLLECT). They may be hard to use until I've been through them.

## Celestial Island

Celestial Island opens at level 15. Celestials are bought with Keys in the Market, and you can place up to 5 of each kind. They fill the same way as Wublins: Zap eggs until the list is full, then REVIVE.

After reviving, a Celestial can ascend into its Adult form. Ascending also needs a full egg list, and it's only possible during that Celestial's time of the year ("The right stars aren't in the sky right now"). The game's promotions say when, for example "Adult Plixie available to ascend on Celestial Island".

- Early Ascension: Celestials can try to ascend before their list is full. If it fails, some eggs are lost, but you get Wildcards.
- Wildcards stand in for any egg in any list. How many a slot costs depends on how rare and complex the egg is.
- If the year's time runs out, you can collect the coin value of the eggs or buy the missing ones; otherwise it waits until next year.

Untested: the whole of Celestial Island with the mod.

## Amber Island

Amber Island is the home of the Fire Monsters. Instead of statues it has Vessels, which you buy and place. The time limit starts when you place one, and the game tells you how long you have before you buy it.

When a Vessel is full, it turns into an egg that you incubate ("Your Vessel is ready to be converted into an egg and incubated!"). If it expires, you can buy the missing eggs, or collect some Relics and throw it away. Some Vessels only take eggs at certain times ("isn't currently accepting eggs").

Amber Island also has the Crucible, where Rare and Epic Fire Monsters come from. It unlocks as you collect more kinds of monster on Amber Island.

Untested: the whole of Amber Island with the mod.

## Tips

- Check the egg lists first (Control+Shift+O on the statue's island), then breed for them.
- Don't Zap the first egg into a statue until you can finish it in time. The clock only starts then (except on Amber Island).
- Long breeding times mean rarer monsters (see breeding-guide.md), so start the slow eggs first.
- Be careful with FILL REMAINING and the diamond fills: they spend diamonds.
