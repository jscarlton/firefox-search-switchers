# Firefox Search Switchers (Keyboard Maestro)

Two Keyboard Maestro macros that take the search you just ran in Firefox and rerun it
on a different site, in the same tab:

| Macro | Shortcut | Reruns the search on |
|---|---|---|
| **Scholarfy** | ⌘⌥1 | Google Scholar |
| **Googlify** | ⌘⌥2 | Google |

They're handy when DuckDuckGo (or another search engine) didn't find what you
need and you want to try the same search elsewhere with one keystroke.

## Install

1. Double-click `keyboard-maestro/Firefox Search Switchers.kmmacros`.
   Keyboard Maestro imports a group named **Firefox Search Switchers**.
2. Imported groups start out disabled. In Keyboard Maestro, right-click
   **Firefox Search Switchers** in the Groups list and choose **Enable Macro Group**.
3. Try it: search on DuckDuckGo in Firefox, then press ⌘⌥1.

The group is set to work only when Firefox is the frontmost app.

## How it works

Firefox doesn't let Keyboard Maestro read the current page address directly, so each
macro:

1. Saves your clipboard.
2. Presses ⌘L and copies what's in the address bar.
3. Uses a short shell script to pull out the search terms. It handles both cases:
   - Firefox showing the full results address (`…?q=deep+learning&…`)
   - Firefox showing just the search terms (`deep learning`)
4. Pastes the new Google Scholar or Google address into the address bar and presses
   Return.
5. Restores your clipboard.

If the page isn't a search results page, the macro presses Esc and does nothing else.

## Notes

- **Search engines:** it works from DuckDuckGo, Google, Bing, and any other search
  engine that puts the terms after `q=` in the address.
- **Clipboard:** only text is restored. Images on the clipboard are replaced.
- **Adding another site:** duplicate a macro and change the address in its shell
  script, for example `https://www.bing.com/search?q=`.

## Troubleshooting: if a macro pastes nothing or the wrong thing

To keep them fast, the macros don't wait between steps. On some Macs (slower
machines, or when Firefox is busy) a step can start before the one before it has
finished. You might notice:

- the address bar gets selected but nothing is pasted, or
- the wrong text gets pasted (for example, whatever was already on your clipboard).

The fix is to add a short pause:

1. Open Keyboard Maestro and select the **Firefox Search Switchers** group.
2. Select the macro (**Scholarfy** or **Googlify**).
3. Find the action that types **⌘L**.
4. Click the green **+** (New Action) button, search for **Pause**, and drag the
   **Pause** action so it sits directly *below* the ⌘L action.
5. Set it to **0.1** seconds.
6. Try the macro again. If it's still unreliable, also add a **Pause** of 0.1 seconds
   just *before* the action that types **Return** (inside the "If" section).
7. Repeat for the other macro.

If it's still unreliable, increase the pauses to 0.2 seconds.

## License

MIT. See [LICENSE](LICENSE).
