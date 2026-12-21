# The 4 Row Game

A fast-paced, two-player web game where you roll a virtual die, claim matching cells on a 4×4 grid, steal your opponent's spots, and race to get 4 in a row.

Built as a single, self-contained HTML file (`dice_grid_game.html`) designed to run smoothly as a standalone website on desktop, iPad, and iPhone with zero scrolling required.

---

## 🎮 How to Play

1. **Setup:** The 4×4 grid is randomly populated with numbers from `1` to `N-2` (where `N` is the number of sides on the die—default is **6**).
2. **Roll:** On your turn, press **Spacebar** or click **Roll Dice**.
3. **Act on Your Roll:**
   * **Standard (`1` to `N-2`):** Claim any unclaimed cell showing that number.
   * **Wild (`N-1`):** Claim *any* unclaimed cell on the board.
   * **Steal (`N`):** Switch any opponent-owned cell to your color.
4. **No Valid Moves:** If no matching/stealable cells are available, your turn is automatically skipped after a brief pause.
5. **Win:** The first player to claim **4 in a row** (horizontally, vertically, or diagonally) wins!

---

## ✨ Features

* **Customizable Die Size (`N`):** Click the die *before the first roll of a game* to choose between a **6**, **9**, **12**, or **18**-sided die. (Dice with 9 or fewer sides render classic 3×3 pips; 12 and 18 render clean numeric faces.)
* **Player Customization:** Click either player's scoreboard tile to edit their **display name** and pick their **color theme** (**Blue**, **Green**, **Pink**, **Purple**, or **Rainbow**).
* **Responsive, No-Scroll Layout:** Locked to `100dvh` with a fluid 4×4 grid so it fits neatly on mobile, tablet, and desktop viewports without scrolling.
* **Fullscreen Mode:** Built-in fullscreen toggle button in the header.
* **Polish & Feedback:** Tumbling die animation, pulsing selectable/stealable highlights, winning line glow, canvas confetti celebration, scoreboard tracking, and a floating **Rules** overlay.

---

## 🚀 Deployment

Because everything (HTML, CSS, and JavaScript) lives in one file, deploying it to your own domain is straightforward:

1. Rename `dice_grid_game.html` to `index.html`.
2. Upload it to your web host or static site provider (GitHub Pages, Netlify, Vercel, Cloudflare Pages, etc.).
3. Open your domain in any browser—no build step, backend, or package manager required.

> **Note:** The app loads **Tailwind CSS** and the **Inter** font from CDNs, so an active internet connection is recommended for full styling.

---

## ⌨️ Controls

| Action | Input |
| :--- | :--- |
| Roll Dice / Play Again | Click **Roll Dice** or press `Space` |
| Change Die Sides (`6`, `9`, `12`, `18`) | Click the **die face** before the first roll |
| Change Player Name / Color | Click the **Player 1** or **Player 2** scoreboard tile |
| View Rules | Click **Rules** in the header |
| Toggle Full Screen | Click the **fullscreen icon** in the header |
| Restart Match | Click **New** in the header |