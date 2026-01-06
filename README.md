# Avengers: Endgame Game

## Overview
This project is a game inspired by the Avengers: Endgame universe. Players will take on the role of various heroes, battling enemies and bosses while navigating through different scenes that represent key moments from the film.

## Project Structure
The project is organized into several directories and files:

- **src/**: Contains the source code for the game.
  - **main.ts**: Entry point of the game.
  - **game.ts**: Main game class managing the game state.
  - **scenes/**: Contains different scenes of the game.
    - **BootScene.ts**: Handles initial loading of assets.
    - **PreloadScene.ts**: Manages loading of game assets.
    - **MainMenuScene.ts**: Displays the main menu.
    - **BattleScene.ts**: Manages gameplay during battles.
    - **EndgameScene.ts**: Displays the end of the game.
  - **entities/**: Contains classes for game entities.
    - **Player.ts**: Represents the player character.
    - **Enemy.ts**: Represents standard enemies.
    - **Boss.ts**: Represents boss characters.
  - **systems/**: Contains systems that manage game logic.
    - **InputSystem.ts**: Handles user input.
    - **CombatSystem.ts**: Manages combat interactions.
    - **AISystem.ts**: Controls enemy behavior.
  - **ui/**: Contains UI components.
    - **HUD.ts**: Manages the heads-up display.
    - **Menu.ts**: Handles in-game menus.
  - **types/**: Contains TypeScript types and interfaces.

- **public/**: Contains public assets.
  - **index.html**: Main HTML file for the game.

- **assets/**: Contains game assets.
  - **audio/**: Audio files for sound effects and music.
  - **sprites/**: Sprite images for characters and backgrounds.
  - **levels/**: Level design files.

- **package.json**: Configuration file for npm.

- **tsconfig.json**: TypeScript configuration file.

- **webpack.config.js**: Webpack configuration file.

- **jest.config.js**: Jest configuration file.

- **.gitignore**: Specifies files to ignore by Git.

## Setup Instructions
1. Clone the repository to your local machine.
2. Navigate to the project directory.
3. Run `npm install` to install the necessary dependencies.
4. Use `npm run build` to compile the TypeScript files.
5. Open `public/index.html` in a web browser to play the game.

## Gameplay
Players will navigate through various scenes, engage in battles, and experience the storyline inspired by Avengers: Endgame. The game features different characters, each with unique abilities, and players must strategize to defeat enemies and bosses.

## Contributing
Contributions are welcome! Please submit a pull request or open an issue for any suggestions or improvements.