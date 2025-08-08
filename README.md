# React Tic-Tac-Toe Game

A classic Tic-Tac-Toe game built with React, featuring an interactive game board and move history functionality.

## Features

- **Interactive Game Board**: Click on squares to place X or O
- **Game Logic**: Automatically detects winners and prevents invalid moves
- **Move History**: Navigate through game history with "Go to move" buttons
- **Turn Indicator**: Shows whose turn it is (X or O)
- **Winner Detection**: Displays the winner when the game ends

## How to Play

1. Players take turns clicking on empty squares
2. X always goes first
3. The game automatically alternates between X and O
4. Win by getting three of your marks in a row (horizontally, vertically, or diagonally)
5. Use the move history buttons to jump back to any previous game state

## Getting Started

### Prerequisites
- Node.js installed on your machine

### Installation

1. Clone this repository
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   npm install
   ```

### Running the Game

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) to play the game in your browser.

## Available Scripts

- `npm start` - Runs the app in development mode
- `npm run build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm run eject` - Ejects from Create React App (one-way operation)

## Built With

- **React** (v19.1.0) - JavaScript library for building user interfaces
- **React DOM** (v19.1.0) - React package for working with the DOM
- **Create React App** - React toolchain for development

## Tutorial

This project was built by following the official [React tutorial](https://react.dev/learn/tutorial-tic-tac-toe) from react.dev. The tutorial covers fundamental React concepts including:

- Components and JSX
- Props and state management
- Event handling
- Conditional rendering
- Working with arrays and keys
- Lifting state up

## Project Structure

```
src/
├── App.js          # Main game components (Game, Board, Square)
├── index.js        # Entry point
└── styles.css      # Game styling
```

## Components

- **Game**: Main component managing game state and history
- **Board**: Renders the 3x3 game grid and handles moves
- **Square**: Individual clickable square component