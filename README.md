🎮 Pentris

Pentris is a modern Android take on the classic block-stacking puzzle, where the traditional Tetrominoes (4-square blocks) are replaced by Pentominoes (5-square blocks). This simple change dramatically increases the complexity and strategic depth, offering a fresh challenge for puzzle game enthusiasts.

https://github.com/smartfon2021/Pentris
✨ Key Features

    Pentomino Pieces: Over 12 unique 5-block shapes provide a fresh, more challenging puzzle experience compared to classic Tetris.

    MVP Architecture: Built with a clean Model-View-Presenter pattern, ensuring the code is well-organized, maintainable, and easy to understand.

    Core Gameplay: Includes essential features like piece rotation, side-to-side movement, and fast-dropping, all recreated in a modern Android environment.

    Score Tracking & Game States: Keeps track of your score and manages the full game lifecycle, including active play, pause, and game-over states.

    Full Android Integration: Designed as a native Android application using AppCompatActivity and a custom View for the game board, providing a smooth mobile experience.

🧩 Gameplay

The goal is to arrange the falling pentomino pieces to form complete horizontal lines. When a line is completed, it is cleared from the board, and the player scores points. As pieces consist of five blocks each, navigating and planning their placement on a 10x15 grid becomes a true test of foresight and spatial reasoning.
📱 Getting Started

To get a copy of the project up and running on your local machine for development and testing purposes, follow these simple steps.
Prerequisites

    Android Studio (latest version recommended)

    Android SDK with minimum API level 28 (Android 9.0)

    Java Development Kit (JDK) 8 or higher

Installation & Building

    Clone the repository:
    bash

    git clone https://github.com/smartfon2021/Pentris.git

    Open in Android Studio: Launch Android Studio and select "Open an Existing Project", then navigate to the cloned Pentris directory.

    Sync the project: Android Studio will automatically sync the Gradle files. If prompted, allow it to download any necessary dependencies.

    Build the APK: Navigate to Build -> Build Bundle(s) / APK(s) -> Build APK(s). Once the build is complete, you can find the generated APK in app/build/outputs/apk/debug/.

    Run on a device/emulator: Connect your Android device (with USB debugging enabled) or start an emulator from the AVD Manager, then click the "Run" button (green triangle) in Android Studio.

🎮 Controls

The game features a simple on-screen control panel for easy touch-based play:

    Arrow Keys (Up, Down, Left, Right): Rotate or move the active piece.

    Fire Button: Instantly drops the falling piece to the bottom (sometimes called a "hard drop").

    Play/Pause Button: Starts a new game or pauses the current session.

🛠️ Project Structure

The project follows a standard Android architecture with a clear separation of concerns:

    presenter/: Contains the GamePresenter which mediates between the model and the view.

    models/: Includes the game logic, the TetrisGameModel, and all data structures.

    views/: Holds the GameFrame (a custom View for drawing the game board) and the main activity.

🚀 Future Improvements

As this project is currently in its initial stages, here are a few ideas for future development:

    Enhanced Visuals: Implement more colorful graphics, animations, and themed skins.

    Additional Game Modes: Add a "Marathon" mode with increasing speed, or a "Puzzle" mode with specific piece-clearing challenges.

    High Scores: Implement a local or cloud-based leaderboard to track top scores.

    Sound & Music: Integrate sound effects for piece movement, line clears, and background music.

    Accessibility Options: Add features like larger buttons, high-contrast modes, and customizable controls.

📄 License

This project is for educational and portfolio purposes. Please contact the repository owner for specific licensing inquiries.
🙏 Acknowledgments

    Inspired by the classic game Tetris®.

    The concept of Pentominoes adds a creative and challenging twist to the classic formula.

Enjoy playing Pentris and see how many lines you can clear with the larger, more complex pentomino pieces! If you have any questions or feedback, feel free to open an issue on the GitHub repository.
