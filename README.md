# claude-peon-hook

Plays the Warcraft 3 peon "Work, work" sound when Claude Code finishes a turn.

## Setup

1. Download `peon-done.mp3` from this repo and save it to:

   ```
   ~/.claude/sounds/peon-done.mp3
   ```

2. Add a Stop hook to `~/.claude/settings.json`:

   ```json
   {
     "hooks": {
       "Stop": [
         {
           "hooks": [
             {
               "type": "command",
               "command": "f=$HOME/.claude/sounds/peon-done.wav; [ -f \"$f\" ] || f=$HOME/.claude/sounds/peon-done.mp3; afplay \"$f\" >/dev/null 2>&1 &"
             }
           ]
         }
       ]
     }
   }
   ```

3. Restart Claude Code. Every Stop event now plays the peon.

## Notes

- macOS only (`afplay`). On Linux swap `afplay` for `mpg123` / `paplay`.
- The `&` keeps playback non-blocking so the hook returns instantly.
- Drop a `peon-done.wav` next to the mp3 if you prefer wav — the snippet picks wav first.
