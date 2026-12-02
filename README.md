# Digit-product cycles

[简体中文](README.zh-CN.md)

At each step, multiply the decimal digits of the current positive integer and multiply the result by any integer from 1 to a prescribed cap. The multiplier may change from step to step. This project determines the largest integer that can return to itself after at least one step.

For every positive integer cap, the proof bounds the digit length of all cycle entries and counts the candidate digit products exactly. It then characterizes the integers on cycles by reachability in a finite directed graph. This gives an exact algorithm and a witness cycle for each cap.

The certified table covers caps 1 through 50. At caps 11 and 12 the maximum is 139,968. At cap 13 the maximum is 1,886,976. [Full proof and table](proofs/digit-product-cycles.md)

## Reproduce the results

From the repository root, run the standard-library Python program.

```sh
python code/verify_digit_product_cycles.py 50
```

Pass another positive integer to compute all maxima through that cap. Each output row includes multipliers that take the reported maximum back to itself. [Verification program](code/verify_digit_product_cycles.py)

[Public mathematics catalog](https://github.com/puzi12138/math-research)
