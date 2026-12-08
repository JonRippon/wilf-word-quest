# Wilf's Word Quest ⚽

A football spelling game for kids. Every close chance is a spelling: get it right and you score, get it wrong and the other team scores.

**[Play it here](https://jonrippon.github.io/wilf-word-quest/)**

![Wilf's Word Quest](screenshot.png)

It started as a way to help my son Wilf (8) learn his weekly spellings. We built the whole thing by describing what we wanted to Claude in plain English. Wilf came up with the tournament rules himself.

## What's in it

**Matchday**
- **Spelling Cup**: a three-round knockout (Quarter-final, Semi-final, Final) against harder teams each round. Draws go to penalties.
- **Friendly match**: pick from seven made-up teams, from Muddy Ducks (easy) to Dragon City (hard). A 90-minute clock, live commentary and close chances.
- **Penalty shootout**: take a penalty, then go in goal and spell to save theirs. Five each, then sudden death.

**Training ground**
- **Look, cover, write**: see it, hide it, spell it
- **Fill the gap**: sentences from this week's paragraph with the word missing
- **Spot the right one**: the wrong answers are the mistakes kids actually make (*beleive*, *Febuary*)
- **Jumbled letters**: tap the letters in order

**Rewards**
- Goal animations, confetti and a crowd roar for right answers
- A clear correction for wrong ones: what you wrote, the right spelling letter by letter, read aloud
- Missed words come back in extra time
- Stars for each word, hat-tricks, and 15 trophies that carry over week to week

## Setting up your words

1. Open the **Grown-ups** tab.
2. Enter the player's name and this week's spelling words.
3. Paste in the paragraph from school. No paragraph? Press **Copy a paragraph request**, paste it into Claude or any AI chat, and paste the story it writes back in.
4. Press **Save and start the week**.

Each word gets its own sentence in "Fill the gap", and the page warns you if a word isn't in any sentence.

## Running it

It's a single HTML file with no build step, no server and no dependencies.

- **Online**: use the GitHub Pages link above.
- **On your own computer**: download `index.html` and open it in a browser.
- **Your own copy**: fork this repo, then turn on GitHub Pages under **Settings → Pages** (deploy from the `main` branch, root folder).

Progress is saved in the browser's local storage, so play on the same device and browser each time. Nothing is sent anywhere.

Sounds are generated in the browser, and words are read aloud using the browser's built-in speech. Fonts load from Google Fonts.

## Built with

- [Claude](https://claude.ai/) for designing and building the game, one conversation at a time
- Plain HTML, CSS and JavaScript

Read the story behind it: [How I Turned My Son's Spelling Homework Into a Football Tournament](https://medium.com/@jonrippon/how-i-turned-my-sons-spelling-homework-into-a-football-tournament-b4ba48545ff6?sharedUserId=jonrippon)
