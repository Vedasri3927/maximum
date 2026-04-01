#include <stdio.h>
int main() {
    int a, b, c, max;
      printf(“25331A05D6\n”);
    scanf("%d %d %d", &a, &b, &c);
    max = (a > b && a > c) ? a : (b > c ? b : c);
    printf("Largest = %d", max);
    return 0;
}
