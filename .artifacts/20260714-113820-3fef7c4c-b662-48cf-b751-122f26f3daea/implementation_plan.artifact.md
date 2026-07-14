# Implementation Plan - Step-by-Step Stroke Guidance

The goal is to implement a system that provides step-by-step stroke guidance for each Bengali character. This requires "center-line" paths for every stroke of every letter, which are currently missing from the data. I will implement a "Stroke Recorder" utility to help you easily capture these paths by drawing them in the app.

## Proposed Changes

### [Component: Data & Logic]

#### [AlphabetPaths.kt](file:///C:/Users/istia/OneDrive/Documents/GitHub/BengaliAlphabetTracing/app/src/main/java/com/example/englishtobengaliphonix/AlphabetPaths.kt)

- I will keep the structure but ensure `guidePaths` is used.
- I'll provide an example for the first few letters (e.g., 'অ', 'আ') once paths are recorded.

#### [TracingViewModel.kt](file:///C:/Users/istia/OneDrive/Documents/GitHub/BengaliAlphabetTracing/app/src/main/java/com/example/englishtobengaliphonix/TracingViewModel.kt)

- Add a "Recording Mode" toggle.
- When recording is enabled, capture each stroke as a list of points.
- On stroke completion, format the points into an SVG path string (e.g., `M x,y L x,y ...`).
- Print the formatted string to Logcat for easy copying.

```kotlin
// Example of the proposed log output in Logcat:
// [STROKE RECORD] Letter: অ, Stroke 1: M 100,200 L 105,205 ...
```

### [Component: UI]

#### [TracingScreen.kt](file:///C:/Users/istia/OneDrive/Documents/GitHub/BengaliAlphabetTracing/app/src/main/java/com/example/englishtobengaliphonix/TracingScreen.kt)

- Add a small, unobtrusive toggle button (or a long-press gesture) to enable/disable "Recording Mode".
- When in recording mode, clear the canvas after each stroke or provide a "Next Stroke" button to organize the recording.

#### [TracingCanvas.kt](file:///C:/Users/istia/OneDrive/Documents/GitHub/BengaliAlphabetTracing/app/src/main/java/com/example/englishtobengaliphonix/TracingCanvas.kt)

- Optionally, add "Stroke Numbers" (1, 2, 3) at the starting point of each `guidePath` to match the user's reference image.

---

## Verification Plan

### Manual Verification
1. **Enable Recorder Mode**: Toggle the recording feature in the app.
2. **Trace a Letter**: Draw the strokes for a letter exactly as they should be guided.
3. **Check Logcat**: Verify that SVG path strings are printed for each stroke.
4. **Test the Data**: Copy a generated path string into `AlphabetPaths.kt` for a letter and verify that the "Watch" animation now follows the recorded stroke instead of the outline.
5. **Verify Hints**: Tap the "Hint" button to ensure it reveals one recorded stroke at a time.
