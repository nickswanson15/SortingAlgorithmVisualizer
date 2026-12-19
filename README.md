# Sorting Algorithm Visualizer

[Open the visualizer](https://nickswanson15.github.io/SortingAlgorithmVisualizer/public/) · [How the animations work](https://nickswanson15.github.io/projects/sorting/)

Choose bubble sort, insertion sort, quicksort or merge sort. Adjust the number of bars and animation speed, then press **Sort**. **Generate** shuffles the values for a new run.

For a first comparison, use ten bars. Follow the right edge in bubble sort and the left edge in insertion sort. Each algorithm pauses at different points, so the animation duration depends on which steps the code chooses to show.

## What to watch

| Algorithm | Follow this part of the array | What the animation pauses for |
| --- | --- | --- |
| [Bubble sort](public/bubble.js) | The sorted suffix grows from the right | A pair of neighboring bars is out of order and about to swap |
| [Insertion sort](public/insertion.js) | A new value joins the sorted prefix | A bar is selected and larger values shift to the right |
| [Quicksort](public/quick.js) | The rightmost bar acts as the pivot in each partition | The scan compares bars with the pivot and places it between the partitions |
| [Merge sort](public/merge.js) | Small sorted ranges combine into larger ranges | The code copies the halves into temporary arrays before merging |

## How the bars work

Each page generates a shuffled set of heights in steps of five pixels. With eight bars, the heights run from 5 to 40 pixels. The sort reads and writes the bars’ CSS heights directly. The speed slider controls the requested delay at each pause, from 400 milliseconds down to zero.

A useful check is to set the size to **8**, press **Generate**, then **Sort**. The result should contain eight bars in increasing order with no duplicates. Repeat at **2** bars to check the smallest input. Generating a new array between runs can change the initial order, so elapsed time alone is a poor way to compare the algorithms.

## Run locally

Serve the static files with `python3 -m http.server 8000 --directory public` and open `http://localhost:8000/`. The examples use plain JavaScript and CSS.

Built by [Nick Swanson](https://www.linkedin.com/in/nickswanson15).
