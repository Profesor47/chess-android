<h1 align="center">Chess Master for Android</h1>

<p align="center">
  <b>Two-player chess with complete move validation and a chess clock, written in Java</b>
</p>

<p align="center">
  <img alt="Android" src="https://img.shields.io/badge/Android-API%2021%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/Java-native-ED8B00?logo=openjdk&logoColor=white">
  <img alt="Android Studio" src="https://img.shields.io/badge/Android%20Studio-Ladybug%202024.2.1-3DDC84?logo=androidstudio&logoColor=white">
  <img alt="Gradle" src="https://img.shields.io/badge/Gradle-build-02303A?logo=gradle&logoColor=white">
</p>

<p align="center">
  <img src="docs/screenshots/01_start.png" width="23%" alt="Start screen">
  <img src="docs/screenshots/02_settings.png" width="23%" alt="Timer settings">
  <img src="docs/screenshots/03_game.png" width="23%" alt="Game in progress">
  <img src="docs/screenshots/04_game_over.png" width="23%" alt="Game over">
</p>

---

Chess Master is a native Android application for two players on one device. The game engine is written from scratch in about 1,100 lines of Java and follows the full rules of chess, including the special moves that simple implementations often leave out. Each player has a countdown clock, and the game ends on checkmate, stalemate or when a clock reaches zero.

## Rules implemented

| Rule | Implementation |
|---|---|
| Piece movement | per-piece validation in `MoveValidator`, including blocked paths |
| Legal moves only | a move is rejected if it would leave the player's own king in check |
| Check | announced after every move |
| Checkmate and stalemate | detected by searching for any remaining legal move |
| Castling | kingside and queenside |
| En passant | tracked through the last pawn double move |
| Promotion | pawns reaching the last rank are promoted |
| Time control | 5, 10 or 15 minute presets, or any value from 1 to 30 minutes; a flag fall ends the game |

## Architecture

```
app/src/main/java/com/example/chessgame/
├── StartActivity.java         # splash screen
├── SettingsActivity.java      # time-control selection with input validation
├── MainActivity.java          # board view and touch handling
└── Game/
    ├── ChessBoard.java        # board state, move execution, special moves, end-of-game checks
    ├── MoveValidator.java     # movement rules for each piece type
    ├── GameState.java         # turn and game-over state
    ├── GameStatusManager.java # turn display and the two CountDownTimers
    ├── ChessPiece.java        # piece colour, type and position
    ├── PieceType.java         # KING, QUEEN, ROOK, BISHOP, KNIGHT, PAWN
    └── Move.java              # move record
```

The engine is separated from the Android views, so `ChessBoard` and `MoveValidator` hold no UI code and could be unit-tested or reused for an AI opponent.

## Build and run

1. Open the `chessgamey/` folder in Android Studio (Ladybug 2024.2.1 or later).
2. Let Gradle sync; the project targets SDK 34 and supports Android 5.0 (API 21) and later.
3. Run on an emulator or a connected device.

```bash
cd chessgamey
./gradlew assembleDebug    # APK in app/build/outputs/apk/debug/
```

---

<p align="center"><sub>P M Arjun Krishna · Amrita Vishwa Vidyapeetham</sub></p>
