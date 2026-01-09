# Awakened World

A text-based exploration and combat game set in a massive world where energy flows from a sleeping god.

## Quick Start

1. Activate virtual environment:
   ```bash
   source venv/bin/activate  # macOS/Linux
   venv\Scripts\activate     # Windows
   ```

2. Run game:
   ```bash
   python run_game.py
   ```

## Development

- Main code is in `game/` directory
- Game data in `data/` directory  
- Save files in `saves/` directory

## Project Structure

```
awakened_world/
├── game/           # Main game code
│   ├── core/       # Core systems (player, world, state)
│   ├── systems/    # Game mechanics (combat, energy, inventory)
│   ├── entities/   # Characters and beasts
│   ├── content/    # Locations, dialogue, events
│   └── utils/      # Helper functions
├── data/           # Game data files
├── saves/          # Player save files
└── tests/          # Unit tests
```

## Next Steps

1. Set up virtual environment (see SETUP_GUIDE.md)
2. Implement basic game loop
3. Build combat prototype
4. Create world content
