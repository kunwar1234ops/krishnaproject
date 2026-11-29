#include<stdio.h>
#include<stdlib.h>
int main(){
    int a[20] = {1, 2, 3, 5};
    int n = 5;
    int size = 4;
    int asum = 0;
    int esum = n * (n + 1) / (2);
    for(int i = 0; i < size; i++){
        asum = asum + a[i];
    }
    int missing = esum - asum;
    printf("misiing number = %d", missing);
}
