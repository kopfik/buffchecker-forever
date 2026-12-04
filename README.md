# Buff Checker (WoW Forever)

## Development has ended here. This addon moved to [petynkaddons-forever](https://github.com/kopfik/petynkaddons-forever).

**This repository is no longer updated. Download the current version from https://github.com/kopfik/petynkaddons-forever**

**Your own action bar whose buttons know whether their buff is on.**

Buff Checker is a World of Warcraft addon for the Forever client. It gives you a small bar of buttons, the same look as the game's action bars. You decide what each button casts or uses. On top of that, a button can **watch a buff**. When the buff is on, the button gets out of the way. When the buff is missing or about to run out, the button shows up in red, and one click puts the buff back.

So instead of checking your buffs before every pull, you just look at the bar: if it is empty, you are ready.

![Buff Checker: the bar with missing buffs (left) and the settings window](docs/screenshot.png)

---

**Project status:** Early version, before 0.1. It is used daily by the author and a few guild mates. Saved settings may change format between versions.

**Transparency:** Buff Checker is written entirely by AI. All of the code and this documentation were produced by an AI coding assistant (Claude). The maintainer is not a programmer and did not write any of it by hand. His part was deciding what the addon should do, testing every change in the game and reporting what was wrong. The code is one Lua file, kept readable and commented so that anyone can check it.

**License:** [MIT](LICENSE)

---

## Contents

- [The idea in one minute](#the-idea-in-one-minute)
- [Install](#install)
- [First setup, step by step](#first-setup-step-by-step)
- [What a button looks like and why](#what-a-button-looks-like-and-why)
- [Three kinds of lines](#three-kinds-of-lines)
- [Click slots: what a click does](#click-slots-what-a-click-does)
- [Which buff a line watches](#which-buff-a-line-watches)
- [The settings window, piece by piece](#the-settings-window-piece-by-piece)
- [Moving, sizing and hiding the bar](#moving-sizing-and-hiding-the-bar)
- [Characters and dual spec](#characters-and-dual-spec)
- [In combat](#in-combat)
- [Default lines](#default-lines)
- [New version notice](#new-version-notice)
- [Questions and problems](#questions-and-problems)
- [Requirements](#requirements)

---

## The idea in one minute

Take a mage as an example. You want Arcane Intellect, Mage Armor and Wizard Oil on you all the time.

1. You put these three into Buff Checker's list.
2. You tell each line what a click does: Arcane Intellect casts Arcane Intellect, Wizard Oil uses the oil from your bags and puts it on your weapon.
3. Now you play. While all three buffs are on, **the bar is empty**: nothing on screen.
4. Your Arcane Intellect has less than 2 minutes left: its button **appears** with a countdown.
5. It runs out: the button turns **grey with a red tint**.
6. You click it: Arcane Intellect is cast on you and the button **disappears** again.

That is all there is to it. Everything else in this README is detail: more click options, buttons that stay on the bar all the time, buttons for trinkets and potions, and what happens in combat.

What Buff Checker is **not**:

- Not a raid buff tracker. It looks only at your own character.
- Not an automation tool. Nothing is cast without your click.
- Not a replacement for your normal action bars. It is meant for the things you do between fights.

## Install

1. Download this repository (on the web page: Code / Download ZIP, then unpack it).
2. Copy the folder `BuffChecker` (the one with `BuffChecker.toc` inside) into `World of Warcraft/_forever_/Interface/AddOns/`.
3. Start the game, or type `/reload` if it is already running.
4. On the character screen, under **AddOns**, check that Buff Checker is enabled.

Your settings are stored by the game in `WTF/Account/<account>/SavedVariables/BuffChecker.lua`, not in the addon folder. You can replace the addon folder with a newer version and keep your settings.

## First setup, step by step

After the first install the bar is empty, because no character is set up yet. Do this once on every character you want to use it on:

1. Type **`/bc`** in chat. The settings window opens.
2. Press **Add this char** (top right). Your character gets a short starting list that fits its class (see [Default lines](#default-lines)).
3. **Tick** the box at the start of every line you want watched. Untick the ones you do not care about.
4. Want a buff that is not in the list? Get the buff on you, open **Active buffs** (second line), pick it and press **Add**. Or type its spell ID into the **Spell ID** line at the top of the list (the number in the Wowhead link, for example `wowhead.com/classic/spell=1459` → `1459`).
5. Tell each line what a click does: open your spellbook or bags and **drag** a spell or an item onto the **L** square of that line. L means left click. See [Click slots](#click-slots-what-a-click-does) for the other three squares.
6. Tick **Show all** at the bottom. Now every button is on screen, even the buffs you have. Hold **Alt** and drag the bar to where you want it.
7. Close the window (Esc, the X, or a middle click on the window). **Show all** switches itself off.

Done. From now on the buttons come and go by themselves.

## What a button looks like and why

| What you see | What it means |
|---|---|
| Nothing | All watched buffs are on, with more than 2 minutes left. |
| Normal colour icon with a time in the top left corner (`2m`, `45s`) | The buff is on, but runs out soon (less than 2 minutes). |
| Grey icon with a red tint | The buff is **missing**. Click to put it back. |
| Normal colour icon with a clock sweep over it | A **short** buff (2 minutes or less, for example a 1-minute proc) is on. The sweep shows how much time is left. |
| Normal colour icon, no time | A line set to **always** whose buff is on, or an **empty** line (see below). |
| Number in the bottom right corner | How many of that item you have in your bags (oil, potion...). |

Hover over a button to see its name, its state (Missing / Expires soon / OK) and what each click does.

Short buffs (2 minutes or less) stay on the bar the whole time: with the sweep while they are on, red when they are gone. That way you see a short proc come and go.

## Three kinds of lines

Every line in the list is one button on the bar. A line can be one of three kinds:

**1. A normal buff line.** It watches a buff. The button is **only there when you need it**: missing or running out. This is the main use.

**2. A buff line with "always" ticked.** It still watches the buff, but the button **never disappears**. It is in colour when the buff is on and red when it is missing. Useful when you switch between two buffs and want a button to switch with, for example Mage Armor / Ice Armor: left click for one, right click for the other, and the icon shows the one you have on.

**3. An empty line** (button **Add empty**). It watches nothing. It is simply a button that is always on the bar and does whatever you put into its click slots: a trinket, a potion, a spell you want close at hand. Gear is put on instead of used. Two trinkets on L and R make a trinket swap button: left click wears one, right click the other, in the same trinket slot, and the icon shows the one you wear.

## Click slots: what a click does

Every line has four click slots, the small squares **L**, **R**, **S+L** and **S+R** in the window:

| Slot | Click on the button |
|---|---|
| L | Left click |
| R | Right click |
| S+L | Shift + left click |
| S+R | Shift + right click |

- **To fill a slot**, drag a spell from the spellbook or an item from your bags and drop it on the square. The square then shows its icon.
- **To empty a slot**, right click the square.
- **An empty slot does nothing.** Clicking the button with it is harmless.
- A shortcut: dropping a spell or an item **directly on a button on the bar** puts it into that line's L slot.

What happens on a click depends on what is in the slot:

- **A spell** is always cast **on yourself**, even when you have something else targeted.
- **An item** is used, like a right click on it in your bags.
- **A weapon oil, stone or poison** on an oil line is used and put on the right weapon right away (main hand, or off hand on the Off-hand Oil line).
- **Gear** (trinket, ring...) is put on, not used.

Clicks with **Alt** or **Ctrl** held do nothing, because Alt + drag moves the bar and Ctrl + mouse wheel sizes it. A **middle click** (pressing the mouse wheel) on a button opens the settings window.

The fifth square, at the **start** of the line (before the name), is the **icon slot**. It is not a click. What you drop there only gives the button its picture. Empty means the buff's own icon.

## Which buff a line watches

You do not need to understand this to use the addon, but it explains some things that may surprise you.

- A buff is recognised by its **name**, not by its rank. "Arcane Intellect" added as rank 1 is also happy with rank 5, and with Arcane Brilliance on the default line.
- **A spell in a click slot counts as the buff too.** If Mage Armor is on L and Ice Armor on R, the line is happy with either one. So when you want one button for "one of these buffs", put each of them into a click slot.
- A buff with no timer (an aura, a buff that lasts until you cancel it) counts as on and never "runs out soon".
- The **oil lines** do not watch a buff but the temporary enchant on your weapon. The Off-hand Oil line stays quiet when your off hand is not a weapon (a shield, a book, nothing).

## The settings window, piece by piece

Open it with **`/bc`** (also `/buffchecker`), with a middle click on any button, or with the gear button on the bar's frame. Esc, the X or a middle click anywhere over the window closes it. It can also be reached from the game's Options → AddOns → Buff Checker.

**Top line: whose list you are looking at**

- **The character drop-down** chooses whose list is shown below. It starts on the character you are logged in with. You can choose any other character you have set up and change its list from here.
- **Copy from this char** replaces the list of the character you are **on** with a copy of the list of the character **chosen** in the drop-down (buffs, order, and for both specs the ticks, click slots and icons). It asks first. It is grey while your own character is chosen.
- **Add this char** puts the character you are on into the list, with a starting list for its class. It is grey when the character is already there.
- **Remove** deletes the chosen character and its whole list.

**Second line: talents, adding buffs and size**

- **Primary / Secondary** chooses which talent group of the chosen character you are editing (see [Characters and dual spec](#characters-and-dual-spec)). It starts on the one you are in, shown in green.
- **Active buffs** lists the buffs you have on you right now. Pick one and press **Add**. Buffs already in the list are grey.
- **Icon size** sets the size of the buttons (24 to 80, the game's own action bars are 45). Type a number and press Enter.

**The list.** The first line adds a buff by **Spell ID**. **Add empty** on the right adds an [empty line](#three-kinds-of-lines). Every other line is one button, from left to right:

| Part | What it does |
|---|---|
| Checkbox | Ticked = this line is on the bar. Unticked = it stays in the list but is ignored. (For the spec chosen above.) |
| Icon slot | Drop a spell or an item here to change the button's picture. |
| Name and grey number | The buff and its spell ID (an oil line shows the item ID). |
| L, R, S+L, S+R | The [click slots](#click-slots-what-a-click-does). |
| always | Keep the button on the bar all the time ([kind 2](#three-kinds-of-lines)). |
| Arrows | Move the line up or down. The order of the list is the order of the buttons on the bar. |
| Remove | Delete the line. Its tick, click slots and icon are forgotten too. |

**Bottom line**

- **Show all** shows every ticked button, even those whose buffs are fine, so you can see and place the whole bar. It turns itself off when the window closes.
- **Frame** puts a window frame around the buttons, with a title, a gear button (opens the settings) and an X (hides the bar).
- **Save user** remembers the whole list of the chosen character as it is now, both specs. **Restore user** brings that saved state back. Use it before you experiment.
- **Restore defaults** puts back any [default lines](#default-lines) for the chosen character's class you have deleted, unticked. It does not touch your other lines.

## Moving, sizing and hiding the bar

- **Move:** hold **Alt** and drag any button (or the frame). Tick **Show all** first if the bar is empty.
- **Size:** hold **Ctrl** and turn the mouse wheel over the buttons, or type a number into **Icon size**. Without Ctrl the wheel still zooms the camera as usual.
- **Layout:** up to 6 buttons in a row, more start a new row below. Visible buttons always close up from the left, so there are no gaps.
- **Hide:** with **Frame** on, the X on the frame hides the bar. Opening `/bc` brings it back.

Moving, sizing and hiding do not work in combat (the game does not allow it).

## Characters and dual spec

- **Every character has its own list.** Changing one character never changes another. To start a new character from an existing one, use **Add this char** and then **Copy from this char**.
- A character that was never added with **Add this char** has no bar at all.
- **Dual spec:** each talent group (Primary and Secondary) has its own ticks, its own **always** and its own click slots. The list of lines and their order are the same for both. The bar always uses the talents you are in. When you switch talents, the bar switches with them and Buff Checker writes a line in chat.
- **Editing the other spec:** the **Primary / Secondary** drop-down in the window (under the character) chooses which spec you are editing. You can set up both without switching talents. The one you are in now is shown in green.
- The first time a spec is used, it starts with a copy of the other one.

## In combat

The game hides buffs from addons in combat and in boss encounters. It also does not let addons show, hide or move clickable buttons there. Buff Checker works around this as far as the game allows:

- **When combat starts,** the buttons that were visible stay where they are. Every other ticked line gets an **invisible** button right behind them, so it can appear in its place if its buff runs out during the fight.
- **It goes by the clock.** A buff seen before the fight runs out when its time is up, and its button appears.
- **It notices your own casts.** Casting a watched buff (from your action bars or from a Buff Checker button) counts as the buff being back on for its usual length. Some spells put on a buff with a different name (Ice Barrier → Frigid Power). Buff Checker learns these by itself outside of combat, the first time it sees it happen.
- **When combat ends,** it reads the real state again and rearranges the bar.

Because those buttons are invisible but there, a click on the empty space right next to the bar during a fight can cast or use what is in that line's click slot.

The limit: a buff that disappears early during a fight (dispelled, clicked off) is not noticed until the fight ends. And the bar cannot be moved, resized or changed while you are in combat. Changes you make in the window then show up right after it.

## Default lines

A character added with **Add this char** starts with these lines. Lines marked *mage* are only given to mages. They all start **unticked**, so nothing shows until you tick what you want. They can be deleted like any other line. **Restore defaults** puts deleted ones back.

| Line | Watches | Click |
|---|---|---|
| Well Fed | Well Fed | nothing (drop your food on L) |
| Arcane Intellect *(mage)* | Arcane Intellect or Arcane Brilliance | L: Arcane Intellect |
| Wizard Oil | temporary enchant on the main hand | L: Wizard Oil (put on the main hand) |
| Off-hand Oil | temporary enchant on the off hand, only when it is a weapon | L: Wizard Oil (put on the off hand) |
| Well-Rested | Well-Rested | L: Cozy Sleeping Bag |
| Amplify / Dampen Magic *(mage, always)* | either of the two | L: Amplify Magic, R: Dampen Magic |
| Mage Armor / Ice Armor *(mage, always)* | Mage Armor, Ice Armor or Frost Armor | L: Mage Armor, R: Ice Armor |

Using a different oil? Drop it on the L slot of the oil line. The counter in the corner then counts that one.

## New version notice

When someone in your guild or in your group has a newer Buff Checker than you, you get one line in the chat, once per session:

```
Buff Checker: a newer version 1.2 is out (you have 1.1). Download it from https://github.com/kopfik/buffchecker-forever
```

How it works: after login, Buff Checker tells its version number to the other Buff Checkers in your guild, and when you join a group also to those in it (party, raid), in a hidden addon message (players do not see these in the chat). Whoever has a newer one tells it back. Nothing is downloaded or installed by itself, the game does not let addons do that. You update the same way as you installed it.

This works only in a guild or a group, and only from version 1.1 on (in a group from version 1.2 on): older versions do not take part.

## Questions and problems

**The bar is not there at all.**
Is the character set up? Open `/bc`. If **Add this char** is not grey, press it. Then: is anything ticked? Did you close the bar with the X? (Opening `/bc` brings it back.) Are your buffs simply all on? Tick **Show all** to check.

**A button is there but clicking does nothing.**
The slot for that click is empty. Open `/bc` and drop a spell or an item on L (or R, S+L, S+R). Also, Alt and Ctrl clicks do nothing on purpose.

**A button stays red although I have the buff.**
The buff on you probably has a different name than the line watches. Hover over the buff in the game to see its exact name. Add it with **Active buffs**, or drop the spell that gives it into one of the line's click slots (a spell in a click slot counts as the buff).

**I added a buff in combat and nothing happened.**
The game does not allow new buttons in combat. It shows up when the fight ends.

**The buff was dispelled in a fight and the button did not show.**
Expected, see [In combat](#in-combat). It shows up when the fight ends.

**I changed something on another character's list and my bar did not change.**
Right: the bar always shows the list of the character you are logged in with. The drop-down only chooses which list you are editing.

**Can I export my settings and import them on another computer?**
There is no export / import text. Copy the file `WTF/Account/<account>/SavedVariables/BuffChecker.lua` to the same place on the other computer (with the game closed). It holds the settings of all your characters.

**How do I start over?**
Choose your character in the drop-down, press **Remove**, then **Add this char**. To keep a backup first, press **Save user** before you experiment and **Restore user** to go back.

## Requirements

- World of Warcraft, Forever client (interface 16001).
- No other addons or libraries.
