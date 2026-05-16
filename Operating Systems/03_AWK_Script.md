# Experiment 3: Text Processing using AWK Script

## Aim
To process text using AWK scripts.

## Program 1: Employee Average Pay
```bash
awk '{sum+=$2} END {print "Average Pay =",sum/NR}' employee.txt
```

## Sample Input
```text
Ram 1000
Sam 2000
John 3000
```

## Output
```bash
Average Pay = 2000
```

## Program 2: Examination Result
```bash
awk '$2>=50 {print $1,"Pass"} $2<50 {print $1,"Fail"}' marks.txt
```

## Sample Input
```text
Arun 70
Bala 40
```

## Output
```bash
Arun Pass
Bala Fail
```

## Result
Thus the AWK scripts were executed successfully.