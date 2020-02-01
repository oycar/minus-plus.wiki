# State Records #

The following _Minus Plus_
formatted block demonstrates their format and usage.

```
## State-Records
## A scalar a, a = 0.3
<< a 0.3 >>

## A vector
## A[1] = 0.3
## A[2] = 0.4
## A[3]["key"] = "chess"
<< A
 1 0.3
 2 0.4
 3 key chess >>

## Alternative format for vector
## B["key"] = "value"
<< B key value >>

## A vector
## A[0][1] = 1.0
## A[0][2] = 0.9
## A[3][4] = 0.2
## The ^ symbol is a short hand indicating the previous line's key is repeated
<< A
0 1 1.0
^ 2 0.9
3 4 0.2 >>
```

If a key or value can be interpreted as a date it will be, otherwise its
literal value will be used. This implies that date formats must
be distinguishable from pure numbers, so formats like
*YYYYMMDD* are not suitable.

```
## Interpret the first key as a date if possible
<< A
2019-Mar-17 1 3.2
   ^        2 4.8
   ^        3 0.8 >>
```

A value can be adjusted by adding or subtracting the given value field;
so *+=* adds the specified value to the stored value, *-=* subtracts the
specified value.

```
## Adjusting a value
## A[4][2] += 0.3
## Before A[4][2] = 0.1
## After  A[4][2] = 0.4
<< A +=
4 2 0.3 >>

## Adjust an entire column of an array
## B[1][...] -= 0.2
<< B -=
1  12  0.2
^  14  0.2
^  77  0.2 >>
```

Finally an array can be cleared to empty by simply specifying the name alone,
and similarly a scalar set to be *NIL* by specifying its name alone.
```
## Clear array A
<< A >>

## Set scalar a to be NIL
<< a >>
```
