# adventofcode

## Problem Description

Your goal is to count how many of these reports are safe. A report is safe if all of the following are true:
For example:
```
7 6 4 2 1 → safe (decreasing + differences 1–2).

1 2 7 8 9 → unsafe (jump 2→7 is too big).

1 3 6 7 9 → safe (increasing + diff within 1–3)
```

```
function isSafeReport(levels) {
  if (levels.length < 2) return false;

  // check differences and collect if positive or negative
  let diffs = [];
  for (let i = 0; i < levels.length - 1; i++) {
    const diff = levels[i + 1] - levels[i];

    // must be at least 1 up or down, and at most 3
    if (Math.abs(diff) < 1 || Math.abs(diff) > 3) {
      return false;
    }
    diffs.push(diff);
  }

  // check if all diffs are positive or all are negative
  const allPositive = diffs.every(d => d > 0);
  const allNegative = diffs.every(d => d < 0);

  return allPositive || allNegative;
}

function countSafeReports(input) {
  return input
    .trim()
    .split("\n")
    .map(line => line.trim().split(/\s+/).map(Number))
    .filter(isSafeReport)
    .length;
}
```

## How to Solve It

To solve this puzzle:

Read each report line and convert into an array of numbers.

Compute adjacent differences between elements.

Ensure every adjacent difference is between 1 and 3 (inclusive).

Check that all differences are either positive (strictly increasing) or all negative (strictly decreasing).

Count how many reports pass both checks
