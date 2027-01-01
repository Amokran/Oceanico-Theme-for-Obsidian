# Maintaining Oceanico

Run commands from the Oceanico repository. For a manual installation, follow the [README](README.md#manual-installation).

## Editing the theme

Edit [theme.css](theme.css) directly. There is no build step. Use tabs for indentation, English comments and the existing numbered sections.

1. **General settings** sets the reading width, inline code spacing, control radii, icons, menus, list counters, highlights and adaptive links.
2. **Dark theme** defines the dark palette, graph lines and title bar. It keeps Obsidian’s syntax colors.
3. **Light theme** defines the light palette, graph lines, title bar and code block syntax colors.
4. **Shared code styles** provides inline code compatibility rules for Obsidian versions before 1.16.1 and applies each mode’s block background to rendered, fenced and indented code.

Keep the title bar rules separate for each mode. The stylesheet currently uses neither `:has()` nor `!important`.

### Lists

Reading view uses `counters(list-item, ".")` on nested ordered list markers. The selector skips tasks and items inside unordered lists.

CodeMirror renders lines as siblings. The editor initializes five counters on `.cm-content` and increments them on ordered markers. Each marker restarts its child counters. The generated prefix supplies up to five parent numbers while the final number stays editable. The two `@counter-style` rules hide zero values and their dots when a parent is missing.

Test long lists, mixed bullets, tasks and lists starting above 1. CSS cannot recover the number of a parent that CodeMirror has removed from the rendered document. See the [editor limitations](README.md#numbered-lists).

### Links, highlights and code

- Keep the [accent mix](README.md#adaptive-link-colors) inside the `@supports` block and scope it to note views. Older engines fall back to Obsidian’s link colors.
- Test default highlights with both an absent and an empty `data-highlight` attribute. Preserve named colors and search matches.
- Keep `--code-inline-background` separate from `--oceanico-code-block-background`. Both inherit Obsidian’s default code text color. Scope light syntax rules to `pre code` and `.HyperMD-codeblock` so they leave inline code and keyboard labels alone.

## Visual checks

Use a clean vault with community plugins and CSS snippets disabled. Repeat in light and dark modes and compare Reading view with Live Preview.

- Check the inline title, H1 through H6, quotes, callouts, tables, selections and highlights.
- Try both the default and a custom accent. Check internal, external and unresolved links.
- Confirm nested items display as `1.1.`, `1.2.` and then `2.1.` under a new parent. Test six levels in the editor, fold a list and scroll past a parent.
- Compare inline code, a keyboard label and a fenced C block. In light mode check italic comments, semibold keywords, numbers, functions, variables, operators and strings.
- Toggle **Readable line length** in narrow and wide panes. Check the title bar with the window focused and unfocused, then inspect the connections in Graph view.

## Preparing screenshots

Use *The Art of Programming* for both modes. Keep the viewport, scroll position, zoom and font size consistent within each pair. Hide private notes and notifications. Check the sidebar, tabs and status bar.

| Target files | Content | Target size |
| --- | --- | --- |
| `screenshot.png` | Dark on the left, light on the right, with a centered two-color Oceanico wordmark | 512 × 288 px |
| `images/dark-mode.png`, `images/light-mode.png` | Headings, quotes, nested lists and highlights | 1913 × 1031 px |
| `images/dark-code.png`, `images/light-code.png` | The Quake III Arena C example, callout and table | 1913 × 1031 px |

When replacing screenshots, check the preview and linked gallery in the README. Keep the credit for the [original C function](https://github.com/id-Software/Quake-III-Arena/blob/master/code/game/q_math.c#L546-L581) alongside the gallery.

## Compatibility

Oceanico 1.2.0 declares Obsidian 1.4.5 as its minimum in the [manifest](manifest.json). We checked the theme visually on Windows with Obsidian 1.16.2. Automated checks compared inline code styles against CSS from Obsidian 1.4.5, 1.8.10, 1.12.7, 1.14.4 and 1.16.2.

Visual testing on 1.4.5 and mobile is still pending. Record the app and installer versions. Check custom counters, editor list markers and the link color fallback. In both modes, verify that inline code keeps its background, 6 px radius and spacing when the editor shows or hides the backticks.

## Versioning

The theme version in `manifest.json` and `package.json` must match. The manifest's `minAppVersion` is the minimum supported Obsidian version. Each entry in `versions.json` maps a theme version to its minimum Obsidian version.

With Node.js installed, run `node version-bump.mjs --check` to validate the metadata without writing files. This checks consistency only. Test compatibility in Obsidian before changing the minimum.

### Standalone Node.js workflow

Choose one command per release. No dependencies are required.

| Command | Change |
| --- | --- |
| `node version-bump.mjs patch` | Bug fix |
| `node version-bump.mjs minor` | Backward-compatible feature |
| `node version-bump.mjs major` | Breaking change |

The script updates both version fields and appends a compatibility entry. It preserves the current minimum unless you supply a new one, for example `node version-bump.mjs minor 1.5.0`. It leaves Git untouched.

Move the relevant [Unreleased entries](CHANGELOG.md#unreleased) under a dated version heading and leave a new Unreleased section. Run the check again, review the diff, commit the release files and tag that commit with the exact manifest version, without a leading `v`.

### Alternative npm workflow

Use this route only when keeping the current minimum Obsidian version. Prepare and commit the dated changelog and other pending changes first. From a clean working tree, run `npm version patch`, `npm version minor` or `npm version major` once. The npm hooks check the metadata, synchronize the manifest and compatibility history, and stage those files. By default npm creates the commit and tag. The project `.npmrc` sets an empty tag prefix.

Do not run both workflows for the same release.

## GitHub Actions releases

The [release workflow](.github/workflows/release.yml) reads the theme name, version and minimum Obsidian version from the manifest. It uses the runner’s Node.js and GitHub CLI. The release step uses the built-in GitHub token with `contents: write`. No personal token is needed.

| Trigger | Result |
| --- | --- |
| **Actions → Release Obsidian theme → Run workflow** | Validates the selected revision without publishing. This option becomes available once the workflow is on the default branch. |
| Push a new numeric tag such as `1.2.0` | Validates the tagged revision and publishes a GitHub release with separate `manifest.json` and `theme.css` attachments. |
| Push a branch or a tag such as `v1.2.0` | The workflow does not run. |

The workflow never bumps versions or creates tags. The tag must match the manifest version exactly. Pushing a new tag starts publication.

Use one dated changelog heading per version, such as `## 1.2.0 (2027-01-01)`. The workflow extracts that section and links relative paths to the tagged revision. A heading marked `(pending release)` produces a warning during manual validation and blocks publication.

If publication fails, check the Actions log and the Releases page for a partial draft before retrying. Confirm the tag points to the intended commit. For corrections to a published release, prepare a new version.

## Publishing checklist

- Check the release date and notes in the [changelog](CHANGELOG.md), the [compatibility notes](README.md#compatibility) and the screenshot paths. Keep the README, license, preview and manifest at the repository root.
- Run `node version-bump.mjs --check` and inspect the diff. Confirm that the release tag matches the manifest version exactly. Leave the historical `v1.1.0` and `v1.1.1` tags intact.
- Push the release commit to the default branch. Run the manual validation and review its log.
- Confirm that the numeric tag points to the validated commit, then push only that tag. Let the workflow create the release.
- Verify that the GitHub release includes separate `manifest.json` and `theme.css` attachments from the tagged commit. Test those files in a clean vault.
- For the initial catalog listing, follow the [Obsidian submission guide](https://docs.obsidian.md/Themes/App%20themes/Submit%20your%20theme).
