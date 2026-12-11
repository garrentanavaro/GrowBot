# GrowBot

A 2D farming simulation game made in Unity. You play as a small robot that wakes up on an abandoned farm and brings it back to life: plant seeds, water them, harvest the crops, sell them, and spend the money on more seeds, one day at a time.

The theme is technology helping farmers, inspired by SDG 2 (Zero Hunger) and SDG 9 (Industry, Innovation and Infrastructure). The original concept is in [GameIdea.md](GameIdea.md) (Bahasa Indonesia).

| | |
|---|---|
| ![The farm on day one, next to the sell box](docs/screenshots/farm.webp) | ![The quest log while corn grows](docs/screenshots/quests.webp) |
| ![The plant book page for corn](docs/screenshots/plant-book.webp) | ![The seed shop](docs/screenshots/shop.webp) |

## Features

- **Farming loop**: hoe the soil, plant seeds, water them, and watch each crop grow through its stages before you harvest it.
- **Energy and days**: every action uses energy from the energy bar. Sleeping starts a new day and restores it.
- **Selling and money**: drop your harvest in the sell box; it pays out when the next day starts.
- **Seed shop**: buy corn, carrot, and wheat seeds with the money you earn.
- **Quests**: a quest board gives you goals, such as delivering a number of crops, with a reward when you finish.
- **Plant book**: an in-game encyclopedia with each crop's scientific name, price, growth time, and description.
- **Hotbar** for tools and seeds, plus teleporters between areas of the map, a main menu, and background music.

## Controls

| Key | Action |
|---|---|
| WASD or arrow keys | Move |
| Space | Use the selected tool or interact |
| E | Put crops in the sell box |
| A / D or ← / → | Turn the pages of the plant book |

## Running it

1. Install **Unity 6 (6000.0.37f1)** through Unity Hub.
2. Clone this repository and add the folder in Unity Hub (**Add → Add project from disk**).
3. Open `Assets/Scenes/MainMenu.unity` and press **Play**.

## Project structure

```
Assets/Scripts/     the gameplay code (C#): crops, energy, days, hotbar, shop, sell box, quests, plant book
Assets/Scenes/      MainMenu and Game
Assets/Prefabs/     reusable game objects
GameIdea.md         the game concept
```

## Credits

The gameplay code in `Assets/Scripts` is my own. The pixel art, effects, and fonts come from third-party asset packs, kept in their own folders under `Assets/` (Cainos, Gelzo, Happy Harvest, Medieval Buildings and Objects, Pixel Art Farm Tools, PixelCropsArt, Tiny Pack, and TravelBookLite).
