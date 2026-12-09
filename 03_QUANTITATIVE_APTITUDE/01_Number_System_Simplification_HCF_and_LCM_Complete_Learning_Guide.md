# Number System, Simplification, HCF and LCM — Complete Learning Guide

**Target Exam:** ICAR Technical Assistant (T-3) & Senior Technical Assistant (T-4) Preliminary Examination (Paper-I)  
**Syllabus Section:** Quantitative Aptitude (Number Systems, Computation of Whole Numbers, Decimals, Fractions, Roots, HCF & LCM)  
**Last Updated:** 2026-12-08  

---

## 1. Topic Introduction & Practical Example

Imagine a Krishi Vigyan Kendra (KVK) receives three lots of certified wheat seed: **72 kg**, **108 kg**, and **144 kg**. The storekeeper wants to pack them into identical bags of the **largest possible equal weight** without mixing varieties. What weight should each bag hold? And if three irrigation pumps start together and beep every **12 min**, **18 min**, and **24 min**, when will they beep together again? The first question uses **HCF** (36 kg), and the second uses **LCM** (72 min). Number System, Simplification, and HCF–LCM form the foundation of all ICAR Paper-I arithmetic—mastering them saves crucial seconds across all 25 Quantitative Aptitude questions.

---

## 2. Learning Objectives

After completing this module, you will be able to:
- Classify numbers (natural, whole, integers, rational, irrational, prime, composite, co-prime) and use divisibility rules up to 13.
- Compute unit digits, remainders, fractions, decimals, square roots, and cube roots accurately.
- Apply the **VBODMAS** order of operations without sign or bracket traps.
- Solve HCF and LCM problems for integers, fractions, and remainder-based word problems using both traditional and shortcut methods.

---

## 3. Basic Concepts (Beginner to Exam Level)

- **Number Types:**
  - **Natural Numbers ($N$):** $1, 2, 3, 4, \dots$ (counting numbers).
  - **Whole Numbers ($W$):** $0, 1, 2, 3, \dots$ ($0$ + Natural numbers).
  - **Integers ($Z$):** $\dots, -2, -1, 0, 1, 2, \dots$.
  - **Prime Numbers:** Numbers $> 1$ with exactly two factors ($1$ and itself): $2, 3, 5, 7, 11, 13, 17, 19, 23, 29\dots$ Note: **$2$ is the only even prime**, and **$1$ is neither prime nor composite**.
  - **Co-prime Numbers:** Two numbers whose HCF is $1$ (e.g., $8$ and $15$, even though neither is prime).
- **Divisibility Rules:**
  - **By 2:** Last digit is even ($0, 2, 4, 6, 8$).
  - **By 3:** Sum of digits is divisible by $3$.
  - **By 4:** Last 2 digits are divisible by $4$.
  - **By 5:** Last digit is $0$ or $5$.
  - **By 6:** Divisible by both $2$ and $3$.
  - **By 8:** Last 3 digits are divisible by $8$.
  - **By 9:** Sum of digits is divisible by $9$.
  - **By 11:** Difference between sum of digits at odd places and even places is $0$ or a multiple of $11$.
- **VBODMAS Rule:** **V**inculum (bar $\overline{a-b}$) $\rightarrow$ **B**rackets `() -> {} -> []` $\rightarrow$ **O**f (multiplication) $\rightarrow$ **D**ivision $\rightarrow$ **M**ultiplication $\rightarrow$ **A**ddition $\rightarrow$ **S**ubtraction.
- **Decimals to Fractions:**
  - Terminating: $0.35 = \frac{35}{100} = \frac{7}{20}$.
  - Pure recurring: $0.\overline{7} = \frac{7}{9}$; $0.\overline{23} = \frac{23}{99}$.
  - Mixed recurring: $0.2\overline{7} = \frac{27 - 2}{90} = \frac{25}{90} = \frac{5}{18}$.

---

## 4. Important Formulas & Formula Explanations

| Concept | Formula | Explanation & Condition |
| :--- | :--- | :--- |
| **Division Algorithm** | $\text{Dividend} = (\text{Divisor} \times \text{Quotient}) + \text{Remainder}$ | $0 \le \text{Remainder} < \text{Divisor}$ |
| **HCF & LCM Product** | $\text{HCF}(a, b) \times \text{LCM}(a, b) = a \times b$ | Valid **only for two** positive integers $a$ and $b$. |
| **HCF of Fractions** | $\text{HCF}\left(\frac{a}{b}, \frac{c}{d}\right) = \frac{\text{HCF}(a, c)}{\text{LCM}(b, d)}$ | Fractions must first be in lowest (simplified) form. |
| **LCM of Fractions** | $\text{LCM}\left(\frac{a}{b}, \frac{c}{d}\right) = \frac{\text{LCM}(a, c)}{\text{HCF}(b, d)}$ | Fractions must first be in lowest (simplified) form. |
| **Sum of first $n$ Natural Nos.** | $S_n = \frac{n(n+1)}{2}$ | Starts from $1$: $1+2+\dots+n$. |
| **Sum of first $n$ Odd Nos.** | $S_{\text{odd}} = n^2$ | Example: $1+3+5+7 = 4^2 = 16$. |
| **Sum of first $n$ Even Nos.** | $S_{\text{even}} = n(n+1)$ | Example: $2+4+6 = 3 \times 4 = 12$. |
| **Sum of Squares** | $\sum n^2 = \frac{n(n+1)(2n+1)}{6}$ | $1^2 + 2^2 + \dots + n^2$. |

---

## 5. Step-by-Step Solved Problems

### Example 1: HCF & LCM Product
**Question:** The HCF and LCM of two numbers are $12$ and $360$ respectively. If one number is $60$, find the other number.  
- **Given:** $\text{HCF} = 12$, $\text{LCM} = 360$, First number $a = 60$.  
- **Formula:** $\text{HCF} \times \text{LCM} = a \times b$.  
- **Traditional Step-by-Step:**
  1. $12 \times 360 = 60 \times b$
  2. $4320 = 60b$
  3. $b = \frac{4320}{60} = 72$.  
- **Faster Exam Method:** Divide $360$ by $60$ first ($= 6$), then multiply by $12$: $6 \times 12 = 72$ (no large multiplication needed!).  
- **Final Answer:** **$72$**.

### Example 2: Unit Digit of Large Powers
**Question:** Find the unit digit of $237^{43}$.  
- **Given:** Base unit digit $= 7$, power $= 43$.  
- **Rule:** Unit digits repeat in cycles of $4$ (cyclicity of $7$ is $7, 9, 3, 1$).  
- **Step-by-Step:**
  1. Divide the power by $4$: $43 \div 4$ gives quotient $10$ and remainder $3$.
  2. Replace power with remainder $3$: $7^3 = 343$.
  3. Unit digit is $3$.  
- **Final Answer:** **$3$**.

### Example 3: Simplification with VBODMAS
**Question:** Simplify $48 \div 12 \times 3 + 5 - \overline{4 - 2}$.  
- **Step-by-Step:**
  1. Vinculum first: $\overline{4 - 2} = 2$.
  2. Division before multiplication (left to right): $48 \div 12 = 4$.
  3. Multiplication: $4 \times 3 = 12$.
  4. Addition & Subtraction: $12 + 5 - 2 = 15$.  
- **Final Answer:** **$15$**.

### Example 4: Square Root by Estimation
**Question:** Find $\sqrt{2304}$.  
- **Traditional (Prime Factorization):** $2304 = 2^8 \times 3^2 \Rightarrow \sqrt{2304} = 2^4 \times 3 = 16 \times 3 = 48$.  
- **Faster Exam Method:**
  1. Last digit is $4$, so root ends in $2$ or $8$.
  2. Ignore last two digits ($04$); remaining is $23$. Largest square $\le 23$ is $4^2 = 16$, so tens digit is $4$.
  3. Check $4 \times 5 = 20$. Since $23 > 20$, pick the larger unit digit ($8$). Answer: **$48$**.

---

## 6. Shortcuts & Mental Maths Techniques

1. **Squaring Numbers Ending in $5$:** For $65^2$, multiply $6 \times (6+1) = 42$ and append $25 \Rightarrow 4225$. (Why? $(10a+5)^2 = 100a(a+1)+25$.)
2. **Cube Root of Perfect Cubes (up to 6 digits):** Pair last 3 digits; unit digit gives root's unit digit ($1\leftrightarrow 1, 4\leftrightarrow 4, 5\leftrightarrow 5, 6\leftrightarrow 6, 9\leftrightarrow 9, 2\leftrightarrow 8, 3\leftrightarrow 7$). Remaining digits give tens digit! Example: $\sqrt[3]{19683}$ ends in $3 \Rightarrow 7$; $19$ lies between $2^3=8$ and $3^3=27 \Rightarrow 2$. Answer: $27$.
3. **Remainder Theorem Shortcut:** Remainder of $(a \times b) \div n$ equals $(\text{rem}(a \div n) \times \text{rem}(b \div n)) \div n$.
4. **Difference of Squares:** $a^2 - b^2 = (a+b)(a-b)$ simplifies $78^2 - 22^2 = 100 \times 56 = 5600$ in 2 seconds!

---

## 7. Common Mistakes & Examination Traps

- **Trap 1 (VBODMAS):** Doing `of` after `division`! Remember `of` has **higher priority** than `÷`. Thus $12 \div 3 \text{ of } 2 = 12 \div 6 = 2$ (NOT $4 \times 2 = 8$).
- **Trap 2 (Prime Numbers):** Counting $1$ as prime. Always remember: $1$ is neither prime nor composite.
- **Trap 3 (HCF × LCM for 3 numbers):** $\text{HCF} \times \text{LCM} = a \times b$ works **only for 2 numbers**, NOT 3 numbers.
- **Trap 4 (Cyclicity Remainder $0$):** If power is divisible by $4$ (remainder $0$), use power **$4$** (NOT $0$). Example: $3^{16}$ ends in $3^4 = 81 \rightarrow 1$.

---

## 8. Warm-Up Practice Exercises

1. Find the HCF of $\frac{2}{3}, \frac{4}{9}, \frac{8}{15}$. *(Ans: $\frac{2}{45}$)*
2. What is the unit digit of $452^{25}$? *(Ans: $2$)*
3. Convert $0.3\overline{6}$ into a fraction in lowest form. *(Ans: $\frac{11}{30}$)*
4. Find the smallest 4-digit number divisible by $12, 15, 18$. *(Ans: $1080$)*

---

## 9. 52 Exam-Oriented MCQs (`[Practice Question]`)

1. `[Practice Question]` Which of the following is NOT a prime number?
   (A) 91  (B) 61  (C) 71  (D) 31
2. `[Practice Question]` What is the sum of the first 20 natural numbers?
   (A) 190  (B) 210  (C) 200  (D) 220
3. `[Practice Question]` Find the unit digit of $213^{17}$.
   (A) 1  (B) 7  (C) 3  (D) 9
4. `[Practice Question]` Simplify: $36 \div 6 \text{ of } 2 + 4 \times 3$.
   (A) 30  (B) 18  (C) 24  (D) 15
5. `[Practice Question]` If the number $481*673$ is completely divisible by $9$, what is the smallest whole number in place of $*$?
   (A) 7  (B) 5  (C) 2  (D) 9
6. `[Practice Question]` Convert $0.\overline{45}$ into a fraction in its lowest form.
   (A) 9/20  (B) 5/11  (C) 45/99  (D) 4/9
7. `[Practice Question]` Find the HCF of $54, 72,$ and $90$.
   (A) 9  (B) 12  (C) 18  (D) 24
8. `[Practice Question]` Find the LCM of $12, 15, 20,$ and $30$.
   (A) 45  (B) 120  (C) 90  (D) 60
9. `[Practice Question]` The HCF and LCM of two numbers are $8$ and $160$ respectively. If one number is $32$, find the other number.
   (A) 40  (B) 36  (C) 48  (D) 64
10. `[Practice Question]` Find the HCF of $\frac{3}{4}, \frac{6}{7},$ and $\frac{9}{14}$.
    (A) 9/28  (B) 3/28  (C) 3/14  (D) 18/7
11. `[Practice Question]` Find the LCM of $\frac{2}{3}, \frac{4}{9},$ and $\frac{5}{6}$.
    (A) 20/9  (B) 10/3  (C) 20/3  (D) 1/18
12. `[Practice Question]` Evaluate: $\sqrt{1764} + \sqrt{900}$.
    (A) 68  (B) 76  (C) 74  (D) 72
13. `[Practice Question]` Find the cube root of $13824$.
    (A) 24  (B) 22  (C) 26  (D) 28
14. `[Practice Question]` A number when divided by $56$ leaves remainder $29$. What remainder will it leave when divided by $8$?
    (A) 3  (B) 5  (C) 4  (D) 7
15. `[Practice Question]` Which of the following numbers is divisible by $11$?
    (A) 543210  (B) 4823719  (C) 482394  (D) 123456
16. `[Practice Question]` What is the sum of the first 15 odd natural numbers?
    (A) 195  (B) 210  (C) 240  (D) 225
17. `[Practice Question]` Evaluate: $75^2 - 25^2$.
    (A) 5000  (B) 4500  (C) 5250  (D) 5500
18. `[Practice Question]` Four bells ring at intervals of $6, 8, 12,$ and $18$ seconds. If they ring together at 10:00:00 AM, when will they next ring together?
    (A) 10:01:00 AM  (B) 10:01:12 AM  (C) 10:01:24 AM  (D) 10:02:00 AM
19. `[Practice Question]` Find the greatest number that divides $62, 132,$ and $237$ leaving the same remainder in each case.
    (A) 25  (B) 45  (C) 35  (D) 55
20. `[Practice Question]` Find the least number which when divided by $12, 16, 24,$ and $36$ leaves remainder $7$ in each case.
    (A) 144  (B) 137  (C) 157  (D) 151
21. `[Practice Question]` The ratio of two numbers is $3 : 4$ and their HCF is $5$. Find their LCM.
    (A) 60  (B) 50  (C) 45  (D) 75
22. `[Practice Question]` Simplify: $0.04 \times 0.015$.
    (A) 0.06  (B) 0.0006  (C) 0.006  (D) 0.00006
23. `[Practice Question]` Which fraction is the largest among $\frac{3}{4}, \frac{5}{6}, \frac{7}{9}, \frac{11}{13}$?
    (A) 3/4  (B) 5/6  (C) 11/13  (D) 7/9
24. `[Practice Question]` Find the value of $\sqrt{0.0081}$.
    (A) 0.9  (B) 0.0009  (C) 0.009  (D) 0.09
25. `[Practice Question]` How many prime numbers exist between $1$ and $25$?
    (A) 9  (B) 8  (C) 10  (D) 11
26. `[Practice Question]` What is the unit digit of $(432)^{24} \times (125)^{19}$?
    (A) 2  (B) 0  (C) 5  (D) 8
27. `[Practice Question]` Simplify: $25 - [20 - \{10 - (7 - \overline{5 - 3})\}]$.
    (A) 8  (B) 12  (C) 10  (D) 14
28. `[Practice Question]` The product of two co-prime numbers is $117$. Their LCM is:
    (A) 1  (B) 13  (C) 39  (D) 117
29. `[Practice Question]` What is the smallest number by which $180$ must be multiplied to make it a perfect square?
    (A) 5  (B) 3  (C) 2  (D) 6
30. `[Practice Question]` What is the smallest number by which $675$ must be multiplied to make it a perfect cube?
    (A) 3  (B) 5  (C) 9  (D) 15
31. `[Practice Question]` Find the remainder when $2^{31}$ is divided by $5$.
    (A) 1  (B) 2  (C) 3  (D) 4
32. `[Practice Question]` Convert $0.1\overline{6}$ into a fraction.
    (A) 16/99  (B) 1/5  (C) 4/25  (D) 1/6
33. `[Practice Question]` Three containers hold $403$ L, $434$ L, and $465$ L of milk. What is the maximum capacity of a measuring vessel that can measure all three exactly?
    (A) 31 L  (B) 23 L  (C) 17 L  (D) 37 L
34. `[Practice Question]` Find the sum of the squares of the first 10 natural numbers.
    (A) 355  (B) 385  (C) 405  (D) 425
35. `[Practice Question]` If $x$ and $y$ are positive integers such that $3x + 7y$ is a multiple of $11$, then which of the following is also divisible by $11$?
    (A) 4x + 6y  (B) x + y + 4  (C) 4x - 9y  (D) 9x + 4y
36. `[Practice Question]` Evaluate: $\frac{0.75 \times 0.75 - 0.25 \times 0.25}{0.75 - 0.25}$.
    (A) 0.5  (B) 1.5  (C) 1.25  (D) 1.0
37. `[Practice Question]` Find the greatest 4-digit number completely divisible by $15, 25, 40,$ and $75$.
    (A) 9600  (B) 9400  (C) 9000  (D) 9800
38. `[Practice Question]` A student was asked to multiply a number by $\frac{3}{2}$, but divided it by $\frac{3}{2}$ instead. His result was $10$ less than the correct answer. Find the number.
    (A) 10  (B) 12  (C) 15  (D) 18
39. `[Practice Question]` What is the place value minus face value of $7$ in $65742$?
    (A) 700  (B) 699  (C) 693  (D) 707
40. `[Practice Question]` Evaluate: $\sqrt{1 + \frac{27}{169}} = 1 + \frac{x}{13}$. Find $x$.
    (A) 14  (B) 2  (C) 13  (D) 1
41. `[Practice Question]` How many numbers between $100$ and $300$ are divisible by $13$?
    (A) 16  (B) 15  (C) 14  (D) 17
42. `[Practice Question]` Find the value of $\frac{1}{2} + \frac{1}{6} + \frac{1}{12} + \frac{1}{20} + \frac{1}{30}$.
    (A) 4/5  (B) 5/6  (C) 6/7  (D) 7/8
43. `[Practice Question]` If $1^3 + 2^3 + \dots + 10^3 = 3025$, then find $2^3 + 4^3 + \dots + 20^3$.
    (A) 6050  (B) 12100  (C) 24200  (D) 30250
44. `[Practice Question]` What least number should be subtracted from $1936$ so that the remainder when divided by $9, 10, 15$ leaves $7$ in each case?
    (A) 37  (B) 43  (C) 41  (D) 39
45. `[Practice Question]` The sum of two numbers is $45$ and their difference is $\frac{1}{9}$ of their sum. Their LCM is:
    (A) 100  (B) 150  (C) 200  (D) 250
46. `[Practice Question]` Simplify: $\frac{3}{4} \text{ of } \frac{8}{9} \div \frac{2}{3}$.
    (A) 1/2  (B) 1  (C) 4/3  (D) 3/2
47. `[Practice Question]` Find the smallest 3-digit number divisible by $7$.
    (A) 101  (B) 103  (C) 105  (D) 107
48. `[Practice Question]` Evaluate: $\sqrt{42 + \sqrt{42 + \sqrt{42 + \dots \infty}}}$.
    (A) 6  (B) 21  (C) 8  (D) 7
49. `[Practice Question]` What is the unit digit of $7^{95} - 3^{58}$?
    (A) 4  (B) 0  (C) 6  (D) 8
50. `[Practice Question]` A trader has 3 oils of $48$ L, $64$ L, and $80$ L. He wants to fill them in equal tins of maximum capacity. How many tins are required in total?
    (A) 10  (B) 12  (C) 15  (D) 16
51. `[Practice Question]` What is the value of $999\frac{1}{7} + 999\frac{2}{7} + 999\frac{3}{7} + 999\frac{4}{7} + 999\frac{5}{7} + 999\frac{6}{7}$?
    (A) 5994  (B) 5999  (C) 5997  (D) 6000
52. `[Practice Question]` The number of factors of $72$ is:
    (A) 10  (B) 16  (C) 14  (D) 12

---

## 10. Answer Key with Detailed Solutions

1. **(A) 91** — $91 = 7 \times 13$, so it is composite. ($31, 61, 71$ are primes.)
2. **(B) 210** — $S_{20} = \frac{20 \times 21}{2} = 10 \times 21 = 210$.
3. **(C) 3** — Divide $17$ by $4$: remainder $= 1$. Unit digit $= 3^1 = 3$.
4. **(D) 15** — `of` first: $6 \text{ of } 2 = 12$. Then $36 \div 12 + 12 = 3 + 12 = 15$.
5. **(A) 7** — Sum of digits $= 4+8+1+*+6+7+3 = 29 + *$. Next multiple of $9$ is $36 \Rightarrow * = 36 - 29 = 7$.
6. **(B) 5/11** — $0.\overline{45} = \frac{45}{99} = \frac{5}{11}$.
7. **(C) 18** — $54 = 18 \times 3$, $72 = 18 \times 4$, $90 = 18 \times 5$; $\text{HCF}(3,4,5) = 1 \Rightarrow \text{HCF} = 18$.
8. **(D) 60** — $60$ is the smallest common multiple of $12, 15, 20,$ and $30$.
9. **(A) 40** — $\text{Other number} = \frac{\text{HCF} \times \text{LCM}}{32} = \frac{8 \times 160}{32} = 40$.
10. **(B) 3/28** — $\frac{\text{HCF}(3,6,9)}{\text{LCM}(4,7,14)} = \frac{3}{28}$.
11. **(C) 20/3** — $\frac{\text{LCM}(2,4,5)}{\text{HCF}(3,9,6)} = \frac{20}{3}$.
12. **(D) 72** — $\sqrt{1764} = 42$, $\sqrt{900} = 30$; $42 + 30 = 72$.
13. **(A) 24** — Ends in $4 \rightarrow 4$; $13$ lies between $2^3=8$ and $3^3=27 \rightarrow 2$. Answer: $24$.
14. **(B) 5** — Since $56$ is divisible by $8$, divide remainder $29$ by $8$: $29 = 8 \times 3 + 5 \Rightarrow 5$.
15. **(C) 482394** — Odd places from right: $4+3+8=15$; Even places: $9+2+4=15$; Difference $= 15 - 15 = 0$ (divisible by $11$).
16. **(D) 225** — Sum of first $n$ odd numbers $= n^2 = 15^2 = 225$.
17. **(A) 5000** — $(75+25)(75-25) = 100 \times 50 = 5000$.
18. **(B) 10:01:12 AM** — $\text{LCM}(6,8,12,18) = 72$ sec $= 1$ min $12$ sec $\Rightarrow$ 10:01:12 AM.
19. **(C) 35** — Same remainder $\Rightarrow \text{HCF}(132-62, 237-132, 237-62) = \text{HCF}(70, 105, 175) = 35$.
20. **(D) 151** — $\text{LCM}(12,16,24,36) = 144$; $144 + 7 = 151$.
21. **(A) 60** — Numbers are $3\times 5 = 15$ and $4\times 5 = 20$. $\text{LCM}(15,20) = 60$.
22. **(B) 0.0006** — $4 \times 15 = 60$; total decimal places $= 2 + 3 = 5 \Rightarrow 0.00060 = 0.0006$.
23. **(C) 11/13** — $3/4 = 0.75$, $5/6 \approx 0.833$, $7/9 \approx 0.778$, $11/13 \approx 0.846$ (largest).
24. **(D) 0.09** — $\sqrt{81} = 9$; half of 4 decimal places $= 2 \Rightarrow 0.09$.
25. **(A) 9** — Primes: $2, 3, 5, 7, 11, 13, 17, 19, 23$ (total $9$).
26. **(B) 0** — $432^{24}$ is even and $125^{19}$ ends in $5$; even $\times 5$ always ends in $0$.
27. **(C) 10** — $\overline{5-3}=2$; $(7-2)=5$; $\{10-5\}=5$; $[20-5]=15$; $25-15=10$.
28. **(D) 117** — HCF of co-primes is $1$, so $\text{LCM} = \frac{117}{1} = 117$.
29. **(A) 5** — $180 = 2^2 \times 3^2 \times 5^1$; multiply by $5$ to pair $5$.
30. **(B) 5** — $675 = 3^3 \times 5^2$; multiply by $5$ to make $5^3$.
31. **(C) 3** — $2^4 = 16 \equiv 1 \pmod 5$. $2^{31} = (2^4)^7 \times 2^3 \equiv 1^7 \times 8 \equiv 3 \pmod 5$.
32. **(D) 1/6** — $0.1\overline{6} = \frac{16 - 1}{90} = \frac{15}{90} = \frac{1}{6}$.
33. **(A) 31 L** — $\text{HCF}(403, 434, 465)$: differences $434-403 = 31$, $465-434 = 31$; $31$ divides all three ($31\times 13, 31\times 14, 31\times 15$).
34. **(B) 385** — $\frac{10 \times 11 \times 21}{6} = 5 \times 11 \times 7 = 385$.
35. **(C) 4x - 9y** — Let $x=4, y=3$: $3(4)+7(3) = 33$ (divisible by $11$). Check $4(4)-9(3) = 16-27 = -11$ (divisible by $11$)! More generally: $5(3x+7y) - 11(x+4y) = 4x-9y$.
36. **(D) 1.0** — Using $\frac{a^2 - b^2}{a - b} = a + b$: $0.75 + 0.25 = 1.0$.
37. **(A) 9600** — $\text{LCM}(15,25,40,75) = 600$. Greatest 4-digit multiple of $600$: $9999 \div 600 = 16$ remainder $399 \Rightarrow 600 \times 16 = 9600$.
38. **(B) 12** — $\frac{3}{2}x - \frac{2}{3}x = 10 \Rightarrow \frac{5}{6}x = 10 \Rightarrow x = 12$.
39. **(C) 693** — Place value of $7$ in $65742$ is $700$; face value is $7$; $700 - 7 = 693$.
40. **(D) 1** — $\sqrt{\frac{196}{169}} = \frac{14}{13} = 1 + \frac{1}{13} \Rightarrow x = 1$.
41. **(A) 16** — First multiple $>100$ is $104$ ($13\times 8$); last $<300$ is $299$ ($13\times 23$). Count $= 23 - 8 + 1 = 16$.
42. **(B) 5/6** — Telescoping: $(1 - \frac{1}{2}) + (\frac{1}{2} - \frac{1}{3}) + \dots + (\frac{1}{5} - \frac{1}{6}) = 1 - \frac{1}{6} = \frac{5}{6}$.
43. **(C) 24200** — $2^3(1^3 + 2^3 + \dots + 10^3) = 8 \times 3025 = 24200$.
44. **(D) 39** — $\text{LCM}(9,10,15) = 90$. $1936 = 90 \times 21 + 46$. Required number $= 90 \times 21 + 7 = 1897$; subtract $1936 - 1897 = 39$.
45. **(A) 100** — $a+b = 45$, $a-b = 5 \Rightarrow a = 25, b = 20$. $\text{LCM}(25,20) = 100$.
46. **(B) 1** — $\left(\frac{3}{4} \times \frac{8}{9}\right) \div \frac{2}{3} = \frac{2}{3} \div \frac{2}{3} = 1$.
47. **(C) 105** — $100 \div 7 = 14$ rem $2$; $100 + (7-2) = 105$.
48. **(D) 7** — Factors of $42$ with difference $1$ are $7 \times 6$; with `+` sign, take larger factor $= 7$.
49. **(A) 4** — $7^{95} \rightarrow 7^3 = 343$ (unit digit $3$); $3^{58} \rightarrow 3^2 = 9$ (unit digit $9$). Since $3 < 9$, borrow $10$: $13 - 9 = 4$.
50. **(B) 12** — $\text{HCF}(48, 64, 80) = 16$ L. Tins $= \frac{48}{16} + \frac{64}{16} + \frac{80}{16} = 3 + 4 + 5 = 12$.
51. **(C) 5997** — $999 \times 6 + \frac{1+2+3+4+5+6}{7} = 5994 + \frac{21}{7} = 5994 + 3 = 5997$.
52. **(D) 12** — $72 = 2^3 \times 3^2$. Number of factors $= (3+1)(2+1) = 4 \times 3 = 12$.

---

## 11. Quick Revision Notes & Exam Tips

- Always simplify fractions **before** taking HCF or LCM.
- In `VBODMAS`, resolve **vinculum** and **`of`** before **division**.
- To check if $N$ is prime, test divisibility by primes only up to $\sqrt{N}$.
- For $a^2 - b^2$, never square both numbers—use $(a+b)(a-b)$.

---

## 12. Important Formulas for Examination Revision

- $\text{HCF}(a,b) \times \text{LCM}(a,b) = a \times b$
- $\text{HCF of fractions} = \frac{\text{HCF of Numerators}}{\text{LCM of Denominators}}$; $\text{LCM of fractions} = \frac{\text{LCM of Numerators}}{\text{HCF of Denominators}}$
- $\sum_{k=1}^n k = \frac{n(n+1)}{2}$; $\sum_{k=1}^n (2k-1) = n^2$; $\sum_{k=1}^n k^2 = \frac{n(n+1)(2n+1)}{6}$
- Number of factors of $p^a q^b r^c = (a+1)(b+1)(c+1)$

---

## 13. Verified References

- ASRB / ICAR Technical Assistant (T-3 / T-4) Examination Portal: https://www.asrb.gov.in/
- NCERT Class 6–10 Mathematics Textbooks (Number Systems, Real Numbers): https://ncert.nic.in/textbook.php
