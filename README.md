# Boolean Algebra Activity

## 1. Simplify the Boolean Expression

Given:

F = A'B'C' + A'B'C + A'BC + AB'C + ABC'

Group the first two terms:

F = A'B'(C' + C) + A'BC + AB'C + ABC'

Since C' + C = 1:

F = A'B' + A'BC + AB'C + ABC'

Group the last two terms with A:

F = A'B' + A'BC + A(B'C + BC')

So the simplified expression is:

F = A'B' + A'BC + AB'C + ABC'

Another simplified form is:

F = A'B' + A'C + AB'C + ABC'

## 2. Motion-Sensing Light System

Inputs:

m = motion sensed
t = test mode

Output:

i = illuminate lamp

The lamp turns on if:

Motion is sensed and test mode is off: mt'
Test mode is on and no motion is sensed: tm'
Test mode is on and motion is sensed: tm

Original Boolean expression:

i = mt' + tm' + tm

Simplify:

i = mt' + t(m' + m)

Since m' + m = 1:

i = mt' + t

Using the Boolean rule x + yz = x + z:

i = t + m

Final simplified expression:

i = m + t

This means the lamp turns on whenever motion is sensed or test mode is on.

## 3. Flowchart Description

Start
↓
Read the Boolean expression
↓
Identify matching terms
↓
Use Boolean algebra rules such as X + X' = 1
↓
Combine and simplify terms
↓
Write the final simplified expression
↓
End

## 4. Challenges

One challenge I had was making sure I grouped the correct Boolean terms together. Some terms looked very similar, so I had to carefully compare each variable and its complement. Another challenge was remembering which Boolean algebra rules to apply, especially when simplifying expressions with both normal and complemented variables. After working through the steps slowly, the simplification became easier to understand.
