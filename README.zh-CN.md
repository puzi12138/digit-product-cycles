# 数位乘积循环

[English](README.md)

每一步先求当前正整数的十进制各位数字之积，再乘以 1 到指定上限之间的任一整数。每一步都可重新选择乘数。本项目求至少一步后能回到自身的最大整数。

对每个正整数乘数上限，证明先界定循环中各整数的位数，并精确计算候选数字乘积的数量，再通过有限有向图的可达性判定哪些整数能出现在循环中。这给出了求最大值并构造对应循环的精确算法。

结果表已核实乘数上限 1 至 50。上限 11 和 12 时，最大值均为 139,968。上限 13 时，最大值为 1,886,976。[完整证明与结果表](proofs/digit-product-cycles.zh-CN.md)

## 复算结果

在仓库根目录运行以下命令。程序仅使用 Python 标准库。

```sh
python code/verify_digit_product_cycles.py 50
```

可以传入任意正整数上限。程序输出到该上限为止的每个最大值，以及使它回到自身的一组乘数。[复核程序](code/verify_digit_product_cycles.py)

[公开数学课题目录](https://github.com/puzi12138/math-research/blob/main/README.zh-CN.md)
