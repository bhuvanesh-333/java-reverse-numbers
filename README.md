# Java Reverse Number Program

A basic Java program that reverses the digits of an integer using a `while` loop.

## Problem

Given an integer (e.g., `1234`), reverse its digits to get the new number (e.g., `4321`) [web:1][web:8].

## How it works

- Extract the last digit using `num % 10`.
- Build the reversed number: `rev = rev * 10 + last_digit`.
- Remove the last digit: `num = num / 10`.
- Repeat until `num` becomes `0`.

## Code

```java
public class ReverseNumber {
    public static void main(String[] args) {
        int num = 1234, rev = 0;

        while (num != 0) {
            rev = rev * 10 + num % 10;
            num = num / 10;
        }

        System.out.println(rev); // Output: 4321
    }
}
How to run
Compile:

bash
javac ReverseNumber.java
Run:

bash
java ReverseNumber
Output:

text
4321
Use case
Learning basic loops and arithmetic in Java.

Practice for coding interviews (digit manipulation problems) [web:1][web:8].

text

### Optional extras (for your profile)

- Add this repo to a GitHub profile section like “Java Practice” or “Beginner Java Programs”.[2][1]
- You can later extend it (e.g., take input from user, handle negative numbers, or add JUnit tests) and update the README accordingly.[1][2]
