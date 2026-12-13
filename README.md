# PRAKRILLION

**Play it: https://prakrillion.github.io/**

The website version saves your game on your own device (no accounts, no shared leaderboard). The claude.ai version adds the shared leaderboard, rarity voted by players, and friends' stims. 🦐

A krillion stims. Everything is pra.

Type any word or name and it gets pra'd: the first consonants are swapped for "pr" (car → **prar**, yash → **prash**, rizz → **prizz**). Every day there's a **Daily Flight** 🕊️: 7 questions, 25 seconds each. Type stims that fit each question. Every stim lifts your pigeon higher (10 m for common, up to 100 m for one in a prakrillion). Can you get above the Space Needle?

- Small typos get autocorrected (one letter off, on stims 5+ letters long), except a few that must be exact (prakaaa needs all 3 a's).
- Once 3+ people have played a question, **rarity is decided by players**: the fewer of you who found a stim, the more it's worth. Before that, the stim's board tier is used.
- Shared leaderboard: today's altitude, all-time altitude, 🥇 for finding a stim first, 🔥 for days in a row.
- In the game, rarities have pigeon names: 🍞 Breadcrumb (10 m), 🕊️ Dove (30 m), 🌆 Rooftop Pigeon (60 m), 👑 King Pigeon (100 m). After each question you see what % of players found each stim.
- Stuck for 12 seconds? Take a 💡 hint (first letters of one answer) for half the meters.
- Guess something that isn't a stim yet? Add it on the spot. It counts for everyone else right away, and for you from tomorrow.
- One stim per question, like Krillion: a right answer flies you straight to the next question.
- 3 wrong tries and the question ends with nothing. The full board, past flights and packs stay locked until you've finished today's flight. New players name their pigeon before takeoff.
- Stims friends add mid-flight go into Max's ⏳ review queue and only count once approved.
- ⭐ Pranav-certified: Max picks who can certify; certified stims are worth +25 m.
- Themed days: 😤 Mood Monday, 📚 Study Wednesday, 🏈 Football Friday, 🍔 Food Sunday, 🎄 holiday flights Dec 1–25 (themed questions go first).
- ⚔️ head-to-head: compare your flight with a roommate's, question by question (after you finish, no spoilers).
- 🎩 pigeon wardrobe (outfits unlock as you play), 🎒 themed packs and ∞ unlimited practice flights (don't count).
- ⚔️ challenge links (your answers ride in the link, friends compare after they play), ⭐ stim of the day after you land, 📅 weekly recap in 📊 stats, installable on your phone's home screen.
- 🔥 hard mode (15 s, no hints, double meters), ⚡ +10 m for answering in 5 s, 🌟 Sunday special (10 questions, hardest tags), ⚔️ group challenge links that grow as friends pass them on, 💡 suggest-a-stim (opens a GitHub issue).
- 🔁 pra translator: type a sentence, every word gets pra'd.
- 📜 yesterday's flight recap, 🗂️ replay past flights for fun (doesn't count), 📊 personal stats and badges, 🔊 optional pigeon sounds, 🖼️ a result picture to share.

You can also make new stims, tag them (#mood, #food, #person…) so they show up in matching questions, and rank them:

- ⚪ **Common**: everyday pra. You'll hear it daily.
- 💎 **Rare**: doesn't come out often. Cherish it.
- 🦐 **One in a Prakrillion**: legendary. You'll tell your kids about this one.
- 🕳️ **Deep Cut**: obscure. Only real ones get it.
- 🎒 **Schooler**: friend-group lore. You had to be there.
- 🧠 **Too Clever**: genuinely too smart for its own good.

**Live site (shared board):** https://claude.ai/artifact/X4E6adtpB5TtUkT4ve8F8s

## Run it locally

It's one file. Open `index.html` in a browser and that's it.

When you open it locally, the board saves to your own browser only. The shared board, where everyone sees everyone's stims, only works on the live site.

## Vibe code it

1. Fork this repo (or ask Max to add you as a collaborator).
2. Open the folder in Claude Code (or any editor) and ask for what you want, e.g. "add a button that pras a random NBA player".
3. Open `index.html` in your browser to check it.
4. Open a pull request. Max merges the good ones and pushes them to the live site.

Where things are in `index.html`:
- `praify()`: the pra rule
- `TIERS`: the tiers (names, emoji, descriptions)
- `ROUNDS`, `ROUND_SECS`, `PTS`, `MILESTONES`: flight length, timer, meters per rarity, altitude landmarks
- `BUILTIN_QUESTIONS`: the question pool (each flight picks 4 plus "any stim" as the finale). Each question pulls every stim tagged with its `cat`; `"*"` means every stim. Max can also add questions from the ⚙️ owner tools on the live site
- `STRICT`: stims that must be typed exactly (no typo help), like prakaaa
- `RANDOM_WORDS`: what the 🎲 button picks from
- The `<style>` block: all the neon

Rules: keep it one file, and don't break the shared board code (the part after `claude.use("db")`).
