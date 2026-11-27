# Algorithm Visualizer

Watch sorting algorithms work, one swap at a time. Pick an algorithm, set how many bars to sort and how fast,
and the chart animates every step until the bars are in order.

One of my first React projects, from 2023. My newer work is at [imonyousuf.com](https://imonyousuf.com).

## What it does

- **Four algorithms:** bubble sort, selection sort, insertion sort and quick sort.
- **Adjustable size:** a slider sets how many values are sorted.
- **Adjustable speed:** a second slider sets the delay between steps.
- **Remembers your setup:** the data, size, speed and chosen algorithm are saved in the browser, so a reload
  brings back the same chart.

## How it's built

- **React 18** with hooks for the chart and controls.
- **Redux** tracks whether a sort is running, so the controls lock while it animates.
- **Each algorithm is an async function** in `src/algorithms/` that updates the chart after every comparison
  or swap and waits for the chosen delay.
- **Sass and Bootstrap** for layout and styling, **Vite** for the dev server and build.

## Run it

```bash
npm install
npm run dev
```

Then open the address Vite prints, usually http://localhost:5173.
