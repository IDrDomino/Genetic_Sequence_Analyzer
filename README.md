# Genetic Sequence Analyzer

A simple web application for analyzing a DNA sequence, built with plain HTML, CSS, and JavaScript. No build step and no dependencies: open the page, paste a sequence, and get the analysis instantly in the browser.

## What it does

Enter a DNA sequence and click **Analyze**. The app reports:

- **Nucleotide count** — how many times each base occurs: A, T, C, and G
- **Complementary DNA sequence** — the input converted base by base (A↔T, C↔G)

Input is converted to uppercase before analysis; characters other than A, T, C, and G are ignored by the counter and omitted from the complementary sequence.

![Genetic Sequence Analyzer screenshot](https://github.com/IDrDomino/Genetic_Sequence_Analyzer/assets/154571800/eaff14a5-c2bc-4f30-82b4-a25b03a3b278)

## How to run

Open `index.html` in any web browser. That's all: there is nothing to install and no server to start.

## Repository structure

- `index.html` — page structure: the sequence input field, the Analyze button, and the results area
- `style.css` — page styling
- `script.js` — the analysis logic: nucleotide counting and complementary-sequence generation

## Author

Antonio Domino — M.S. Human Genetics and Genomics. More bioinformatics projects: [github.com/IDrDomino](https://github.com/IDrDomino)

## License

MIT — see [LICENSE](LICENSE).
