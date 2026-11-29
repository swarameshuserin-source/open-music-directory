# Open Music Directory 🎵

An open, **100% serverless** public phonebook (`directory.json`) for open-source music players.  
Users own their own playlists, saved albums, followed artists, and liked songs inside their personal **GitHub Gist** (`prosperity_library.json`), while this repository acts purely as a lightweight discovery index.

## How It Works
1. **Zero-Server Login:** Apps authenticate users directly via **GitHub Device Flow** (`gist` + `public_repo` scopes).
2. **User-Owned Storage:** Each user's library lives in their own GitHub Gist (`gist_id`).
3. **Automated Registration:** Apps open a `REGISTER: <handle>` issue with `{ "h", "n", "g", "u" }`. A GitHub Action verifies the GitHub author and updates `directory.json`.
4. **Instant Discovery:** Apps cache `directory.json` locally and load friend profiles directly from `https://api.github.com/gists/{gist_id}`.

## Directory Entry Format (`directory.json`)
```json
[
  {
    "h": "prajwal@prosperitymusic",
    "n": "Prajwal Dhokne",
    "g": "a1b2c3d4e5",
    "u": "iamprajwal"
  }
]
```

## Open for All Developers
Any open-source music app (Flutter, KMP, Android, Desktop, Web) is welcome to integrate with `open-music-directory`!
