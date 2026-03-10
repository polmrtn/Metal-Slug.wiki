# Page Content

* [Game Workflow](#game-workflow)

  * [Start & Main Menu](#start--main-menu)
  * [In-Game Screens](#in-game-screens)
  * [Back to Main Menu](#back-to-main-menu)
  * [Level / Game Completed](#level--game-completed)

* [HUD Analysis](#hud-analysis)

* [Sprite Sheet](#sprite-sheet)

---

# Game Workflow

## Start & Main Menu

Before inserting a coin, the game displays the **Neo-Geo system startup screen**, indicating the arcade platform on which the game runs.

<p align="center">
<a href="url"><img src="https://github.com/polmrtn/Metal-Slug/blob/main/images/UI/intro.png" height="600" width="800" ></a>
</p>
<br clear="all">

If no coin is inserted, the game enters **attract mode**, where short gameplay demonstrations are shown.
These scenes introduce the main characters, gameplay mechanics, and visual style of *Metal Slug*, encouraging players to start the game.

<br clear="all">
<a href="url"><img src="https://github.com/polmrtn/Metal-Slug/blob/main/images/UI/intro3.png" align="left" height="400" width="400" ></a>
<a href="url"><img src="https://github.com/polmrtn/Metal-Slug/blob/main/images/UI/intro2.png" align="right" height="400" width="400" ></a>
<br clear="all">
<br clear="all">

After inserting a coin, the **PRESS START** prompt becomes available, allowing the player to begin the game immediately.

---

## In-Game Screens

Once the game starts, a short mission introduction screen appears before gameplay begins.

During gameplay, interface elements remain visible to provide essential information such as:

* player score,
* remaining lives,
* weapon status,
* ammunition,
* available credits.

<br clear="all">
<p align="center">
<a href="url"><img src="https://github.com/polmrtn/Metal-Slug/blob/main/images/UI/Gameplay%20Interface.png" height="600" width="800" ></a>
</p>
<br clear="all">

The interface is designed to minimize screen obstruction while maintaining constant player awareness.

---

## Back to Main Menu

If the player loses all lives and chooses not to continue, the game returns to the main attract mode sequence.

This transition restores the intro loop, allowing new players to join by inserting credits.

---

## Level / Game Completed

After completing a mission, a transition screen briefly displays mission completion feedback before progressing to the next level.

At the end of the game, score results are presented before returning to the main menu loop.

<br clear="all">
<a href="url"><img src="https://github.com/polmrtn/Metal-Slug/blob/main/images/UI/kolokwia.png" align="left" height="400" width="400" ></a>
<a href="url"><img src="https://github.com/polmrtn/Metal-Slug/blob/main/images/UI/kolokwia2.png" align="right" height="400" width="400" ></a>
<br clear="all">
<br clear="all">

---

# HUD Analysis

The Heads-Up Display (HUD) provides real-time gameplay information positioned around the edges of the screen.

Main HUD components include:

* player score located at the top area,
* remaining lives indicator,
* weapon and ammunition display,
* grenade counter,
* credit indicator,
* join-in prompt for second player.

The layout ensures fast readability during intense combat situations without distracting the player from gameplay.


<p align="center">
<a href="url"><img src="https://github.com/polmrtn/Metal-Slug/blob/main/images/UI/Zrzut%20ekranu%202026-03-10%20135448.png" height="600" width="800" ></a>
</p>
<br clear="all">


---

# Sprite Sheet

You can find the sprite sheet containing all UI elements here:

[UI Sprite Sheet](https://github.com/polmrtn/Metal-Slug/tree/main/images/UI/UI%20Sprint%20Sheet)
