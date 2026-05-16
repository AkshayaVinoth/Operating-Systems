# Experiment 2: Shell Script

## Aim
To perform arithmetic operations and check leap year using shell scripting.

## Program 1: Arithmetic Operations
```bash
echo "Enter two numbers"
read a b
echo "Addition = $(($a+$b))"
echo "Subtraction = $(($a-$b))"
echo "Multiplication = $(($a*$b))"
echo "Division = $(($a/$b))"
```

## Output
```bash
Enter two numbers
10 5
Addition = 15
Subtraction = 5
Multiplication = 50
Division = 2
```

## Program 2: Leap Year Check
```bash
echo "Enter year"
read y

if [ $(($y % 4)) -eq 0 ]
then
    echo "Leap Year"
else
    echo "Not a Leap Year"
fi
```

## Output
```bash
Enter year
2024
Leap Year
```

## Result
Thus the shell scripting programs were executed successfully.