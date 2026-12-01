# Tower Defense — Gameplay Systems Contribution

University team project built with Unreal Engine 5.6 and Blueprint visual scripting. This portfolio case study documents a contribution to the enemy gameplay and wave systems using the original Git history as evidence.

## Contribution scope

- Enemy gameplay: a shared enemy parent Blueprint and six enemy variants, initial enemy attributes, collision experiments and iterative gameplay refinements.
- Path-based gameplay: prototyping enemy spawning along a line for integration with the main game; subsequent enemy Blueprint packages contain spline-related references.
- Wave progression: a wave spawner, demo spawn counts, multiple waves and initial level progression.
- Game rules: end-of-game handling when an enemy reaches the end of its route, alongside integration with the wider team's gameplay systems.

The contribution is part of a collaborative project. The art, character models, audio, level design and other teammates' work are not claimed as individual work. [Contribution evidence](CONTRIBUTION.md) provides the supporting commit references and explains the limits of the review.

## Gameplay systems overview

The following diagram summarizes the areas of work described by the commit history; it is a conceptual view of the gameplay systems.

```mermaid
flowchart LR
    Waves[Wave spawner] --> Enemies[Enemy variants]
    Parent[Shared enemy Blueprint] --> Enemies
    Enemies --> Movement[Route-based movement]
    Movement --> End[Route-end game rule]
```

## Original project

[Team repository (historical Git remote)](https://github.com/UKSW-Gra-Tower-Defense-grupa-nr-6/uksw-gra-tower-defense-grupa-nr-6). Its current public availability has not been confirmed.

This repository contains documentation only. No original Unreal project files, third-party assets or team source files are redistributed. It is not a runnable game; no build or gameplay test is claimed.
