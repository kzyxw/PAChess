# PAChess ♟️

A feature-rich, object-oriented desktop Chess application built in **Java** utilizing **JavaFX** for its graphic user interface. Designed with modular architecture and rigorous design patterns, PAChess features real-time move validation, an interactive game editor, a movement learning helper, and dynamic speech-synthesis move announcements.

## 👥 Project Context & Contributions
This project was developed as a team assignment for the **Advanced Programming** course at **ISEC**.

---

## 🏗️ Core Architecture & Design Patterns

The system is designed around the **Model-View-Controller (MVC)** architectural paradigm, maintaining a clean separation of concerns between game logic, board state representation, and JavaFX view states:

*   **Facade Pattern (`ChessGameManager`)**: Serves as the single point of entry for the user interface, abstracting complex board validations, turn checks, pawn promotions, and serialization operations behind a simplified API.
*   **Observer Pattern (`PropertyChangeSupport`)**: Enables decoupled, asynchronous events. The model triggers property changes (e.g., board state updates, check notifications, promotions) that are caught by observers (the JavaFX views) to update the GUI automatically.
*   **Memento Pattern (`IMemento`, `ChessGameMemento`, `Caretaker`)**: Powers the transaction-safe Undo/Redo engine. It captures the internal state of the board within an encapsulated private inner memento class and processes state transitions using dual `ArrayDeque` stacks.
*   **Factory Pattern (`PieceFactory`)**: Encapsulates the instantiation logic of chess pieces. It generates concrete objects (`Pawn`, `Knight`, `Bishop`, `Rook`, `Queen`, `King`) dynamically using either specialized `PieceType` enums or compact string notation (e.g., `"ra8"` for a Black Rook on `a8`).
*   **Singleton Pattern (`ModelLog`)**: Ensures a centralized, globally accessible logging queue for debugging and auditing gameplay history.
*   **Polymorphism & Inheritance (`Piece` base class)**: Encapsulates shared properties (position, color, move limits) and utility calculations (sliding movement ranges) in an abstract class. Each specialized chess piece overrides `getPossibleMoves()` to implement its unique movement constraints.

---

## 🚀 Key Technical Features

1.  **Strict Rule Engine**: Fully validates legal chess moves including turn validation, checkmate/stalemate detection, castling (checking movement history and attacked intermediate squares), en passant captures, and pawn promotion.
2.  **Checkmate/Stalemate Solver**: Implements multi-stage algorithms that identify checks, check if the king is trapped, and check if checking lines can be blocked or attackers captured.
3.  **Auditory Move Announcer**: Features an interactive, queue-based voice narrator. The engine splits moves into speech tokens and recursively plays their respective MP3 voice clips (`playSequenceRecursive`), ensuring gapless audio transitions using event-driven `MediaPlayer` callbacks.
4.  **Board Editor Mode**: Empowers players to customize chess configurations. Users can toggle the editor, clear the board, select piece type and color, and paint pieces directly onto squares while enforcing king-count integrity.
5.  **Learning Assistant**: Highlights valid destination squares in red when a piece is clicked, helping novice players learn legal chess trajectories.
6.  **Dual Persistence Modes**:
    *   *Binary Serialization*: Uses Java's object serialization to save/load complete active game states, including the caretaker's undo/redo history, into `.dat` files.
    *   *Text Import/Export*: Offers import and export functionality utilizing a lightweight string representation format for easy board state replication.

---

## 🛠️ Tech Stack & Dependencies

*   **Language**: Java 17+ (utilizing modern syntax features like switch expressions and pattern matching).
*   **UI Framework**: JavaFX (Media, Controls, Graphics).
*   **Asset Management**: Custom caching managers (`ImageManager`, `SoundManager`) with in-memory caching using Java `HashMap`.
*   **Build/IDE**: IntelliJ IDEA (configured via `.iml` and `.idea`).

---

## 📥 Getting Started

### Prerequisites
*   **Java Development Kit (JDK) 17** or higher.
*   **JavaFX SDK** (configured in your IDE or build system).

### Running the Application
1.  Clone the repository.
2.  Open the project in IntelliJ IDEA or your preferred Java IDE.
3.  Configure the JavaFX library path in your SDK/libraries settings.
4.  Compile and run [ChessMain.java](file:///pt/isec/pa/chess/ChessMain.java).
