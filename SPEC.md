# Tic-Tac-Toe Web Application Specification

## 1. Project Overview

This document outlines the comprehensive specification for a web-based Tic-Tac-Toe game. The application will feature a user-friendly interface, responsive design, and an AI opponent powered by the Minimax algorithm with Alpha-Beta Pruning. The goal is to provide an engaging and challenging single-player experience against an intelligent computer opponent.

## 2. Tech Stack

-   **Frontend Framework:** React (or similar component-based JavaScript library)
-   **Styling:** Tailwind CSS (for utility-first CSS and responsive design)
-   **Build Tool:** Vite (or similar fast development server and bundler)
-   **Language:** JavaScript (ES6+)
-   **State Management:** React's built-in `useState` and `useReducer` hooks for local component and game state.

## 3. Core Logic

### 3.1 Game State Representation

The Tic-Tac-Toe board will be represented as a 1-dimensional array of 9 elements. Each element will correspond to a cell on the 3x3 board.
-   `null` or empty string: Represents an empty cell.
-   `'X'`: Represents a cell occupied by Player X.
-   `'O'`: Represents a cell occupied by Player O (AI).

Example: `[null, 'X', 'O', null, 'X', null, 'O', null, null]`

Mapping to 2D board:
```
[0] [1] [2]
[3] [4] [5]
[6] [7] [8]
```

### 3.2 Minimax Algorithm with Alpha-Beta Pruning

The AI opponent will use the Minimax algorithm to determine its optimal move. This algorithm is recursive and explores possible game states to find the best move, assuming the opponent also plays optimally.

#### 3.2.1 Core Concepts

-   **Recursion:** The Minimax algorithm evaluates moves by recursively calling itself for subsequent game states.
    -   **Maximizing Player (AI):** Aims to choose a move that leads to the highest possible score.
    -   **Minimizing Player (Human):** Assumes the human player will choose a move that leads to the lowest possible score for the AI.
-   **Game Tree:** The algorithm implicitly constructs a game tree where nodes represent game states and edges represent moves.
-   **Terminal States:** The recursion terminates when a game-ending state (win, loss, draw) is reached, or a predefined `depth` limit is hit.

#### 3.2.2 Heuristic Values (Evaluation Function)

At terminal nodes or at the maximum search depth, a static evaluation function assigns a numerical score to the board state from the AI's perspective (Maximizing Player 'O').

-   **AI Wins ('O'):** Returns a base score of `+100`. To ensure the AI chooses the FASTEST win, the score is adjusted by depth: `(100 - depth)`.
-   **Human Wins ('X'):** Returns a base score of `-100`. To ensure the AI chooses the SLOWEST loss, the score is adjusted by depth: `(-100 + depth)`.
-   **Draw:** Returns `0`.
-   **Non-terminal states within depth limit:** For a simple Tic-Tac-Toe, these typically propagate values from their children. A more complex heuristic might evaluate potential winning lines, but for this project, simple win/loss/draw at terminal nodes and propagation will suffice.

#### 3.2.3 Depth Optimization

To prevent excessive computation in deeper game trees (though less critical for Tic-Tac-Toe), or to ensure predictable response times:

-   The Minimax search will be limited to a specific `depth`. For Tic-Tac-Toe, a full search to terminal nodes is feasible and desirable. If the game were more complex, a `depth` parameter would be passed to the recursive function, decrementing with each level, and the heuristic would be applied when `depth == 0`.

#### 3.2.4 Alpha-Beta Pruning

This optimization significantly reduces the number of nodes that need to be evaluated in the Minimax search tree without affecting the final decision.

-   **Alpha (α):** Represents the best (highest) score that the maximizing player ('O') can guarantee so far at any point along the current path. Initialized to negative infinity.
-   **Beta (β):** Represents the best (lowest) score that the minimizing player ('X') can guarantee so far at any point along the current path. Initialized to positive infinity.
-   **Pruning Logic:**
    -   During the maximizing player's turn: If `current_node_score >= beta`, then the minimizer would have already chosen a different path that yields a score of `beta` or less. Thus, this branch can be pruned.
    -   During the minimizing player's turn: If `current_node_score <= alpha`, then the maximizer would have already chosen a different path that yields a score of `alpha` or more. Thus, this branch can be pruned.
-   **Effectiveness:** Alpha-Beta pruning is most effective when the best moves are evaluated early in the search, potentially achieved through move ordering.

## 4. Technical Architecture

The application will follow a component-based architecture, typically found in React applications.

### 4.1 Interaction Flow

1.  **UI Event (Human Move):** The user clicks on an empty cell in the UI.
2.  **State Update:** The UI component (e.g., `Board` or `Game`) updates the 1D array board state.
3.  **Game Logic Check:** After the human's move, the game logic (e.g., `checkWinner`, `isDraw`) is invoked to determine if the game has ended.
4.  **AI Turn (if game continues):**
    *   If the game has not ended, it becomes the AI's turn.
    *   The current 1D array board state is passed to the Minimax function.
    *   **Minimax Function:**
        *   Receives the current `board` array, `player` (AI or Human), and potentially `depth`, `alpha`, `beta`.
        *   It recursively explores all possible subsequent moves by creating temporary board states (copies of the original board) for each potential move.
        *   For each potential move, it calls itself, alternating the `player` role (maximizer/minimizer).
        *   It uses the heuristic function to evaluate terminal or depth-limited states.
        *   Alpha-beta pruning is applied to cut off irrelevant branches.
        *   Returns the optimal move (index of the cell) and its corresponding score.
5.  **AI Move Execution:** The optimal move (cell index) returned by Minimax is applied to the main `board` array.
6.  **UI Update:** The UI re-renders to reflect the AI's move and the new board state.
7.  **Game Logic Check (AI Move):** The game logic is re-invoked to check for a winner or draw after the AI's move.
8.  **Status Update:** The game status (e.g., "Your Turn: X", "Bot Thinking...", "Winner: O!") is updated and displayed in the UI.

### 4.2 Data Flow (1D Array and UI)

-   **Board State (1D Array):** The single source of truth for the game board will be a JavaScript array (e.g., `Array(9).fill(null)`). This array will be managed by a central game state (e.g., React `useState` or `useReducer`).
-   **Minimax Input:** The Minimax algorithm will receive a *copy* of this 1D array to perform its calculations without mutating the actual game state.
-   **UI Rendering:** The React components will map this 1D array to a 3x3 grid for display. For example, `board[0]` corresponds to the top-left cell, `board[1]` to the top-middle, and so on.
    *   Each cell component will receive its `index` and `value` (X, O, or null) as props.
    *   When a user clicks a cell, the cell's `index` is passed up to the parent `Board` or `Game` component, which then triggers the state update.

## 5. UI/UX Design

The application will adhere to the following design system and layout specifications:

### 5.1 Design System

#### Color Palette
-   **Primary (Accent):** `#4F46E5` (Indigo 600)
-   **Secondary (Hover/Active):** `#6366F1` (Indigo 500)
-   **Background:** `#F3F4F6` (Gray 100)
-   **Surface (Cards/Game Board):** `#FFFFFF` (White)
-   **Text Primary:** `#1F2937` (Gray 900)
-   **Text Secondary:** `#6B7280` (Gray 500)
-   **Success (Winner):** `#10B981` (Emerald 500)
-   **Warning (Thinking):** `#F59E0B` (Amber 500)
-   **Error (Game Over/Draw):** `#EF4444` (Red 500)

#### Typography
-   **Font Family:** `Inter`, `sans-serif` (Link from Google Fonts or use system-default sans-serif)
-   **Headings (Game Title, Status):** `font-extrabold`, `text-4xl` (mobile), `text-5xl` (desktop)
-   **Subheadings (Player Turn):** `font-semibold`, `text-lg` (mobile), `text-xl` (desktop)
-   **Body Text (Buttons, Cell Content):** `font-medium`, `text-base` (mobile), `text-lg` (desktop)

#### Spacing (Tailwind CSS based, multiples of 4px)
-   `sm`: 8px (`p-2`, `m-2`)
-   `md`: 16px (`p-4`, `m-4`)
-   `lg`: 24px (`p-6`, `m-6`)
-   `xl`: 32px (`p-8`, `m-8`)

#### Component Styles
-   **Buttons:** Rounded corners (`rounded-md`), slight shadow on hover (`hover:shadow-lg`), `bg-indigo-600`, `text-white`, `font-bold`, `transition duration-300 ease-in-out`.
-   **Cards/Containers:** `bg-white`, `rounded-lg`, `shadow-md` (for game board), `shadow-xl` (for main container).
-   **Game Board Cells:** `border`, `border-gray-300`, `flex items-center justify-center`, `text-6xl md:text-7xl font-bold text-gray-900`.

### 5.2 Wireframing & Layout (Responsive)

The application will feature a single, vertically stacked layout, centered on the screen.

#### Base Container
-   `min-h-screen bg-gray-100 flex items-center justify-center p-4`
-   Inner card: `max-w-md md:max-w-lg w-full bg-white rounded-lg shadow-xl p-6 md:p-8`

#### Mobile Layout (e.g., < 768px)
```
+---------------------------------+
|          TIC-TAC-TOE            |
|          (Heading 1)            |
+---------------------------------+
|        Game Status Area         |
|    (e.g., "Your Turn: X")       |
+---------------------------------+
|                                 |
|       +---+---+---+             |
|       | 1 | 2 | 3 |             |
|       +---+---+---+             |
|       | 4 | 5 | 6 |             |
|       +---+---+---+             |
|       | 7 | 8 | 9 |             |
|       +---+---+---+             |
|         Game Board              |
|                                 |
+---------------------------------+
|          Reset Game             |
|           (Button)              |
+---------------------------------+
```
-   **Game Title:** `text-center mb-6`
-   **Status Area:** `text-center mb-8 p-4 bg-white rounded-lg shadow-sm`
-   **Game Board:** `grid grid-cols-3 gap-2 w-full aspect-square bg-gray-200 rounded-lg shadow-md p-2 mb-8`
-   **Reset Button:** `w-full` (full width within container)

#### Desktop Layout (e.g., >= 768px)
```
+-------------------------------------------------+
|               TIC-TAC-TOE                       |
|                (Heading 1)                      |
+-------------------------------------------------+
|             Game Status Area                    |
|         (e.g., "Your Turn: X")                  |
+-------------------------------------------------+
|                                                 |
|           +-----+-----+-----+                   |
|           |  1  |  2  |  3  |                   |
|           +-----+-----+-----+                   |
|           |  4  |  5  |  6  |                   |
|           +-----+-----+-----+                   |
|           |  7  |  8  |  9  |                   |
|           +-----+-----+-----+                   |
|             Game Board                          |
|                                                 |
+-------------------------------------------------+
|                 Reset Game                      |
|                  (Button)                       |
+-------------------------------------------------+
```
-   Larger `max-w-lg` for container.
-   Increased font sizes (`md:text-5xl`, `md:text-xl`) and padding/margins (`md:p-8`).
-   Game board cells larger: `md:text-7xl`.
-   Reset button can be `md:w-auto` or `md:px-8 py-4` for larger padding.

### 5.3 Game Status Indicators

All status indicators will use a `div` element with common styling:
`p-4 text-center rounded-lg shadow-sm text-lg md:text-xl font-semibold`

-   **"Your Turn: X/O"**
    -   Text: `text-gray-900`
    -   Background: `bg-white`
    -   Tailwind: `bg-white text-gray-900`

-   **"Bot Thinking..."**
    -   Text: `text-amber-700`
    -   Background: `bg-amber-100`
    -   *Optional:* A subtle pulsing animation or spinner could be added.
    -   Tailwind: `bg-amber-100 text-amber-700`

-   **"Winner: X/O!"**
    -   Text: `text-emerald-700`
    -   Background: `bg-emerald-100`
    -   Tailwind: `bg-emerald-100 text-emerald-700`

-   **"It's a Draw!"**
    -   Text: `text-red-700`
    -   Background: `bg-red-100`
    -   Tailwind: `bg-red-100 text-red-700`

### 5.4 Cell Highlights (Winning State)

When a win is detected, apply the following Tailwind classes to the winning 3 cells to highlight the winning line:
-   **Classes:** `bg-emerald-100 border-emerald-500 text-emerald-700 animate-pulse`

### 5.5 Reset Game Button

-   **Text:** "Reset Game"
-   **Behavior:** 
    -   Clear the 1D board array to all `null`.
    -   Remove all winning highlight CSS classes from cells.
    -   Reset the Game Status indicator to "Your Turn: X".
    -   Reset the internal 'current player' to 'X'.
-   **Appearance:**
    -   `w-full md:w-auto` (full width on mobile, auto-width on desktop for centering/less sprawl)
    -   `px-6 py-3 md:px-8 md:py-4`
    -   `bg-indigo-600`
    -   `hover:bg-indigo-700` (darker shade on hover)
    -   `text-white`
    -   `font-bold`
    -   `rounded-md`
    -   `shadow-lg` (subtle lift)
    -   `transition duration-300 ease-in-out` (smooth hover effect)
    -   Tailwind: `w-full md:w-auto px-6 py-3 md:px-8 md:py-4 bg-indigo-600 hover:bg-indigo-700 text-white font-bold rounded-md shadow-lg transition duration-300 ease-in-out focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-opacity-75`

### 5.5 CSS Concepts (Tailwind Example Snippet)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Tic-Tac-Toe</title>
    <link
      href="https://unpkg.com/tailwindcss@^2/dist/tailwind.min.css"
      rel="stylesheet"
    />
    <link
      href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap"
      rel="stylesheet"
    />
    <style>
      body {
        font-family: 'Inter', sans-serif;
      }
      .game-cell {
        min-width: 80px; /* Ensure a minimum size for cells on smaller screens */
        min-height: 80px;
      }
      @media (min-width: 768px) {
        .game-cell {
          min-width: 100px;
          min-height: 100px;
        }
      }
    </style>
  </head>
  <body class="bg-gray-100">
    <div
      class="min-h-screen bg-gray-100 flex items-center justify-center p-4 md:p-8"
    >
      <div
        class="max-w-md md:max-w-lg w-full bg-white rounded-lg shadow-xl p-6 md:p-8"
      >
        <!-- Game Title -->
        <h1
          class="text-4xl md:text-5xl font-extrabold text-gray-900 text-center mb-6 md:mb-8"
        >
          TIC-TAC-TOE
        >

        <!-- Game Status -->
        <div
          id="game-status"
          class="p-4 mb-8 text-center rounded-lg shadow-sm text-lg md:text-xl font-semibold bg-white text-gray-900"
        >
          Your Turn: X
        </div>

        <!-- Game Board -->
        <div
          id="game-board"
          class="grid grid-cols-3 gap-2 w-full aspect-square bg-gray-200 rounded-lg shadow-md p-2 mb-8"
        >
          <!-- Example Cell -->
          <div
            class="game-cell border border-gray-300 flex items-center justify-center text-6xl md:text-7xl font-bold text-gray-900 bg-white rounded-md cursor-pointer hover:bg-gray-50 transition duration-150 ease-in-out"
          >
            X
          </div>
          <div
            class="game-cell border border-gray-300 flex items-center justify-center text-6xl md:text-7xl font-bold text-gray-900 bg-white rounded-md cursor-pointer hover:bg-gray-50 transition duration-150 ease-in-out"
          >
            O
          </div>
          <div
            class="game-cell border border-gray-300 flex items-center justify-center text-6xl md:text-7xl font-bold text-gray-900 bg-white rounded-md cursor-pointer hover:bg-gray-50 transition duration-150 ease-in-out"
          ></div>
          <div
            class="game-cell border border-gray-300 flex items-center justify-center text-6xl md:text-7xl font-bold text-gray-900 bg-white rounded-md cursor-pointer hover:bg-gray-50 transition duration-150 ease-in-out"
          ></div>
          <div
            class="game-cell border border-gray-300 flex items-center justify-center text-6xl md:text-7xl font-bold text-gray-900 bg-white rounded-md cursor-pointer hover:bg-gray-50 transition duration-150 ease-in-out"
          ></div>
          <div
            class="game-cell border border-gray-300 flex items-center justify-center text-6xl md:text-7xl font-bold text-gray-900 bg-white rounded-md cursor-pointer hover:bg-gray-50 transition duration-150 ease-in-out"
          ></div>
          <div
            class="game-cell border border-gray-300 flex items-center justify-center text-6xl md:text-7xl font-bold text-gray-900 bg-white rounded-md cursor-pointer hover:bg-gray-50 transition duration-150 ease-in-out"
          ></div>
          <div
            class="game-cell border border-gray-300 flex items-center justify-center text-6xl md:text-7xl font-bold text-gray-900 bg-white rounded-md cursor-pointer hover:bg-gray-50 transition duration-150 ease-in-out"
          ></div>
          <div
            class="game-cell border border-gray-300 flex items-center justify-center text-6xl md:text-7xl font-bold text-gray-900 bg-white rounded-md cursor-pointer hover:bg-gray-50 transition duration-150 ease-in-out"
          ></div>
        </div>

        <!-- Reset Game Button -->
        <button
          id="reset-button"
          class="w-full md:w-auto px-6 py-3 md:px-8 md:py-4 bg-indigo-600 hover:bg-indigo-700 text-white font-bold rounded-md shadow-lg transition duration-300 ease-in-out focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-opacity-75"
        >
          Reset Game
        </button>
      </div>
    </div>
  </body>
</html>
```

## 6. Component Breakdown (React)

-   **`App.js` (Root Component):** Manages global state (e.g., current player, game status, board state) and orchestrates the game flow. Renders `Game` component.
-   **`Game.js`:** Contains the main game logic, including handling player moves, AI moves (calling Minimax), checking for wins/draws, and resetting the game. Renders `Board`, `GameStatus`, and `ResetButton`.
-   **`Board.js`:** Responsible for rendering the 3x3 Tic-Tac-Toe grid. Receives the `board` array and a `handleCellClick` function as props. Maps the 1D array to `Cell` components.
-   **`Cell.js`:** Represents a single cell on the board. Receives its `value` (X, O, or null) and `onClick` handler. Renders the player's mark or an empty clickable area.
-   **`GameStatus.js`:** Displays the current game status (e.g., "Your Turn: X", "Bot Thinking...", "Winner: O!", "It's a Draw!"). Receives `statusMessage` and `statusType` (for dynamic styling) as props.
-   **`ResetButton.js`:** A simple button to reset the game. Receives an `onClick` handler as a prop.

## 7. Task List

1.  **Project Setup:**
    *   Initialize a new React project using Vite.
    *   Configure Tailwind CSS.
    *   Add `Inter` font via Google Fonts.
2.  **Core Game Logic (Non-UI):**
    *   Implement the 1D array board state management.
    *   Develop `checkWinner(board)` function.
    *   Develop `isDraw(board)` function.
    *   Implement `getAvailableMoves(board)` function.
3.  **Minimax Algorithm Implementation:**
    *   Create `minimax(board, player, isMaximizingPlayer)` function.
    *   Integrate heuristic evaluation for terminal states.
    *   Implement Alpha-Beta Pruning within the Minimax function.
    *   Ensure the function returns the optimal move (index) for the AI.
4.  **React Components - Basic Structure:**
    *   Create `App.js`, `Game.js`, `Board.js`, `Cell.js`, `GameStatus.js`, `ResetButton.js` as outlined in component breakdown.
5.  **UI Implementation & Styling:**
    *   Apply Tailwind CSS classes to match the design system (color palette, typography, spacing).
    *   Implement responsive layouts for mobile and desktop.
    *   Style buttons, cards, and game cells according to specifications.
    *   Ensure dynamic styling for game status indicators.
6.  **Integrate Game Logic with UI:**
    *   Pass board state and handlers down to `Board` and `Cell` components.
    *   Trigger AI move after human move (e.g., using `useEffect` or `setTimeout` for a slight delay).
    *   Update `GameStatus` based on game progression.
    *   Implement reset functionality.
7.  **Refinement:**
    *   Add optional "Bot Thinking..." animation/spinner.
    *   Ensure smooth transitions and hover effects.
    *   Basic error handling (e.g., preventing clicks on occupied cells).
    *   Accessibility considerations.
8.  **Testing:**
    *   Test game win/loss/draw conditions.
    *   Verify AI plays optimally.
    *   Test responsiveness across different screen sizes.