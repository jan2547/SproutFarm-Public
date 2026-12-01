# 🌱 SproutFarm

A cozy 2D pixel-art farming game developed using **Godot 4 and GDScript**.

**Project Type:** Personal Project  
**Development Stage:** Early Development  
**Current Version:** v0.1 — Foundation (proposed)

## Overview

SproutFarm is a personal game development project set on a peaceful island surrounded by a lake.

I originally started this project because I wanted to create a cozy farming game that I would enjoy playing myself. I also wanted a relaxing side project that I could work on at my own pace whenever I needed a break from other engineering projects.

While the project started as a creative outlet, it has also become an opportunity for me to explore game development, learn GDScript, and experiment with different gameplay systems.

My long-term goal is to create a peaceful farming experience where players can explore, grow crops, interact with their surroundings, and care for autonomous farm animals. Eventually, I'd love to create a playable version that I can share with my friends.

## Technologies Used

- **Game Engine:** Godot 4
- **Language:** GDScript
- **Version Control:** Git and GitHub
- **Game Systems:** 2D Movement, Collision Detection, Animation, Object Interaction

## Version History

### 🌱 v0.1 — Foundation (Current Development)

The first stage focuses on building the foundation of the game, including character movement, the environment, and basic interactions.

**Implemented Features:**
- Player movement using WASD or arrow keys
- Four-directional character animations
- Camera following the player
- Tile-based island environment
- Collision detection for the player and objects
- Y-sorting for character and object depth
- Basic object interaction system
- Dialogue box for displaying messages
- Reusable scenes for environmental objects

This version establishes the basic systems needed for future gameplay development.

## Next Version Overview

### 🌿 v0.2 — Farming Basics (Planned)

The next milestone will focus on making the island more interactive and introducing the first farming mechanics.

**Planned Features:**
- Basic planting system
- Watering and growing crops
- Harvesting crops
- Improved interactions with environmental objects
- Further improvements to the island environment and collision system

**Goal:** Create a simple farming experience where the player can explore the island and grow their first crops.

## Future Plans

Beyond v0.2, I'd like to continue expanding SproutFarm with:

- Inventory and farming tools
- Autonomous farm animals
- Day and night cycle
- Additional areas to explore
- More interactive objects and environments
- A playable version to share with friends

These features are long-term goals and may change as the project develops.

## How It Works

SproutFarm uses Godot's scene and node system to organize different parts of the game.

- **Player Movement:** Uses `CharacterBody2D` and `move_and_slide()` to control the character.
- **Animation:** Changes the character's animation based on movement direction.
- **Collision Detection:** Prevents the player from walking through obstacles.
- **Object Interaction:** Allows the player to interact with nearby objects.
- **Dialogue System:** Displays messages using a reusable dialogue box.
- **Scene Organization:** Separates characters, trees, and environmental objects into reusable scenes.

## Source Code

This public repository contains selected scripts and scene files from the project.

Some third-party art assets are excluded because they belong to their original creator. As a result, the public repository is intended to showcase the code and development progress rather than provide a complete playable version.

## What I Learned

Through this project, I've gained experience with:

- Programming in GDScript
- Using Godot's scene and node system
- Implementing character movement and animations
- Working with 2D collision detection
- Creating reusable objects and interaction systems
- Organizing and expanding a game project over time

## Art Credits

This project uses pixel-art assets from the [Sprout Lands Asset Pack](https://cupnooble.itch.io/sprout-lands-asset-pack) by **Cup Nooble**.

All artwork belongs to its original creator and is used under the asset pack's license.
