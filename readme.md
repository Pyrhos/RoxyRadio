# Rourin Radio

A web player for YouTube karaoke VODs that chains songs together and skips yapping by default.

[Listen at rourin.am](https://rourin.am/)

On Android, you can install it as an app in supported browsers. If you use Member Mode, sign in to YouTube in that same browser.

## Listening

- **Playback:** **Yap Off** skips straight to marked songs. **Yap On** plays the full VOD, banter included. You can also loop a song or stream, or shuffle streams.
- **Finding songs:** Search is fuzzy. When other covers or takes of the current song exist, a **🎵** button shows up to search them. Click the status bar to open the current stream's tracklist and jump to any song.
- **Queue:** Add tracks from search, the tracklist, or whatever is playing. The queue takes priority until it empties. Open **Queue** to reorder/remove entries or play one right away. While queued, **Loop Stream** turns into **Loop Queue**, and **Previous Song** steps back through it. Shuffle picks from the queue at random, avoiding back-to-back repeats when it can.
- **Saved state:** Yap, Loop, Shuffle, Member Mode, and your last stream and timestamp stick across visits. **Previous Stream** walks back through your shuffle history for as long as the tab stays open.

## More options

- **Copy Stream URL:** Grabs a link with the current stream and timestamp (`?v=…&t=…`) so it opens right where you left off.
- **Member Mode:** Unlocks members-only streams (hidden by default). Playing them still requires an active YouTube membership and third-party cookies.
- **Import:** **Replace** and **Extend** read playlist JSON, raw YouTube URLs, or an exported queue straight from your clipboard. Queue imports skip anything not in your playlist. **Export queue** copies the queue as Base64; **Reset playlist** puts the defaults back.
- **Restore running messages:** Brings back dismissed ticker announcements under the player.

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| **Shift+S** or **double-tap Shift** | Toggle search |
| **Shift+A** | Toggle tracklist |
| **Shift+C** | Copy stream URL and timestamp |
| **Shift+M** | Toggle Member Mode |
| **Shift+I** | Toggle import menu |
| **Shift+Q** | Toggle queue |
| **Shift+E** | Queue the selected search/list track, or the current one |
| **Escape** | Close the top panel |
| **↑ / ↓** | Move through search results or the tracklist |
| **Shift+click Previous Stream** | Jump to the previous stream in playlist order, skipping history |

## Disclaimer

Unofficial fan project. Not affiliated with, endorsed by, or sponsored by Chroma Shift, Roca Rourin, rights holders, or any associated companies. Trademarks and copyrighted material belong to their respective owners.
