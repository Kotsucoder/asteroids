# Asteroids

A small arcade-style Asteroids clone built with Python and Pygame while following Boot.dev's Asteroids project.

## Features

- Player-controlled ship with rotation, forward thrust, and reverse movement
- Shooting with a built-in cooldown
- Procedurally spawned asteroids entering from the screen edges
- Asteroids split into smaller fragments when hit
- Collision-based game over state
- Debug/event logging to JSONL files during gameplay

## Tech Stack

- Python 3.13+
- Pygame 2.6.1

## Getting Started

### Option 1: `uv` (matches this repo)

```bash
uv sync
uv run main.py
```

### Option 2: `pip`

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pygame==2.6.1
python3 main.py
```

## Controls

- `W`: move forward
- `S`: move backward
- `A`: rotate left
- `D`: rotate right
- `Space`: shoot
- Close the game window to quit

## How It Works

The game opens in a `1280x720` window and runs at up to 60 FPS. Asteroids spawn from random screen edges, drift inward, and split into smaller pieces when shot unless they are already at the minimum size.

If the player collides with any asteroid, the game prints `Game over!` and exits.

## Logging

This project currently writes two debug files in the project root while the game runs:

- `game_state.jsonl`: periodic snapshots of groups, positions, velocities, and other object state
- `game_events.jsonl`: gameplay events such as asteroid splits, shots landing, and player hits

## Project Structure

```text
main.py           Game loop and collision handling
player.py         Player movement, rotation, and shooting
asteroid.py       Asteroid drawing, movement, and splitting
asteroidfield.py  Asteroid spawning system
shot.py           Projectile behavior
circleshape.py    Shared circle-based collision logic
constants.py      Tunable gameplay constants
logger.py         JSONL state and event logging
```

## Notes

This is a learning project built by following Boot.dev's guided Asteroids course, with the current implementation focused on the core gameplay loop rather than menus, scoring, sound, or win conditions.
