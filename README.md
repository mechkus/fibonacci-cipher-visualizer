# fibonacci-cipher-visualizer
Visualizer of the Fibonacci sequence when palindromically mapped to the alphabet and converted to RGB/hexadecimal

[Open Interactive Demo](https://mechkus.github.io/fibonacci-cipher-visualizer/fib_visualizer.html)

---

The Fibonacci Cipher Visualizer is an interactive application that translates arbitrary text and numbers into a structured grid of RGB color tiles using a custom palindromic Fibonacci cipher. Designed around a clean, minimalist interface, this visualizer is a useful tool to inspect the exact mathematical mapping behind every generated tile.
## Breakdown
1. Alphabet Mapping: Letters A–M map to the ascending Fibonacci sequence (1 through 233), while N–Z mirror back down (233 through 1), keeping character values strictly within a single 8-bit color channel (0–255).
2. Hybrid Hex Formatting: Each numeric value is converted into a two-character color byte. Values greater than 99 are converted to base-16 hexadecimal (e.g., 144 → 90, 233 → E9), while values 99 or below retain their two-digit decimal representation (e.g., 1 → 01, 89 → 89).
3. RGB Grouping & Grid Layout: Sequential tokens are grouped into sets of three to form Red, Green, and Blue (#RRGGBB) color channels. Each triplet renders as a colored tile within a dynamically sized square or rectangular grid.

## Considerations
- Multi-Digit Number Chunking & Clamping: Consecutive numeric inputs longer than three digits are automatically sliced from left to right into 3-digit chunks. Any chunk exceeding 255 is clamped to 255 (FF) so that each input converts to a valid RGB channel without overflow.
- Incomplete Final Groups: When the total number of tokens is not divisible by three, the trailing color tile is automatically zero-padded (00) for its remaining channel(s) to ensure valid 6-digit hex rendering.
- Non-Alphanumeric Filtering & Case Insensitivity: Spaces, punctuation, and symbols are ignored rather than breaking the sequence, and uppercase and lowercase letters are handled uniformly.
- Dynamic Grid Sizing: The layout automatically computes column counts, so any number of generated tiles arranges into a square or near-square rectangle
- Tap/Click Inspection: Tile inspection is triggered on a click or tap, which displays the exact hex code, rgb values, source character breakdown, and a tool to copy the hex code. 
