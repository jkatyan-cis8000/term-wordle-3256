# ARCHITECTURE.md

Written by team-lead before spawning teammates. This is the shared blueprint —
teammates read it to understand what they are building and how their module fits.
Update it when the structure changes; do not let it drift from the actual code.

## Module Structure

- wordle/__init__.py: Package initialization, exports Game, WordList
- wordle/word_list.py: WordList class - loads valid 5-letter words from a file
- wordle/game.py: Game class - manages game state, turn tracking, guess validation
- wordle/ui.py: TerminalUI class - renders board, handles input, displays feedback
- wordle/main.py: Entry point - creates game instance and runs the game loop

## Interfaces

### word_list.py
- WordList class with:
  - load_words(filepath: str) -> list[str] - loads valid words from file
  - is_valid_word(word: str) -> bool - checks if word is in dictionary
  - sample_daily_word() -> str - returns a random 5-letter word for daily play

### game.py
- Game class with:
  - __init__(solution: str, max_attempts: int = 6) -> None
  - make_guess(guess: str) -> list[str] - returns list of feedback codes ('G', 'Y', 'X')
  - is_game_over() -> bool - checks if game ended
  - is_won() -> bool - checks if player won
  - get_attempts_remaining() -> int - returns remaining attempts
  - reveal_solution() -> str - returns the solution

### ui.py
- TerminalUI class with:
  - display_board(guesses: list[str], feedbacks: list[list[str]]) -> None
  - get_user_input(prompt: str) -> str - reads player input from stdin
  - display_message(message: str) -> None - prints a message
  - clear_screen() -> None - clears terminal
  - display_game_result(won: bool, solution: str) -> None

### main.py
- Entry point that:
  - Loads word list
  - Selects daily word
  - Creates Game instance
  - Runs game loop via TerminalUI

## Shared Data Structures

### Feedback Codes
Each letter in a guess receives one of three feedback codes:
- 'G' (Green): Correct letter in correct position
- 'Y' (Yellow): Correct letter in wrong position
- 'X' (Grey): Invalid letter (not in solution)

Example: For solution "APPLE" and guess "ALERT":
- Position 0: 'A' -> 'G' (correct position)
- Position 1: 'L' -> 'X' (not in word)
- Position 2: 'E' -> 'X' (not in word)
- Position 3: 'R' -> 'X' (not in word)
- Position 4: 'T' -> 'X' (not in word)
Result: ['G', 'X', 'X', 'X', 'X']

### Game State
- guesses: list[str] - list of all guesses made
- feedbacks: list[list[str]] - list of feedback lists for each guess
- attempts_remaining: int - number of attempts left

## External Dependencies

- Standard library only (no external packages required)
- Uses Python 3.6+ features
