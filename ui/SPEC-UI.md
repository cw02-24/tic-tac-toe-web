# Tic-Tac-Toe Web App UI Specification

## 1. Design System

### Color Palette
-   **Primary (Accent):** `#4F46E5` (Indigo 600)
-   **Secondary (Hover/Active):** `#6366F1` (Indigo 500)
-   **Background:** `#F3F4F6` (Gray 100)
-   **Surface (Cards/Game Board):** `#FFFFFF` (White)
-   **Text Primary:** `#1F2937` (Gray 900)
-   **Text Secondary:** `#6B7280` (Gray 500)
-   **Success (Winner):** `#10B981` (Emerald 500)
-   **Warning (Thinking):** `#F59E0B` (Amber 500)
-   **Error (Game Over/Draw):** `#EF4444` (Red 500)

### Typography
-   **Font Family:** `Inter`, `sans-serif` (Suggest linking from Google Fonts or using system-default sans-serif)
-   **Headings (Game Title, Status):** `font-extrabold`, `text-4xl` (mobile), `text-5xl` (desktop)
-   **Subheadings (Player Turn):** `font-semibold`, `text-lg` (mobile), `text-xl` (desktop)
-   **Body Text (Buttons, Cell Content):** `font-medium`, `text-base` (mobile), `text-lg` (desktop)

### Spacing (Tailwind CSS based, multiples of 4px)
-   `sm`: 8px (`p-2`, `m-2`)
-   `md`: 16px (`p-4`, `m-4`)
-   `lg`: 24px (`p-6`, `m-6`)
-   `xl`: 32px (`p-8`, `m-8`)

### Component Styles
-   **Buttons:** Rounded corners (`rounded-md`), slight shadow on hover (`hover:shadow-lg`), `bg-indigo-600`, `text-white`, `font-bold`, `transition duration-300 ease-in-out`.
-   **Cards/Containers:** `bg-white`, `rounded-lg`, `shadow-md` (for game board), `shadow-xl` (for main container).
-   **Game Board Cells:** `border`, `border-gray-300`, `flex items-center justify-center`, `text-6xl md:text-7xl font-bold text-gray-900`.

## 2. Wireframing & Layout (Responsive)

The application will feature a single, vertically stacked layout, centered on the screen.

### Base Container
-   `min-h-screen bg-gray-100 flex items-center justify-center p-4`
-   Inner card: `max-w-md md:max-w-lg w-full bg-white rounded-lg shadow-xl p-6 md:p-8`

### Mobile Layout (e.g., < 768px)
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

### Desktop Layout (e.g., >= 768px)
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

## 3. Game Status Indicators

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

## 4. Reset Game Button

-   **Text:** "Reset Game"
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
    -   Tailwind: `w-full md:w-auto px-6 py-3 md:px-8 md:py-4 bg-indigo-600 hover:bg-indigo-700 text-white font-bold rounded-md shadow-lg transition duration-300 ease-in-out`

## 5. CSS Concepts (Tailwind Example Snippet)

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
        </h1>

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
