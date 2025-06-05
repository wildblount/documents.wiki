<h2 data-start="468" data-end="491">🎮 Gameplay Overview</h2>
<ul data-start="493" data-end="825">
<li data-start="493" data-end="568">
<p data-start="495" data-end="568">The player is presented with a scrambled word in a row (e.g., <code data-start="557" data-end="566">A D B R</code>).</p>
</li>
<li data-start="569" data-end="605">
<p data-start="571" data-end="605">Below it is an empty row of boxes.</p>
</li>
<li data-start="606" data-end="729">
<p data-start="608" data-end="729">One by one, the letters <strong data-start="632" data-end="667">drop into the correct positions</strong>, visually reconstructing the original word (e.g., <code data-start="718" data-end="727">B A R D</code>).</p>
</li>
<li data-start="730" data-end="825">
<p data-start="732" data-end="825">The player learns the correct ordering visually and then begins solving similar word puzzles.</p>
</li>
</ul>
<hr data-start="827" data-end="830">
<h2 data-start="832" data-end="850">🕹️ How to Play</h2>
<ol data-start="852" data-end="1419">
<li data-start="852" data-end="1053">
<p data-start="855" data-end="873"><strong data-start="855" data-end="873">Welcome Screen</strong></p>
<ul data-start="877" data-end="1053">
<li data-start="877" data-end="975">
<p data-start="879" data-end="975">Displays an animated demo showing a scrambled 4-letter word unscrambling into the correct order.</p>
</li>
<li data-start="979" data-end="1053">
<p data-start="981" data-end="1053">Allows the player to choose a level (1–4), corresponding to word length.</p>
</li>
</ul>
</li>
<li data-start="1055" data-end="1247">
<p data-start="1058" data-end="1073"><strong data-start="1058" data-end="1073">Game Screen</strong></p>
<ul data-start="1077" data-end="1247">
<li data-start="1077" data-end="1105">
<p data-start="1079" data-end="1105">A scrambled word is shown.</p>
</li>
<li data-start="1109" data-end="1180">
<p data-start="1111" data-end="1180">The player shifts letters or columns to reconstruct the correct word.</p>
</li>
<li data-start="1184" data-end="1247">
<p data-start="1186" data-end="1247">Success is based on correct positioning and speed (optional).</p>
</li>
</ul>
</li>
<li data-start="1249" data-end="1419">
<p data-start="1252" data-end="1267"><strong data-start="1252" data-end="1267">Progression</strong></p>
<ul data-start="1271" data-end="1419">
<li data-start="1271" data-end="1349">
<p data-start="1273" data-end="1349">After every 10 rounds, an interstitial ad may be shown (if ads are enabled).</p>
</li>
<li data-start="1353" data-end="1419">
<p data-start="1355" data-end="1419">The game remembers your selected difficulty using local storage.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="1421" data-end="1424">
<h2 data-start="1426" data-end="1449">🎯 Difficulty Levels</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Level | Word Length
-- | --
1 | 4-letter words
2 | 5-letter words
3 | 6-letter words
4 | 7-letter words

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="1608" data-end="1611">
<h2 data-start="1613" data-end="1627">⚙️ Features</h2>
<ul data-start="1629" data-end="1951">
<li data-start="1629" data-end="1684">
<p data-start="1631" data-end="1684">✅ Animated word unscramble demo on the welcome screen</p>
</li>
<li data-start="1685" data-end="1731">
<p data-start="1687" data-end="1731">✅ Difficulty level stored via <code data-start="1717" data-end="1731">AsyncStorage</code></p>
</li>
<li data-start="1732" data-end="1766">
<p data-start="1734" data-end="1766">✅ Swipe-based screen transitions</p>
</li>
<li data-start="1767" data-end="1808">
<p data-start="1769" data-end="1808">✅ GDPR/CCPA-compliant ad consent prompt</p>
</li>
<li data-start="1809" data-end="1870">
<p data-start="1811" data-end="1870">✅ Local-only game logic (no internet required for gameplay)</p>
</li>
<li data-start="1871" data-end="1951">
<p data-start="1873" data-end="1900">✅ Color-coded letter boxes:</p>
<ul data-start="1903" data-end="1951">
<li data-start="1903" data-end="1929">
<p data-start="1905" data-end="1929">🟩 Green: Correct letter</p>
</li>
<li data-start="1932" data-end="1951">
<p data-start="1934" data-end="1951">⬜ Grey: Empty box</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1953" data-end="1956">
<h2 data-start="1958" data-end="1973">📱 Platforms</h2>
<ul data-start="1975" data-end="2048">
<li data-start="1975" data-end="1995">
<p data-start="1977" data-end="1995">Android (via Expo)</p>
</li>
<li data-start="1996" data-end="2012">
<p data-start="1998" data-end="2012">iOS (via Expo)</p>
</li>
<li data-start="2013" data-end="2048">
<p data-start="2015" data-end="2048">Web (optional with modifications)</p>
</li>
</ul>
<hr data-start="2050" data-end="2053">
<h2 data-start="2055" data-end="2071">📦 Tech Stack</h2>
<ul data-start="2073" data-end="2292">
<li data-start="2073" data-end="2114">
<p data-start="2075" data-end="2114"><a data-start="2075" data-end="2099" rel="noopener" target="_new" class="" href="https://expo.dev">Expo</a> + React Native</p>
</li>
<li data-start="2115" data-end="2127">
<p data-start="2117" data-end="2127">TypeScript</p>
</li>
<li data-start="2128" data-end="2146">
<p data-start="2130" data-end="2146">React Navigation</p>
</li>
<li data-start="2147" data-end="2192">
<p data-start="2149" data-end="2192"><code data-start="2149" data-end="2192">@react-native-async-storage/async-storage</code></p>
</li>
<li data-start="2193" data-end="2247">
<p data-start="2195" data-end="2247">Optional: <code data-start="2205" data-end="2237">react-native-google-mobile-ads</code> for AdMob</p>
</li>
<li data-start="2248" data-end="2292">
<p data-start="2250" data-end="2292">Optional: Firebase Hosting for leaderboard</p>
</li>
</ul>
<hr data-start="2294" data-end="2297">
<h2 data-start="2299" data-end="2325">🔒 Privacy &amp; Compliance</h2>
<ul data-start="2327" data-end="2458">
<li data-start="2327" data-end="2368">
<p data-start="2329" data-end="2368">No notification permission is requested</p>
</li>
<li data-start="2369" data-end="2417">
<p data-start="2371" data-end="2417">Ads are shown only after explicit user consent</p>
</li>
<li data-start="2418" data-end="2458">
<p data-start="2420" data-end="2458">No user data is tracked or transmitted</p>
</li>
</ul>
<hr data-start="2460" data-end="2463">
<h2 data-start="2465" data-end="2486">🛠 Future Features</h2>
<ul data-start="2488" data-end="2627">
<li data-start="2488" data-end="2511">
<p data-start="2490" data-end="2511">Timed challenge modes</p>
</li>
<li data-start="2512" data-end="2537">
<p data-start="2514" data-end="2537">Leaderboard integration</p>
</li>
<li data-start="2538" data-end="2565">
<p data-start="2540" data-end="2565">Word definitions as hints</p>
</li>
<li data-start="2566" data-end="2585">
<p data-start="2568" data-end="2585">Daily puzzle mode</p>
</li>
<li data-start="2586" data-end="2627">
<p data-start="2588" data-end="2627">Multiplayer or head-to-head competition</p></li></ul>🎮 Gameplay Overview
The player is presented with a scrambled word in a row (e.g., A D B R).

Below it is an empty row of boxes.

One by one, the letters drop into the correct positions, visually reconstructing the original word (e.g., B A R D).

The player learns the correct ordering visually and then begins solving similar word puzzles.

🕹️ How to Play
Welcome Screen

Displays an animated demo showing a scrambled 4-letter word unscrambling into the correct order.

Allows the player to choose a level (1–4), corresponding to word length.

Game Screen

A scrambled word is shown.

The player shifts letters or columns to reconstruct the correct word.

Success is based on correct positioning and speed (optional).

Progression

After every 10 rounds, an interstitial ad may be shown (if ads are enabled).

The game remembers your selected difficulty using local storage.

🎯 Difficulty Levels
Level	Word Length
1	4-letter words
2	5-letter words
3	6-letter words
4	7-letter words

⚙️ Features
✅ Animated word unscramble demo on the welcome screen

✅ Difficulty level stored via AsyncStorage

✅ Swipe-based screen transitions

✅ GDPR/CCPA-compliant ad consent prompt

✅ Local-only game logic (no internet required for gameplay)

✅ Color-coded letter boxes:

🟩 Green: Correct letter

⬜ Grey: Empty box

📱 Platforms
Android (via Expo)

iOS (via [Expo](https://expo.dev/))

Web (optional with modifications)

📦 Tech Stack
Expo + React Native

TypeScript

React Navigation

@react-native-async-storage/async-storage

Optional: react-native-google-mobile-ads for AdMob

Optional: Firebase Hosting for leaderboard

🔒 Privacy & Compliance
No notification permission is requested

Ads are shown only after explicit user consent

No user data is tracked or transmitted

🛠 Future Features
Timed challenge modes

Leaderboard integration

Word definitions as hints

Daily puzzle mode

Multiplayer or head-to-head competition