# protoNEW
C language program to find the duplicate values among list

#include <stdio.h>

int main() {
    int n[] = {3, 6, 8, 3, 2, 8, 1};
    int i, j;
    printf("Duplicates:- ");
    for(i = 0; i < 7; i++) {
        for(j = i + 1; j < 7; j++) {
            if(n[i] == n[j]) {
                printf("%d ", n[i]);
                break;
            }
        }
    }
    return 0;
}
