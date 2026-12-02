# Move history and undo: implementation plan

## Outcome and scope

Today a game leaves no trace: once a move is made, nobody can see what
happened or take it back. This plan adds a record of the game and a way
to step back through it:

1. **Move list.** The page shows every move of the game so far, numbered,
   in a standard notation, next to the board. The list grows as the game
   goes on and starts empty in a new game.
2. **Undo.** An "Undo" button takes back the last move and restores the
   position exactly as it was, whose turn it is included.
3. **Redo.** After an undo, a "Redo" button replays the move that was
   taken back. Making a different move instead discards the moves that
   could have been redone.
4. **Review a past position.** Clicking a move in the list shows the board
   as it was right after that move, without changing the game. A clear
   way back returns to the current position.

Out of scope: saving or loading games, a computer opponent, timers, online
play, and any build step or dependency. This plan does not depend on the
full rules plan (`plans/full-rules.md`), but it must keep working when
kings and multi-jump captures arrive.

## Where things stand

- `src/engine.js` holds every rule as pure functions over a `{ board, turn }`
  state. `applyMove(state, move)` returns a new state and never changes the
  one it is given, so earlier states can simply be kept.
- `src/ui.js` keeps the current state in a variable, draws it, and turns
  clicks into engine calls. It holds no rules.
- `tests/engine.test.js` covers the engine with Node's built-in test runner
  (`node --test tests/`). `tests/board.js` builds states from a picture of
  the board.
- The game runs by opening `index.html` as a file, with plain `<script>`
  tags and no modules.

## Questions to settle first

These choices change what the page and the engine do. Each must be decided
before the work that depends on it:

- **Which notation does the move list use?** Standard checkers notation
  numbers the 32 dark squares 1 to 32 and writes `11-15` for a step and
  `15x24` for a capture. Is that the notation, or a simpler one such as
  board coordinates?
- **How far back can a player undo?** All the way to the opening position,
  or only the last move? Can a player undo the opponent's move as well as
  their own?
- **Is undo allowed once the game is over?** Once there is a winner, may a
  player still take moves back, or is the finished game final?
- **What happens when a move is made while reviewing a past position?**
  Is the board read-only while reviewing, or does making a move there
  discard every later move and continue the game from that position?
- **Where does the history live?** In the page only, or in the engine as a
  pure function that turns a list of moves into a state, so tests can
  replay whole games?

## Constraints

- All rules stay in `src/engine.js`, as pure functions with no DOM access.
  The UI must not re-implement any rule, including how a move is written
  in the notation.
- Every engine change comes with tests in `tests/engine.test.js`, using
  `boardFrom` for positions.
- No dependencies, no package manager, and no build step.
  `node --test tests/` must keep passing, and the game must keep working
  when `index.html` is opened as a file, with no server.
- UI changes are checked by hand in a browser. Keep them small and describe
  in the handoff how to see each one.

## Done when

- Every move of a game appears in the move list in the decided notation.
- Undo and redo restore positions exactly, as the decided rules allow, and
  the buttons are disabled when there is nothing to undo or redo.
- Clicking a move shows that position without changing the game, and the
  page makes clear when it shows a past position.
- `node --test tests/` covers the notation of steps and captures, undo and
  redo, and replaying a list of moves.
- `README.md` describes the move list, undo, redo, and reviewing a past
  position.
