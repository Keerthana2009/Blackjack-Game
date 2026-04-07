Blackjack Game (Python)

Overview
This is a command-line Blackjack game built using Python.
The player competes against a computer (dealer) following standard Blackjack rules.

Features
* Random card dealing using Python's `random` module
* Player vs Computer gameplay
* Automatic dealer logic (draws until score reaches 17)
* Blackjack detection (Ace + 10 = instant win)
* Ace value adjustment (11 → 1 to avoid bust)
* Replay option to play multiple rounds
* Clean and structured game flow using functions

Concepts Used
* Functions (`def`)
* Lists (to store cards)
* Loops (`while`, `for`)
* Conditional statements (`if-elif-else`)
* Random module (`random.choice`)
* Game logic and state handling

How the Game Works
1. Both player and computer receive 2 cards
2. Player can:
   * Type 'y' → draw another card
   * Type 'n' → pass
3. Computer automatically draws cards until its score is at least 17
4. Scores are calculated:
   * Blackjack (21 with 2 cards) is treated as special
   * Ace (11) is converted to 1 if score exceeds 21
5. Final result is displayed:
   * Win 😎
   * Lose 😭
   * Draw

How to Run
1. Make sure Python is installed
2. Run the script:
python blackjack.py
3. Follow on-screen instructions

Author
KEERTHANA
   
Note
This project was built as part of learning Python and improving problem-solving and game logic skills.
