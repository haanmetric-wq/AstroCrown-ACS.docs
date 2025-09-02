## AstroCrown ACS Constellation Map

![AstroCrown ACS Constellation Map](AstroCrown_ACS_constellation.png.png)

This diagram shows the six repositories, their scaffold tags, and the cross‑repo tag links defined in each manifest.  
It serves as a visual reference for the reproducible architecture of the AstroCrown ACS constellation.
### How to Read This Diagram

- **Rectangles** = Individual repositories in the AstroCrown ACS constellation.
- **Labels** = Repository name (top) and its current scaffold tag (below in quotes).
- **Arrows** = Cross‑repo links defined in each repo’s manifest `tags:` block.
- **Central “docs” node** = Documentation hub; links to all other repos and is linked back from each.
- **Self‑tag omission** = A repo’s own manifest does not list its own tag (e.g., `.core` omits `core_tag`).
