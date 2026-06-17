# Coffee Flavours Wheel

An interactive Coffee Flavours Wheel rendered with SVG, based on the Specialty Coffee Association (SCA) flavour wheel data.

## Features

- Data-driven rendering from a JSON file.
- Clean and responsive design.

## Usage

To view the flavor wheel, simply open `index.html` in any modern web browser.

The visualization relies on `coffee-flavours-wheel.json` for its data. If you wish to customize the wheel, you can modify the JSON file.

## Data Structure

The `coffee-flavours-wheel.json` file contains a hierarchical structure of flavours:

- `title`: The name of the flavour (in Russian).
- `color`: The hex color code for the segment.
- `size`: The relative size or importance (used for text size/positioning).
- `children`: Nested flavours.

## License

This project is licensed under the **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** license.

See the [LICENSE](LICENSE) file for the full legal text.
