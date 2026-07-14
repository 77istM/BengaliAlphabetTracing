# Alphabet Data Improvement Plan

I have reviewed the `AlphabetPaths.kt` file and noticed that the file is becoming very large and hard to read. Additionally, there are duplicate entries for the letter 'অ'.

## Proposed Refactoring

I recommend splitting the character data into separate objects within the same file (or separate files) to keep things organized. This will make it easier to add `guidePaths` for all 61+ characters without getting lost.

### New Structure Idea:
```kotlin
object AlphabetPaths {
    val vowels = listOf(...)
    val consonants = listOf(...)
    val numbers = listOf(...)

    val letters = vowels + consonants + numbers
}
```

## Critical Data Issues Found

1. **Duplicate Entries**: You currently have three different `BengaliLetter` entries for "অ" with different stroke counts. The app will only show the first one it finds or follow the order of the list.
2. **Coordinate Inconsistency**:
   - Your `mainPath` for "অ" uses coordinates around **300-500**.
   - Your `guidePaths` use coordinates around **100-700**.
   - **Why this matters**: My `scalePath` utility tries to fit everything into an 800px box. If the `guidePath` and `mainPath` don't share the same coordinate "space", they will look misaligned or scaled differently during animation.

## Recommendations for Recording
- **Record everything for one character at once**: Don't exit recording mode until you've drawn all strokes for a single character.
- **Clear duplicates**: Keep only one `BengaliLetter` object per character. Put all strokes for that character inside the `guidePaths = listOf(...)` of that single object.

**Would you like me to refactor `AlphabetPaths.kt` into this cleaner structure now, or would you prefer to keep adding data to the current list first?**
