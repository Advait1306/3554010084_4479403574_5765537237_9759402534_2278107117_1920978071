# CSCI-570 Fall 2026 Final Project: Sequence Alignment

**Team (USC IDs):** 3554010084, 4479403574, 5765537237, 9759402534, 2278107117, 1920978071
**Language:** Python 3 (standard library only: `sys`, `time`, `resource`)

## Summary

This submission implements the two solutions to the Sequence Alignment problem described in the project:

| Program | Approach | Time | Memory |
|---|---|---|---|
| `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_basic.py` | Bottom-up dynamic programming over the full (m+1) x (n+1) table, followed by a traceback | O(mn) | O(mn) |
| `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_efficient.py` | Divide and conquer combined with DP (Hirschberg-style) | O(mn) | O(m+n) |

Both programs:

- Read the input file and generate the two strings with the insertion procedure from the project description (string generation, the algorithm and output writing are all in one file).
- Use the hardcoded gap penalty delta = 30 and the mismatch costs alpha from the project description.
- Print nothing to the screen and write exactly 5 lines to the output file:
  1. Cost of the alignment (integer)
  2. First string alignment (A, C, G, T, `_` for a gap)
  3. Second string alignment
  4. Time in milliseconds (float)
  5. Memory in kilobytes (float)

### Memory-efficient algorithm

`3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_efficient.py` splits X in half. It computes the costs of aligning the first half of X with every prefix of Y (forward pass) and the second half of X with every suffix of Y (backward pass on the reversed strings). Each pass keeps only two rows of the DP table. It then chooses the split point k in Y that minimizes the sum of the two costs, recurses on the two halves, and joins the results.

**Base-case threshold:** when a subproblem has m + n <= 256 (or one string has length <= 1), it is solved with the basic DP instead of recursing further. The justification is in Summary.pdf.

### Measurement

- **Time:** `time.time()` around the alignment call, converted to milliseconds.
- **Memory:** peak resident memory from `resource.getrusage(RUSAGE_SELF).ru_maxrss`, as the project hints recommend. On Linux this is already in KB. On macOS it is in bytes and the code converts it to KB. The value includes the Python interpreter's own baseline (about 9 MB on Linux, about 14 MB on macOS).
- The results in Summary.pdf were measured on macOS (Apple Silicon). Absolute numbers on Linux will differ slightly, but the trends are the same.

## How to run

Requirements: Python 3.9 or newer (`python3 --version`). No packages to install.

From inside the submission folder:

```bash
chmod +x 3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_basic.sh 3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_efficient.sh        # only if the scripts are not already executable
./3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_basic.sh input.txt output.txt
./3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_efficient.sh input.txt output.txt
```

Equivalent direct commands:

```bash
python3 3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_basic.py input.txt output.txt
python3 3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_efficient.py input.txt output.txt
```

The output file is created if it does not exist.

### Expected behaviour on the provided files

- Sample test cases 1-5: both programs produce the expected minimum costs (1296, 1128, 1980, 60, 63996).
- All 15 files in `Datapoints/`: the basic and efficient programs give identical costs.
- Approximate running times (Linux): every datapoint finishes within about 1 second. Sample input5 (4,096 characters per string) takes about 2-3 s with `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_basic.py` and about 4-5 s with `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_efficient.py`. The largest input allowed for the efficient version (20,000 + 20,000) takes about 2 minutes and about 13 MB of peak memory.

## Files in the submission

| File | Description |
|---|---|
| `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_basic.py` | Basic DP solution |
| `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_efficient.py` | Memory-efficient divide-and-conquer solution |
| `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_basic.sh` | Runs `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_basic.py` with the two arguments |
| `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_efficient.sh` | Runs `3554010084_4479403574_5765537237_9759402534_2278107117_1920978071_efficient.py` with the two arguments |
| `Summary.pdf` | Datapoints table, the two graphs with analysis, the base-case threshold, contributions and AI acknowledgment |
