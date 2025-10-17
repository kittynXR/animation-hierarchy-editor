# cátte — Animation Hierarchy Editor

Unity Editor tool to easily re-path or refactor animation clips.

**Originally created by [s-m-k](https://github.com/s-m-k/Unity-Animation-Hierarchy-Editor)**

## Features

- **Bulk Path Editing**: Modify animation hierarchy paths across multiple clips at once
- **Regex Support**: Advanced repathing with regular expression patterns
- **Smart Merging**: Replacing a path with an existing path will merge unique properties and ignore overlaps
- **Path Visualization**: All distinct paths display together for easy reference
- **Undo Support**: All changes are undoable

## Installation

Install via VRChat Creator Companion (VCC) or add to your Unity project's Packages folder.

## Usage

1. Open the tool via `Tools > ⚙️🎨 kittyn.cat 🐟 > Animation Hierarchy Editor > Open Editor`
2. Select one or more Animation Clips in your project
3. The editor window will display all animation paths found in the selected clips
4. Modify paths as needed (supports regex patterns for advanced users)
5. Click Apply to update the animation clips

### Example Use Cases
- Rename root objects in animation clips
- Move animated objects to different hierarchy locations
- Batch update multiple clips after restructuring your avatar
- Fix broken animation paths after importing assets

## Requirements

- Unity 2019.4 or later

## License

MIT License - see LICENSE file for details

## Credits

Originally created by s-m-k. Enhanced and maintained by kittyn.
