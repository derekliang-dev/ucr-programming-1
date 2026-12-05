# Programming I (UCR) — Java Exercises & Projects

A collection of Java console exercises and mini-projects developed for the **Programming I (Programación I)** course at the **University of Costa Rica (UCR)**. The repository covers foundational object-oriented programming (OOP), arrays and 2D matrices, recursion and backtracking, custom linked data structures, and interactive CLI menus.

## Featured Projects

### 1. Outfit Selector (`Selector de outfits`)
The largest and most detailed application in the repository (6 classes). It provides an interactive console menu to build daily outfits from shirts, pants, and shoes, inspect individual garment attributes, and manage garment availability through a multi-cycle cooldown system. Shoes also track cumulative wear and become unusable once durability reaches 100%.

### 2. Chess Move Visualizer (`Matrices/Ajedrez`)
A modular object-oriented program (8 classes) built around an 8×8 board matrix. It generates one of three randomized board layouts and computes valid moves for individual pieces: Rook (`Torre`), Bishop (`Alfil`), Queen (`Dama`), King (`Rey`), and Pawn (`Peon`); handling board boundaries and piece collisions (Knight movement is reserved as a future addition).

### 3. Math Quiz System (`Cuestionario`)
A multi-student console quiz engine (4 classes) that dynamically generates arithmetic questions (addition, subtraction, multiplication, and exact integer division via divisor calculation) with multiple-choice answers. It validates user input, grades each student automatically, displays per-student results, and computes the overall class average.

## Repository Structure

| Folder | Main Entry | Key Concepts | Description |
| :--- | :--- | :--- | :--- |
| `Bichos` | `Main.java` | OOP, Arrays, Switch Expressions | Simulates crossing two populations of bugs (`Bicho`) with inherited attributes (length, color, shape). |
| `Cuestionario` | `Main.java` | OOP, Arrays, Randomization | Multi-student arithmetic quiz generator with automatic grading and class average reporting. |
| `Laberinto` | `Main.java` | Recursion, Backtracking, 2D Matrices | Finds the shortest path (`W`/`A`/`S`/`D`) from start (`I`) to exit (`S`) across 4 selectable maze maps (`A`–`D`). |
| `Lista_Doble` | `Main.java` | Doubly Linked List, Sorting | YouTube channel subscription manager supporting add, list, delete, and descending sort by subscribers. |
| `Matrices/Ajedrez` | `Main.java` | OOP, 2D Matrices, Directional Vectors | 8×8 chessboard move visualizer supporting Rook, Bishop, Queen, King, and Pawn. |
| `Matrices/Gato` | `Main.java` | 2D Matrices, Game Loop | Two-player console Tic-Tac-Toe (`X` vs `O`) with turn validation and win/draw detection. |
| `Selector de outfits` | `Main.java` | OOP, Arrays, State Management | Interactive wardrobe manager with garment details, usage cooldowns, and shoe wear tracking. |
| `Sistema de inventario` | `Main.java` | OOP, Dynamic Array Resizing, Sorting | Console inventory prototype for adding and viewing products sorted by total value (sell/restock options pending). |

## How to Compile and Run

### Prerequisites
- **Java Development Kit (JDK) 14 or higher** (JDK 17+ LTS recommended), as some projects (`Laberinto`, `Bichos`) use Java switch expressions.

### Steps
Every project uses the default package and has a `Main.java` entry point. To run any project, navigate into its directory, compile all `.java` files, and run `Main`:

```bash
cd "Selector de outfits"
javac *.java
java Main
```

For nested projects under `Matrices`:

```bash
cd Matrices/Ajedrez
javac *.java
java Main
```

> **Note:** On PowerShell or Unix shells, wrap directory names containing spaces (such as `"Selector de outfits"` or `"Sistema de inventario"`) in quotes.
