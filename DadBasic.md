DadBasic is an imperative programming language where the basic keywords are replaced with quotes from Chris Molloy. Parsing is done with [Parboiled](https://github.com/sirthias/parboiled) and [ASM](http://asm.ow2.org/) is used to generate the Java bytecode.

## Main method
Every DadBasic program must have a main method. The form is:
```
FRONT ROWS TAKE AIM!
[statements]
I'LL GO WASH THE DISHES
```
The simplest possible DadBasic program that does nothing


```
FRONT ROWS TAKE AIM!
I'LL GO WASH THE DISHES
```

## Statements

### Printing
The statement `WHAT A DAG` is used to print strings or variables.
Printing a string
```
WHAT A DAG "happy families are all alike"
```
Printing a variable
```
WHAT A DAG myvar
```

### Declaring variables
The only variable type in DadBasic is a 16bit signed integer. A value must be given to the variable when it is declared.
```
HELLO CHRIS MOLLOY SPEAKING variablename
LOOK AT THIS JOKER initialvalue
```
The "macros" `@NOT REALLY` and `@YES` correspond to the values 0 and 1

Initialising two variables with the values of 0 and 1
```
HELLO CHRIS MOLLOY SPEAKING varFalse
LOOK AT THIS JOKER @NOT REALLY
HELLO CHRIS MOLLOY SPEAKING varTrue
LOOK AT THIS JOKER @YES
```

### Assigning variables
Variable assignment is done using the pattern
```
WHAT A HARD CASE myvar
YOU CRACK ME UP firstOperand
[operations]
I'VE EATEN TOO MUCH
```
The `YOU CRACK ME UP` sets a value on the top of the stack. The rest of the operations always apply to the current value of the stack which is finally assigned to the `myvar` variable.

#### Arithmetic operations
Plus
```
MUTOR operand
```
Minus
```
LITTLE RATBAG operand
```
Multiplication
```
PARENTAL UNITS operand
```
Division
```
GET OUT OF HERE operand
```

All the arithmetic operations have the same precedence.

**Example** `a = (4 + b) * 2`

```
WHAT A HARD CASE a
YOU CRACK ME UP 4
MUTOR b
PARENTAL UNITS 2
I'VE EATEN TOO MUCH
```

#### Logical operations

True statements result the value of 1 and false statements the value of 0.

Equal to
```
NOW WHAT DOES THIS REMIND YOU OF operand
```
Greater than
```
TASTIER THAN operand
```
Or
```
NASE BLASEN operand
```
And
```
AND operand
```

**Example** `a = (b + 5) > c`
```
WHAT A HARD CASE a
YOU CRACK ME UP b
MUTOR 5
TASTIER THAN c
I'VE EATEN TOO MUCH
```
**Example** `a = (b || c) && d`
```
WHAT A HARD CASE a
YOU CRACK ME UP b
NASE BLASEN c
AND d
I'VE EATEN TOO MUCH
```

### Condition statements
The condition branch is executed if the value is anything other than 0.
#### If
`if (value) [statements]`
```
IMAGINE IF value
[statements]
I'M JUST GOING TO HAVE A FIVE MINUTE NAP
```
#### If Else
`if (value) [statements] else [statements]`
```
IMAGINE IF value
[statements]
OTHERWISE THERE WILL BE A CONSEQUENCE
[statements]
I'M JUST GOING TO HAVE A FIVE MINUTE NAP
```

**Example**
```
if(a) print "a is true"
else print "a is not true"
```
```
IMAGINE IF a
WHAT A DAG "a is true"
OTHERWISE THERE WILL BE A CONSEQUENCE
WHAT A DAG "a is not true"
I'M JUST GOING TO HAVE A FIVE MINUTE NAP
```

**Example** The value of the condition statement must be calculated beforehand
`if(a > b) print "a is greater than b"`
```
WHAT A HARD CASE result
YOU CRACK ME UP a
TASTIER THAN b
I'VE EATEN TOO MUCH
IMAGINE IF result
WHAT A DAG "a is greater b"
I'M JUST GOING TO HAVE A FIVE MINUTE NAP
```
#### While
```
WHILE value
[statements]
JUST ONE MORE GAME OF CIV
```
**Example** A full program printing numbers 1-10
```
FRONT ROWS TAKE AIM!
HELLO CHRIS MOLLOY SPEAKING isLessThan10
LOOK AT THIS JOKER @YES
HELLO CHRIS MOLLOY SPEAKING n
LOOK AT THIS JOKER 0
WHILE isLessThan10
WHAT A HARD CASE n
YOU CRACK ME UP n
MUTOR 1
I'VE EATEN TOO MUCH
WHAT A DAG n
WHAT A HARD CASE isLessThan10
YOU CRACK ME UP 10
TASTIER THAN n
I'VE EATEN TOO MUCH
JUST ONE MORE GAME OF CIV
I'LL GO WASH THE DISHES
```

## Methods
Methods must be defined outside the main method. The method arguments are defined with `I DIDN'T CATCH THAT arg`. The one-liner must be added for each argument separately. `RIGHTO` at the end of the "method declaration" indicates the method is non-void. `HERE YOU GO` is the keyword for RETURN and it can take an operand depending whether the method is void or not.

A void method
```
CONSTRUCTION STARTED methodName
[Statements]
I'M STUFFED
```

A non-void method that takes two parameters
```
CONSTRUCTION STARTED methodName
I DIDN'T CATCH THAT arg1
I DIDN'T CATCH THAT arg2
RIGHTO
[Statements]
I'M STUFFED
```

## Feature examples
More examples can be found from the [test package] (http://github.com/whamtet/DadBasic/tree/master/src/test/scala/org/dadbasic)

### Printing squares from 1 to 10
```
FRONT ROWS TAKE AIM!
HELLO CHRIS MOLLOY SPEAKING limit
LOOK AT THIS JOKER 10
HELLO CHRIS MOLLOY SPEAKING index
LOOK AT THIS JOKER 1
HELLO CHRIS MOLLOY SPEAKING squared
LOOK AT THIS JOKER 1
HELLO CHRIS MOLLOY SPEAKING loop
LOOK AT THIS JOKER @YES
WHILE loop
WHAT A HARD CASE squared
YOU CRACK ME UP index
PARENTAL UNITS index
I'VE EATEN TOO MUCH
WHAT A DAG squared
WHAT A HARD CASE loop
YOU CRACK ME UP limit
TASTIER THAN index
I'VE EATEN TOO MUCH
WHAT A HARD CASE index
YOU CRACK ME UP index
MUTOR 1
I'VE EATEN TOO MUCH
JUST ONE MORE GAME OF CIV
I'LL GO WASH THE DISHES
```
### Declaring a modulo function and using it from the main method
```
FRONT ROWS TAKE AIM!
HELLO CHRIS MOLLOY SPEAKING result1
LOOK AT THIS JOKER 0
HELLO CHRIS MOLLOY SPEAKING result2
LOOK AT THIS JOKER 0
HELLO CHRIS MOLLOY SPEAKING result3
LOOK AT THIS JOKER 0
HELLO CHRIS MOLLOY SPEAKING result4
LOOK AT THIS JOKER 0
KIDS LOOK OUT THE WINDOW result1
PASS ME THE VEGETABLE MATTER modulo 9 4
WHAT A DAG result1
KIDS LOOK OUT THE WINDOW result2
PASS ME THE VEGETABLE MATTER modulo 4795 87
WHAT A DAG result2
KIDS LOOK OUT THE WINDOW result3
PASS ME THE VEGETABLE MATTER modulo 3978 221
WHAT A DAG result3
KIDS LOOK OUT THE WINDOW result4
PASS ME THE VEGETABLE MATTER modulo 5559 345
WHAT A DAG result4
I'LL GO WASH THE DISHES

CONSTRUCTION STARTED modulo
I DIDN'T CATCH THAT dividend
I DIDN'T CATCH THAT divisor
RIGHTO
HELLO CHRIS MOLLOY SPEAKING quotient
LOOK AT THIS JOKER 0
HELLO CHRIS MOLLOY SPEAKING remainder
LOOK AT THIS JOKER 0
HELLO CHRIS MOLLOY SPEAKING product
LOOK AT THIS JOKER 0
WHAT A HARD CASE quotient
YOU CRACK ME UP dividend
GET OUT OF HERE divisor
I'VE EATEN TOO MUCH
WHAT A HARD CASE product
YOU CRACK ME UP divisor
PARENTAL UNITS quotient
I'VE EATEN TOO MUCH
WHAT A HARD CASE remainder
YOU CRACK ME UP dividend
LITTLE RATBAG product
I'VE EATEN TOO MUCH
HERE YOU GO remainder
I'M STUFFED
```

### FizzBuzz Implementation
https://gist.github.com/georg/9224355
