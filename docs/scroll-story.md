# Scroll story: the new home page

The home page follows one word, "application", from a renter's sentence to an object map, a screen, a chat-built interface, and back to the renter. It will replace the blob animation in `src/pages/index.astro`.

- Draft: `public/scroll-story/index.html`, served at `/scroll-story/`
- Built with plain HTML, CSS and JavaScript, plus Rough.js for the sketchy lines
- To move an object, edit its numbers in `const things={`. Each letter is a scene: M map, B bet, P phone, C chat
- The renter and her sentence are made up

## Keep these

- "Application" stays the same drawn object from her sentence to her phone
- The story starts and ends with the same person in the same room
- The map's cards become the screen, and the screen's parts become the chat answer
- "Review", an object she never named, appears on the map
- The bet (behavior, user outcome, business outcome) comes before the screen
- Blue is an object, green is an action, yellow is a detail
- The menu is object cards, each with one action

## Versions

Each version changes one thing and answers one question.

| Version | Commit | What changed | Question |
| --- | --- | --- | --- |
| Draft 1 | `d1e4e89` | All eight scenes, code-drawn | Can one noun carry the whole story? |
| Draft 1b | `e4e7ed5` | Animated card menu | Does the menu teach objects and actions? |
| Draft 2 (next) | | Landon's pen drawings in the first and last scenes | Do pen lines and code lines look like one world? |

## Before this goes live

- Move it into `src/pages/index.astro` with `BaseLayout`, and install Rough.js from npm
- Label the sentence as an example
- Connect the menu cards to real pages
- Test in Safari and on a real phone

## How we work on this

- One change per commit. One scene, one idea, or one fix
- Commit before starting the next change, and before switching tasks
- Commit messages say what changed and why, in one line (for example, `Scene 4: move phone off the bubble`)
- Each version gets a row in the table above, with its commit hash
- After each push, check the Vercel preview on a phone before the next change
- Only merge to `master` when the story is ready to go live
