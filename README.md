# CHESS ASSISTANT (Android)

Standalone offline chess-position analyzer. It does not connect to Chess.com, capture the screen, or provide live assistance during online games.

## Features in this prototype
- Native Android / Kotlin + Jetpack Compose dark UI
- FEN input (standard chess position notation)
- Real Stockfish UCI engine analysis
- Adjustable search depth
- Best move and green arrow on the board
- Evaluation and principal-variation text

## Build APK
The project includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`.

1. Create a new GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Run **Build CHESS ASSISTANT APK** (or push to `main`).
4. Open the completed workflow run and download the artifact named `CHESS-ASSISTANT-APK`. It contains `app-debug.apk`.
5. Transfer the APK to your Android tablet and install it. Android may ask you to allow installation from the file manager you used.

The workflow downloads the official Stockfish Android ARM64 build from the Stockfish 19 release and bundles it in the APK. Stockfish is GPL-3.0-or-later; see https://github.com/official-stockfish/Stockfish and include its license/source notices when redistributing the app.

## Notes / current prototype limits
- The board is a position viewer; enter or paste a FEN to set up a position. It does not yet support dragging pieces or recognizing screenshots.
- The first prototype shows the best move and the engine's principal variation lines. Multi-PV alternatives and richer move explanations are planned for a later iteration.
- The included workflow targets 64-bit ARM Android devices, suitable for most current Android tablets.

## Build environment
The source project targets Android SDK 35 and Java 17. The APK is not prebuilt in this archive: this execution environment does not have the Android SDK/Gradle toolchain installed, so I cannot truthfully provide a tested APK binary from here.
