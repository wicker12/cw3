# Self-Supervised and Semantics-Aware Text-to-Image Synthesis Literature Browser

This repository hosts a customised SurVis literature browser for a COMP4126 Coursework 3 literature review titled **Self-Supervised and Semantics-Aware Methods for Text-to-Image Synthesis: A Literature Review**.

The collection currently contains 12 papers covering GAN-based synthesis, CLIP-based semantic alignment, self-supervised training, and diffusion-based image generation.

## Public Page

GitHub Pages:

https://wicker12.github.io/cw3/

## Project Structure

- `bib/references.bib` stores the curated BibTeX source.
- `src/` contains the editable SurVis source.
- `docs/` contains the GitHub Pages deployment copy.
- `update_data.py` regenerates SurVis data from the BibTeX file.

## Updating Data

After editing `bib/references.bib`, regenerate the data files:

```bash
python update_data.py
```

Then make sure both `src/` and `docs/` contain the updated generated files before publishing.
