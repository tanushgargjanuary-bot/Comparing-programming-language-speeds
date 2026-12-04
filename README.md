# Language Speed Atlas

A responsive, dependency-free educational webpage comparing 20 programming languages, runtimes and execution targets—from high-level languages to machine code.

## 🌐 View the website

**[Open the webpage in your browser](https://htmlpreview.github.io/?https://github.com/tanushgargjanuary-bot/Comparing-programming-language-speeds/blob/main/index.html)**

GitHub Pages deployment is also configured through GitHub Actions. Once the first deployment completes, the permanent Pages address is: [Language Speed Atlas](https://tanushgargjanuary-bot.github.io/Comparing-programming-language-speeds/). Every push to `main` triggers a fresh deployment.

## Run locally

Open `index.html` in a browser. No build step, package manager or server is required.

## What it includes

- 20 searchable and filterable entries
- Qualitative performance tiers and categories
- Explanations of execution models and common use cases
- Responsive dark dashboard layout
- Clear warning that the page is not a benchmark leaderboard

## Accuracy and methodology

This project intentionally does **not** assign invented benchmark scores or claim a universal fastest-to-slowest ordering. The performance indicator is a qualitative description of typical performance potential under suitable implementations—not a measured score.

Comparisons depend on:
- Workload and algorithm
- Compiler, flags and runtime implementation
- JIT warm-up and garbage collection
- Data layout, memory access and libraries
- CPU/GPU architecture and operating environment

Some entries are not directly comparable general-purpose languages:
- **WebAssembly** is a portable compilation target.
- **x86-64 / ARM64 Assembly** are instruction-set assembly languages.
- **Machine code** is the encoded instruction stream, not a practical source language.
- **CUDA C++** targets parallel execution on NVIDIA GPUs and can only be meaningfully compared on suitable parallel workloads.

For a genuine quantitative comparison, define one benchmark suite, use equivalent algorithms, publish source code and compiler/runtime versions, run repeated measurements on documented hardware, and report variance as well as throughput/latency.

## Structure

- `index.html` — page structure
- `styles.css` — visual design and responsive layout
- `app.js` — language dataset, filtering and rendering

## License

MIT
