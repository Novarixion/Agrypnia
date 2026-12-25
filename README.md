<p align="center">
  <a href="https://novarixion.itch.io/agrypnia"><img src="images/banner.jpg" alt="AGRYPNIA: I Didn't See"></a>
</p>

<p align="center">
  <b>A first-person psychological labyrinth, made in Unity by a solo developer.</b><br>
  <a href="https://novarixion.itch.io/agrypnia"><b>Play the free demo on itch.io</b></a> · <a href="https://www.youtube.com/watch?v=-SgOh4TBcys">Watch the trailer</a> · <a href="README.tr.md">Türkçe</a>
</p>

> You told the police you didn't see his face.
> You did.

Now you can't sleep. Every night you wake up in a ruined courtyard with three doors, and behind each door a voice is waiting for you.

- **PEITHO** is sweet. She wants you to forget.
- **HARMONIA** is calm. She wants you to look at the facts.
- **OIZYS** is cruel. She wants you to remember everything.

The demo covers the first six nights and ends with a scene from the seventh. Windows, English and Turkish.

## Trailer

[![Watch the trailer](images/trailer.jpg)](https://www.youtube.com/watch?v=-SgOh4TBcys)

## Screenshots

| | |
|---|---|
| ![The courtyard](images/courtyard.jpg) | ![Lava belts](images/lava.jpg) |
| ![Swinging axes](images/axes.jpg) | ![The colour hall](images/colour-hall.jpg) |
| ![The interrogation](images/interrogation.jpg) | ![Spike dance](images/spike-dance.jpg) |

## How the labyrinth adapts

The mazes are not the same for everyone. Everything below runs on the player's own machine, without any online model.

| Part | What it does | Method |
|---|---|---|
| Level generation | Builds each maze, its keys, doors and traps | Genetic algorithm + path carving |
| Fairness check | Every maze must be solvable before the player sees it | Time-aware A* (position, keys, trap timing, poison, sliding) |
| Trap placement | Learns which trap positions matter instead of being decoration | Model trained on simulated players |
| Skill tracking | One estimate per trap type, with its uncertainty | Beta-Binomial, Thompson sampling |
| Player ability | Ability and maze difficulty on the same scale | Online logistic (Rasch) model |
| Digital twin | A virtual copy of the player that tries candidate mazes first | Particle filter |
| Path choices | Predicts which way the player turns at a junction | Conditional logit |
| The hunter | A twin that predicts your route and tries to cut you off | The path model above + pathfinding |

Pathfinding and learning code are written for this game: no NavMesh and no machine learning library in the loop.

One honest number: picking a maze by the twin alone missed the real number of deaths by 1.72 per level on average. Blending it with a second model, a "ghost" built from the player's recorded decisions, and correcting it online brought that down to about 1.06. This was measured on 83 of my own recorded levels, so it says little about other players yet.

## Tech

- Unity 6 (URP), C#, IL2CPP
- The rules, solver, generators and player models live in a core library with no Unity dependency, covered by 792 automated tests
- Play mode tests run the real game scene
- Custom shaders for the sky, sea, flames, water and stone
- Models made in Blender

## About this repository

This is a showcase page. The game's source code is private, and the playable build is on [itch.io](https://novarixion.itch.io/agrypnia). If you get stuck or find a bug, leave a comment there or open an issue here.

## Credits and AI disclosure

AGRYPNIA is my own project: the story, the game design and the direction are mine. I got help from AI tools along the way. Music: Suno. Some statues: Tripo AI.

© 2026 Novarixion. All rights reserved.
