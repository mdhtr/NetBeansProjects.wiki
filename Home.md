Welcome to the NetBeansProjects wiki!

# LeetCode

Some solved problems from leetcode.com

# JavaHW_01

##The exercise: 

Create the following classes with a common ancestor:

MyTriangle

* -v1: MyPoint
* -v2: MyPoint
* -v3: MyPoint
* +MyTriangle(x1: int, y1: int, x2: int, y2: int, x3: int, y3: int)
* +MyTriangle(v1: MyPoint, v2: MyPoint, v3: MyPoint)
* +toString(): String
* +getArea(): double
* +getPerimeter(): double

MyCircle

* -center: MyPoint
* -radius: int
* +MyCircle(x: int, y: int, radius: int)
* +MyCircle(center: MyPoint, radius: int)
* +getCenter(): MyPoint
* +setCenter(center: MyPoint): void
* +toString(): String
* +getArea(): double
* +getPerimeter(): double

# JavaHW_02

## The exercise: 

Create the following program:

Acceptance Specification

This program should 

Given a simple mathematical expression from the command line: 

    java SimpleExpression 12 + 8

When executed, 

Then return the result to the command line: 

    Result: 20

# JavaHW_03

## Exercise One:

### Preparations:

Reproduce the code from the slides of the Kata that was presented to the class.

The Kata was an ideal solution to the JavaHW_02 exercise, until the V2 version with Factory and Builder Patterns in use.

### The exercise:

Scale the SimpleExpressionEvaluator to read from and write to a file.

## Exercise Two:

Do the BowlingGameKata