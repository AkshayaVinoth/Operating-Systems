# Experiment 5: CPU Scheduling Algorithms

## Aim
To implement FIFO, SJF, Priority, and Round Robin scheduling algorithms.

## FIFO Program (C)
```c
#include<stdio.h>

int main() {
    int bt[3]={5,3,8}, wt[3], tat[3];
    wt[0]=0;

    for(int i=1;i<3;i++)
        wt[i]=wt[i-1]+bt[i-1];

    for(int i=0;i<3;i++) {
        tat[i]=wt[i]+bt[i];
        printf("P%d WT=%d TAT=%d\n",i+1,wt[i],tat[i]);
    }

    return 0;
}
```

## Output
```bash
P1 WT=0 TAT=5
P2 WT=5 TAT=8
P3 WT=8 TAT=16
```

## Result
Thus the CPU scheduling algorithms were implemented successfully.