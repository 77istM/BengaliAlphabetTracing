# Guide: How to Record and Add Stroke Paths

I have added a "Recording Mode" to the app. This allows you to draw the strokes yourself and get the exact SVG path data for the "Watch" animation and "Hints".

## 1. How to Enable Recording Mode
1. Run the app on your device or emulator.
2. On the **Tracing Canvas**, look for a small grey dot (•) in the **top-right corner**.
3. **Tap the dot**. It will turn into a red bar saying **"REC MODE ON"**.

## 2. How to Record Strokes
1. Select the letter you want to record.
2. **Draw the first stroke** exactly as you want it to be animated.
3. Once you lift your finger, the stroke data is recorded and printed to **Logcat**.
4. **Draw the second stroke**, then the third, and so on.
5. After you finish all strokes for a letter, open the **Logcat** tab in Android Studio.

## 3. How to Extract Paths from Logcat
1. In the Logcat search bar, type `TracingViewModel`.
2. Look for lines that look like this:
   ```text
   All Strokes: guidePaths = listOf(
   "M450.0,300.0L455.0,305.0...",
   "M100.0,200.0L110.0,210.0..."
   )
   ```
3. Copy the entire `listOf(...)` block.

## 4. How to Update the Data File
1. Open [AlphabetPaths.kt](file:///C:/Users/istia/OneDrive/Documents/GitHub/BengaliAlphabetTracing/app/src/main/java/com/example/englishtobengaliphonix/AlphabetPaths.kt).
2. Find the `BengaliLetter` for the character you just recorded.
3. Paste the copied `guidePaths` inside the `BengaliLetter` constructor.

### Example Before:
```kotlin
BengaliLetter(
    name = "অ",
    audioResId = R.raw.vowel_o,
    mainPath = "M472.4,310.7..."
)
```

### Example After:
```kotlin
BengaliLetter(
    name = "অ",
    audioResId = R.raw.vowel_o,
    mainPath = "M472.4,310.7...",
    guidePaths = listOf(
        "M450.2,305.1L...",
        "M120.5,210.3L..."
    )
)
```

## 5. Important Notes
- **Clear Canvas**: If you make a mistake while recording, tap **"Clear"**. This resets the recording for that letter.
- **Finish Recording**: Tap the **"REC MODE ON"** bar again to exit recording mode when you are done.
- **Verification**: After adding the data, tap **"▶ Watch"** in the app to see your recorded strokes being played back!
