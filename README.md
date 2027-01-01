# Oceanico

Oceanico is a light and dark [Obsidian](https://obsidian.md/) theme inspired by the ocean and the coastal landscapes of the Bay of Biscay. Dark mode pairs olive green text with deep blue backgrounds. Light mode uses blue-gray panels, muted teal headings and sandy highlights.

![Oceanico preview showing the same C example in dark and light modes](screenshot.png)

## Features

- Each of the six heading levels has its own color in Reading view and the editor. The note title keeps the body text color.
- Nested numbered lists show the full path to each item, such as `1.2.1.`, without changing the Markdown.
- Default highlights look the same in both views. Highlights with an explicit color keep that color.
- Links follow your accent color, with a different mix for each mode.
- Inline code and code blocks have distinct backgrounds. Light mode adds a custom syntax palette, italic comments and semibold keywords.
- The reading and editing column can expand to 1100 px, giving tables and code more room.

## Screenshots

Both modes show *The Art of Programming* in Obsidian 1.16.2 on Windows. Select any screenshot to open it at full size.

| Dark mode | Light mode |
| --- | --- |
| [![Quotes, nested lists, highlights and the context menu on deep blue](images/dark-mode.png)](images/dark-mode.png) | [![Quotes, nested lists, highlights and the context menu on blue-gray](images/light-mode.png)](images/light-mode.png) |
| [![C code with Obsidian’s dark syntax colors and a note callout](images/dark-code.png)](images/dark-code.png) | [![C code with Oceanico’s light syntax colors, italic comments and a note callout](images/light-code.png)](images/light-code.png) |

The C example comes from the [fast inverse square root function in Quake III Arena](https://github.com/id-Software/Quake-III-Arena/blob/master/code/game/q_math.c#L546-L581).

## Compatibility

Oceanico 1.2.0 requires **Obsidian 1.4.5 or later**. We checked the theme visually on Windows with Obsidian 1.16.2 and tested inline code styles against the CSS from 1.4.5. Visual testing in Obsidian 1.4.5 and on mobile is still pending.

## Manual installation

1. Download [manifest.json](manifest.json) and [theme.css](theme.css) from the same revision of this repository or from the same [release](https://github.com/Amokran/Oceanico-Theme-for-Obsidian/releases). Choose version 1.2.0 or later for the features described here.
2. In your vault, create the folder `.obsidian/themes/Oceanico/`. If you use a custom configuration folder, substitute it for `.obsidian`.
3. Place both files directly inside `Oceanico`.
4. Open **Settings → Appearance → Themes** and select **Oceanico**. If the theme is missing, check the folder name and reload Obsidian.

**Upgrading a manual installation?** Rename the old `Oceanico-Theme-for-Obsidian` folder to `Oceanico` before replacing the files, then select the theme again.

No community plugins are required.

## Customization

Choose your color scheme, fonts, font size and accent color in **Settings → Appearance**. Oceanico keeps your font choices.

In **Settings → Editor**, enable **Readable line length** to limit the note to 1100 px. Disable it to use the available pane width.

### Adaptive link colors

Internal and external links in notes use 65% of Obsidian’s text accent. Oceanico mixes in 35% of the normal text color in light mode and 35% white in dark mode. Changing your accent updates the links in both Reading view and the editor. If your version of Obsidian lacks CSS `color-mix()` support, links keep their default colors.

## Numbered lists

Write ordinary Markdown lists. For example, the last two items below appear as `1.1.` and `1.2.` in Oceanico.

```markdown
1. Plan the walk
    1. Check the tide
    2. Choose a route
```

The editor shows up to six levels and counts the lines Obsidian has rendered. When a parent scrolls out of view, its number may disappear from the prefix. If the list starts at a number other than 1, the editor may count the parent from 1. Use Reading view to check the numbering.

## Code highlighting

Put a language name after the opening backticks to enable syntax highlighting.

````markdown
```c
// Average wave height in metres
float mean_height(float a, float b) {
    return (a + b) * 0.5f;
}
```
````

Light mode uses a custom palette for code blocks. Dark mode keeps Obsidian’s syntax colors. Reading view and the editor use different highlighters, so a name may receive a different color in each view.

## Feedback

[Open an issue](https://github.com/Amokran/Oceanico-Theme-for-Obsidian/issues) with your Obsidian version, operating system, color scheme and view. For a list or code issue, include a short Markdown example with the original indentation and fences.

## Changelog

See the [changelog](CHANGELOG.md) for recent changes and the [maintenance guide](MAINTAINERS.md) for development and release instructions.

## License

Oceanico is available under the [MIT License](LICENSE).
