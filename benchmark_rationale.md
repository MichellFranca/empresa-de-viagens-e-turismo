# Performance Benchmark Rationale

## Objective
The goal is to optimize the CSS loading strategy by replacing `@import` statements in `css/style.css` with `<link>` tags in the HTML files.

## Measurement Challenges
In this static site environment without a full browser and network simulation, it is not possible to empirically measure the "waterfall" improvement. The key benefit of this optimization is the parallelization of CSS downloads.
- **@import**: Causes sequential blocking. The browser must download and parse `style.css` before it discovers the `@import` rules, and then it downloads those files. If those files have nested imports, it chains further.
- **<link>**: Allows the browser's preload scanner to discover all stylesheets immediately and download them in parallel.

## Expected Improvement
While we cannot produce a chart showing the reduced "First Paint" or "Load Time" here, the theoretical improvement is well-established. By flattening the dependency graph:
1.  We remove one round-trip time (RTT) for discovering the stylesheets.
2.  We enable parallel downloading of all 9 CSS files.

## Verification
We will verify correctness by ensuring all files are correctly linked and that the visual styles remain applied (via code inspection as visual regression testing is not available).
