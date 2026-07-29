# Deep-Sea-Debt
A 2D educational arcade-style game built with the Godot Engine, designed to raise awareness about ocean conservation and marine pollution.

📷 Game Preview
<img width="1162" height="646" alt="image" src="https://github.com/user-attachments/assets/d09a0f58-d805-4c2e-8a5e-8092475fd249" />
<img width="1310" height="743" alt="image" src="https://github.com/user-attachments/assets/86bc07bd-c54d-4c23-ad87-159aaf6db02d" />

📌 Project Overview
Ocean Guardian combines fast-paced arcade gameplay with an environmental mission. Players navigate a boat across marine ecosystems, clearing floating waste and plastic pollution to restore ocean life. The journey culminates in a challenging boss battle against a colossal, polluted sea creature, symbolizing the critical threat of ocean waste.

🎮 Gameplay Mechanics
Trash Collection System: Scoop up plastic bottles, floating waste, and discarded debris to clean the waters and score points.

Power-Ups & Upgrades: Collect speed boosts, net extensions, and temporary shields to manage increasing hazard density.

Multi-Stage Progression: Navigate through increasingly polluted oceanic zones, leading up to the final boss fight.

Boss Battle Phase: Avoid toxic projectiles and use timing-based attacks to defeat the trash-mutated boss and save the marine habitat.

🕹️ Controls
Up Arrow: Move Up / Accelerate

Down Arrow: Move Down / Reverse

Left Arrow: Move Left

Right Arrow: Move Right

Left Click: Deploy Net / Launch Attack

🌐 Play Online
Play in Browser (itch.io): https://sky2le324.itch.io/deep-sea-debt

🛠️ Web Export & Technical Setup
The game is compiled into WebAssembly (.wasm) and HTML5 using Godot's Web export preset:

WebGL / HTML5 Compatibility: Optimized for instant browser play without additional software downloads.

Cross-Origin Isolation: Configured with COOP/COEP headers to ensure full audio and multi-threading support across modern web browsers.

📚 What I Learnt
Developing this project allowed me to expand my GDScript architecture skills while implementing custom boss state machines and environmental gameplay systems:

Finite State Machines (FSM): Designed structured state logic for the boss fight (Idle, Charging, Projectile Attack, Vulnerable) to create an engaging multi-phase encounter.

Object Pooling & Spawning Systems: Implemented efficient spawning algorithms to continuously generate trash items, hazards, and collectibles without dropping frame rates.

Collision Layers & Area Detection: Utilized Area2D and CharacterBody2D nodes with custom collision layers to handle hook/net interactions, trash pickup triggers, and boss damage zones accurately.

Environmental Storytelling & Impact: Gained experience structuring game mechanics around an educational core message—using gameplay loops to reinforce real-world environmental themes.

Web Platform Optimization: Managed WebGL asset compression, reduced draw calls, and configured hosting settings for smooth performance on itch.io and GitHub Pages.

🛠️ Built With
Engine: Godot Engine (2D Engine, GDScript)

Export Target: Web / HTML5 (WebGL) & Desktop

🎵 Audio & Music Notice
Due to copyright/licensing guidelines, specific background music tracks are not hosted directly in the public source files.
