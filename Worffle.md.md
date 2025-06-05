# 🧩 Worffle – Word Shuffle Game

**Worffle** is a word puzzle game that challenges players to unscramble letters and form real words by shifting and sorting jumbled characters. Designed to be simple, fun, and mentally stimulating, the game includes visual animations, difficulty levels, and performance tracking.

---

## 🎮 Gameplay Overview

- The player is presented with a scrambled word in a row (e.g., `A D B R`).
- Below it is an empty row of boxes.
- One by one, the letters **drop into the correct positions**, visually reconstructing the original word (e.g., `B A R D`).
- The player learns the correct ordering visually and then begins solving similar word puzzles.

---

## 🕹️ How to Play

1. **Welcome Screen**
   - Displays an animated demo showing a scrambled 4-letter word unscrambling into the correct order.
   - Allows the player to choose a level (1–4), corresponding to word length.

2. **Game Screen**
   - A scrambled word is shown.
   - The player shifts letters or columns to reconstruct the correct word.
   - Success is based on correct positioning and speed (optional).

3. **Progression**
   - After every 10 rounds, an interstitial ad may be shown (if ads are enabled).
   - The game remembers your selected difficulty using local storage.

---

## 🎯 Difficulty Levels

| Level | Word Length     |
|-------|------------------|
| 1     | 4-letter words   |
| 2     | 5-letter words   |
| 3     | 6-letter words   |
| 4     | 7-letter words   |

---

## ⚙️ Features

- ✅ Animated word unscramble demo on the welcome screen
- ✅ Difficulty level stored via `AsyncStorage`
- ✅ Swipe-based screen transitions
- ✅ GDPR/CCPA-compliant ad consent prompt
- ✅ Local-only game logic (no internet required for gameplay)
- ✅ Color-coded letter boxes:
  - 🟩 Green: Correct letter
  - ⬜ Grey: Empty box

---

## 📱 Platforms

- Android (via Expo)
- iOS (via Expo)
- Web (optional with modifications)

---

## 📦 Tech Stack

- [Expo](https://expo.dev) + React Native
- TypeScript
- React Navigation
- `@react-native-async-storage/async-storage`
- Optional: `react-native-google-mobile-ads` for AdMob
- Optional: Firebase Hosting for leaderboard

---

## 🔒 Privacy & Compliance

- No notification permission is requested
- Ads are shown only after explicit user consent
- No user data is tracked or transmitted

---

## 🛠 Future Features

- Timed challenge modes
- Leaderboard integration
- Word definitions as hints
- Daily puzzle mode
- Multiplayer or head-to-head competition
