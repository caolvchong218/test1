# test1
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
