# Clef Music Tools

[Clef](https://go.clefdrills.com/skill) offers four read-only tools through its hosted MCP server. You can transpose chord charts, spell piano chords with note names and MIDI numbers, convert six-string guitar tab to piano pitches, and find music guides. The plugin also includes a skill for practicing note reading in chat.

## Use it

Try one of these prompts after installing the plugin.

- Move the progression C Am F G from C major to E-flat major.
- Spell an F#m7b5 chord on the piano.
- Give me a short note-reading drill for the treble clef.

For guitar questions, paste six lines of ASCII tab in standard tuning. Clef reads the pitches in order without guessing the rhythm.

## Try it in your browser

[Play four bars in G major](https://clefdrills.com/play-in-key/?utm_source=directory&utm_medium=github-plugin&utm_campaign=play-in-key#key=G&seed=first-sharp&clef=treble) on a virtual piano. The sharp at the start of the treble staff means every F is F♯. Play the black key just to the right of F.

## Data

When you use a hosted tool, the plugin sends its inputs to https://clefdrills.com/mcp. Clef requires no account or API key.

[Privacy policy](https://clefdrills.com/privacy/) · [MIT license](LICENSE)

## Install

```sh
/plugin marketplace add MelMayssonOwen/agent-skills
/plugin install clef-music-tools@opsibyte-skills
```
