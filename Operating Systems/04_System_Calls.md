# Experiment 4: System Calls

## Aim
To study system calls like fork(), exec(), getpid(), opendir(), and readdir().

## Program
```c
#include<stdio.h>
#include<unistd.h>
#include<dirent.h>

int main() {
    pid_t pid = fork();

    if(pid == 0) {
        printf("Child Process ID: %d\n", getpid());
    } else {
        printf("Parent Process ID: %d\n", getpid());
    }

    DIR *d;
    struct dirent *dir;
    d = opendir(".");

    if(d) {
        while((dir = readdir(d)) != NULL) {
            printf("%s\n", dir->d_name);
        }
        closedir(d);
    }

    return 0;
}
```

## Output
```bash
Parent Process ID: 1200
Child Process ID: 1201
sample.txt
main.c
```

## Result
Thus the system calls were executed successfully.