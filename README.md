# 矩阵乘法与转置 · Java 练习

这是一份用三重循环练习矩阵运算的代码草稿。先算矩阵乘积，再尝试把内积中间隔为 `k` 的项改成减法，最后按转置后的顺序输出。

## 从内积看符号

对一个乘积项，先加上它，再减去它的两倍，就能把正号改成负号。例如，想把第二项改成减法，可以写成

$$
a_1 b_1 + a_2 b_2 + a_3 b_3 - 2 a_2 b_2
= a_1 b_1 - a_2 b_2 + a_3 b_3.
$$

## 读代码时可以检查什么

- 如果第一个矩阵是 `n × m`，第二个矩阵的输入循环应该读几行、几列？
- 数学里的第 `k` 项在 Java 数组中下标是多少？`k` 为零时，循环会怎样？
- 转置前是否已经算完所有行？从 `double` 转成 `int` 会丢掉什么？

下方保留原始练习。数组下标和循环边界仍待修正，直接运行有越界风险。

<details>
<summary>查看原始 Java 草稿</summary>

```java
import java.util.Scanner;

public class Matrix {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        int m = in.nextInt();
        int p = in.nextInt();
        int k = in.nextInt();
        double[][][] mat = new double[4][1000][1000];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                mat[0][i][j] = in.nextDouble();
            }
        }
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                mat[1][i][j] = in.nextDouble();
            }
        }
        double[][] ans = new double[n][p];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < p; j++) {
                for (int q = 0; q < m; q++) {
                    ans[i][j] += mat[0][i][q] * mat[1][q][j];
                }
                for (int q = k; q <= m; q += k) {
                    ans[i][j] -= 2 * mat[0][i][q] * mat[1][q][j];
                }
            }
            int[][] ansT = new int[p][n];
            for (int g = 1; g <= p; g++) {
                for (int f = 1; f <= n; f++) {
                    ansT[g][f] = (int) ans[f][g];
                    System.out.print(ansT[g][f]);
                }
                System.out.println("\n");
            }
        }
    }
}
```

</details>
