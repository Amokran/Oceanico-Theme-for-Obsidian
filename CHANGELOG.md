# Changelog

## Unreleased

## 1.2.0 (2027-01-01)

### Added

- Added a distinct color for each of the six heading levels in both views. The inline title keeps the normal text color.
- Added hierarchical numbering for nested ordered lists in Reading view and up to six levels in the editor. The original Markdown stays editable.
- Added [adaptive link colors](README.md#adaptive-link-colors) for internal and external links in notes, with a fallback to Obsidian’s defaults.
- Added a light mode syntax palette for code blocks, including italic comments and semibold keywords. Dark mode retains Obsidian’s syntax colors.
- Added a [preview and screenshot gallery](README.md#screenshots) showing both color schemes.
- Added a [maintenance guide](MAINTAINERS.md) and repository settings for line endings, ignored files and npm version tags.
- Added a [GitHub Actions workflow](MAINTAINERS.md#github-actions-releases) for manual validation and automatic releases from new version tags.

### Changed

- Raised the minimum supported Obsidian version from 1.0.0 to 1.4.5.
- Shortened the theme name and local installation folder from `Oceanico-Theme-for-Obsidian` to `Oceanico`. For an existing [manual installation](README.md#manual-installation), rename the folder and select Oceanico again.
- Increased the maximum note width to 1100 px when **Readable line length** is enabled.
- Gave inline code and blocks separate backgrounds in both modes. Adjusted the spacing and corner radius of inline code.
- Increased the visibility of graph connections in both modes and adjusted text selection and collapsed list markers in dark mode.
- Reorganized the stylesheet into general settings, dark and light palettes, and shared code styles.
- Adopted a dependency-free Node.js version script with metadata checks and optional npm hooks.

### Fixed

- Preserved inline code backgrounds, corner radii and spacing on Obsidian versions before 1.16.1.
- Matched default highlights in Reading view and the editor, including marks with an empty color attribute. Preserved explicit colors and search matches.
- Improved the legibility of the title bar text in light mode.
- Aligned the package version with the theme manifest and restored the minimum Obsidian version for each historical entry from its manifest.

## 1.1.1 (2025-06-25)

- Added dark mode styles for the title bar and highlighted text in the editor.

## 1.1.0 (2025-06-25)

- Updated the backgrounds in both modes and adjusted text and selection colors in dark mode.
