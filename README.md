# PriorityQueue Visualizer

**[Live demo](https://hixdxdalt.github.io/PriorityQueue-Visualizer/)**

An interactive visualization of a binary heap, the structure behind a priority queue, shown as both a tree and an array. Built with plain JavaScript, SVG and CSS, with no libraries.

## Features

- Add a random number, or type your own (0–99)
- Poll the root
- Switch between min-heap and max-heap (rebuilt with bottom-up heapify)
- Sliding swap animations with highlighted nodes and a caption for each step
- Play, pause, step forward and back, and adjust the speed
- Holds up to 31 items (5 tree levels)

## Run it

Download or clone this repository, then open `index.html` in a browser.

## How it works

The heap is stored in an array. For the item at index `i`:

| Relative    | Index               |
|-------------|---------------------|
| Parent      | `floor((i - 1) / 2)` |
| Left child  | `2i + 1`            |
| Right child | `2i + 2`            |

- **Add:** place the item at the end, then sift it up.
- **Poll:** remove the root, move the last item to the top, then sift it down.

Each operation records a list of snapshots, which the page plays back.

## Complexity

| Operation | Time     |
|-----------|----------|
| Peek      | O(1)     |
| Add       | O(log n) |
| Poll      | O(log n) |
| Heapify   | O(n)     |

These are the costs of the heap itself. Saving snapshots for the animation copies the array, which adds extra work.
