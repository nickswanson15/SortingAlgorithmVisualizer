# Sorting Algorithm Visualizer

[Open the visualizer](https://nickswanson15.github.io/SortingAlgorithmVisualizer/public/) · [How the animations work](https://nickswanson15.github.io/projects/sorting/)

Choose bubble sort, insertion sort, quicksort or merge sort. Adjust the number of bars and animation speed, then press **Sort**. **Generate** shuffles the values for a new run.

For a first comparison, use ten bars. Follow the right edge in bubble sort and the left edge in insertion sort. Each algorithm pauses at different points, so the animation duration depends on which steps the code chooses to show.

## Run locally

Serve the static files with `python3 -m http.server 8000 --directory public` and open `http://localhost:8000/`. The examples use plain JavaScript and CSS.

Built by [Nick Swanson](https://www.linkedin.com/in/nickswanson15).
