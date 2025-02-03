## prerequisites
Remember that the (poly)line's layer's name should be the target diameter. For example: 0.2 or 0.375. Any text is impossible. To structure your layers, you can use sublayers and name them as above

## process
You must select the whole structure in which you want to place roundwood element everywhere. Being the "optimized" selection, the criteria in the selection is twofold:
* we find the **n** trees that match best the model.
* Among those **n** trees, the one that leaves the least leftover is picked

The parameter **n** is set by the user, and the default value is 3.

The elements with the most intersections (and thereby potentially the hardest to fit) are dealt with first.

<p align="center"><img width="50%" alt="Screenshot 2025-02-01 at 13 51 27" src="https://github.com/user-attachments/assets/fd625203-00d4-4a47-a623-78ad142d7c6d" />

## result
<p align="center"><img width="50%" alt="Screenshot 2025-02-03 at 15 07 16" src="https://github.com/user-attachments/assets/0f0a285c-c0d0-48cb-a2ce-c32f1e797fac" />
