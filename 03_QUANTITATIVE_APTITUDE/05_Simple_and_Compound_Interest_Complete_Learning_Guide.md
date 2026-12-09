# Simple and Compound Interest — Complete Learning Guide

**Target Exam:** ICAR Technical Assistant (T-3) & Senior Technical Assistant (T-4) Preliminary Examination (Paper-I)  
**Syllabus Section:** Quantitative Aptitude (Simple Interest and Compound Interest)  
**Last Updated:** 2026-12-08  

---

## 1. Topic Introduction & Practical Example

Suppose a farmer takes a Kisan Credit Card loan of **Rs. 10,000** at **10% per annum** for **2 years**. Under **Simple Interest (SI)**, the interest is calculated only on the original Rs. 10,000 each year: Rs. 1,000 + Rs. 1,000 = **Rs. 2,000**. Under **Compound Interest (CI)**, the second year charges 10% not only on Rs. 10,000, but also on the first year's Rs. 1,000 interest—adding Rs. 100 extra, for a total of **Rs. 2,100**. Understanding that extra "interest on interest" is the key to mastering every SI & CI question in ICAR Paper-I.

---

## 2. Learning Objectives

After completing this module, you will be able to:
- Compute Simple Interest, Principal, Rate, Time, and Amount accurately.
- Compute Compound Interest for annual, half-yearly, and quarterly compounding.
- Use the 2-year and 3-year $\text{CI} - \text{SI}$ difference formulas to save calculation time.
- Solve money-doubling/tripling and effective-rate problems using ratios and tree methods.

---

## 3. Basic Concepts (Beginner to Exam Level)

- **Principal ($P$):** Original sum of money borrowed or invested.
- **Rate ($R$):** Interest charged per Rs. $100$ per year ($\%$ p.a.).
- **Time ($T$):** Duration in years (convert months by $\div 12$, days by $\div 365$).
- **Amount ($A$):** Total money returned $= P + \text{Interest}$.
- **Simple Interest:** Interest stays **constant** every year.
- **Compound Interest:** Interest is added to Principal at each compounding period, so interest **grows** every period.
  - **Half-yearly compounding:** Rate becomes $\frac{R}{2}$, periods become $2T$.
  - **Quarterly compounding:** Rate becomes $\frac{R}{4}$, periods become $4T$.

---

## 4. Important Formulas & Formula Explanations

| Concept | Formula | Explanation & Condition |
| :--- | :--- | :--- |
| **Simple Interest** | $\text{SI} = \frac{P \times R \times T}{100}$ | $A = P + \text{SI} = P\left(1 + \frac{RT}{100}\right)$. |
| **Compound Amount** | $A = P\left(1 + \frac{R}{100}\right)^n$ | $\text{CI} = A - P$. $n=$ number of compounding periods. |
| **Half-Yearly CI** | $A = P\left(1 + \frac{R/2}{100}\right)^{2T}$ | $T$ in years. |
| **CI − SI (2 Years)** | $D_2 = P\left(\frac{R}{100}\right)^2$ | Exact difference for $2$ years at annual compounding. |
| **CI − SI (3 Years)** | $D_3 = P\left(\frac{R}{100}\right)^2 \left(3 + \frac{R}{100}\right)$ | Exact difference for $3$ years at annual compounding. |
| **Effective 2-Yr CI %** | $R_{\text{eff}} = 2R + \frac{R^2}{100}$ | Total CI % over $2$ years (e.g., $10\% \rightarrow 21\%$). |
| **CI Money Growth** | If $P$ becomes $kP$ in $t$ yrs, it becomes $k^m P$ in $mt$ yrs | Compound interest multiplies in **equal time intervals**. |

---

## 5. Step-by-Step Solved Problems

### Example 1: CI − SI Difference (2 Years)
**Question:** Find the difference between CI and SI on Rs. $5,000$ at $8\%$ p.a. for $2$ years.  
- **Given:** $P = 5000$, $R = 8\%$, $T = 2$.  
- **Traditional:**
  1. $\text{SI} = \frac{5000 \times 8 \times 2}{100} = 800$.
  2. $\text{CI} = 5000(1.08)^2 - 5000 = 5832 - 5000 = 832$.
  3. Difference $= 832 - 800 = 32$.  
- **Faster Exam Method:** $D_2 = P\left(\frac{R}{100}\right)^2 = 5000 \times \frac{8}{100} \times \frac{8}{100} = \mathbf{\text{Rs. } 32}$.

### Example 2: Compound Interest Doubling Rule
**Question:** A sum of money doubles itself in $5$ years at Compound Interest. In how many years will it become $8$ times itself?  
- **Step-by-Step:**
  1. $8 = 2^3$ (it needs to double $3$ times).
  2. Each doubling takes $5$ years.
  3. Total time $= 3 \times 5 = \mathbf{15\text{ years}}$.

### Example 3: Tree Method for 3 Years CI
**Question:** Find the CI on Rs. $10,000$ at $10\%$ p.a. for $3$ years.  
- **Tree Method (Ratio $3 : 3 : 1$ for 3 years):**
  1. $10\%$ of $10,000 = 1000$
  2. $10\%$ of $1000 = 100$
  3. $10\%$ of $100 = 10$
  4. $\text{CI} = 3(1000) + 3(100) + 1(10) = 3000 + 300 + 10 = \mathbf{\text{Rs. } 3,310}$.

---

## 6. Shortcuts & Mental Maths Techniques

1. **Pascal's Triangle Multipliers for CI:**
   - **2 Years:** $2 : 1$
   - **3 Years:** $3 : 3 : 1$
   - **4 Years:** $4 : 6 : 4 : 1$
2. **SI Doubling Shortcut:** If a sum becomes $n$ times in $T$ years at SI, $RT = (n - 1) \times 100$. (Example: doubles in $10$ yrs $\Rightarrow R \times 10 = 100 \Rightarrow R = 10\%$.)
3. **2-Year CI to SI Ratio:** $\frac{\text{CI}_2}{\text{SI}_2} = 1 + \frac{R}{200}$.

---

## 7. Common Mistakes & Examination Traps

- **Trap 1 (CI vs SI Doubling):** At SI, doubling in $5$ yrs means $100\%$ interest in $5$ yrs, so $8$ times ($700\%$ interest) takes $35$ yrs. At **CI**, $8$ times ($2^3$) takes only $3 \times 5 = 15$ yrs! Never mix SI and CI growth rules.
- **Trap 2 (Half-Yearly):** Forgetting to **halve the rate** AND **double the time**.
- **Trap 3 (Days in Year):** For SI in days, count the exact day difference (exclude the deposit day, include the withdrawal day) and divide by $365$ (or $366$ only if Feb 29 of a leap year falls inside the period).

---

## 8. Warm-Up Practice Exercises

1. Find SI on Rs. $4,000$ at $5\%$ p.a. for $3$ years. *(Ans: Rs. $600$)*
2. Find CI on Rs. $2,000$ at $10\%$ p.a. for $2$ years. *(Ans: Rs. $420$)*
3. Find the difference between CI and SI on Rs. $10,000$ at $10\%$ for $2$ years. *(Ans: Rs. $100$)*
4. At SI, a sum triples in $16$ years. Find the rate % p.a. *(Ans: $12.5\%$)*

---

## 9. 52 Exam-Oriented MCQs (`[Practice Question]`)

1. `[Practice Question]` Find the Simple Interest on Rs. $6,000$ at $8\%$ p.a. for $2.5$ years.
   (A) Rs. 1,200  (B) Rs. 1,100  (C) Rs. 1,000  (D) Rs. 1,400
2. `[Practice Question]` What sum of money will amount to Rs. $6,400$ in $4$ years at $15\%$ p.a. Simple Interest?
   (A) Rs. 3,600  (B) Rs. 4,000  (C) Rs. 4,200  (D) Rs. 4,500
3. `[Practice Question]` At what rate percent per annum will Rs. $4,500$ yield Rs. $1,080$ as Simple Interest in $3$ years?
   (A) 6%  (B) 7%  (C) 8%  (D) 9%
4. `[Practice Question]` In how many years will a sum of money double itself at $12.5\%$ p.a. Simple Interest?
   (A) 6 years  (B) 12 years  (C) 10 years  (D) 8 years
5. `[Practice Question]` Find the Compound Interest on Rs. $8,000$ at $5\%$ p.a. for $2$ years, compounded annually.
   (A) Rs. 820  (B) Rs. 810  (C) Rs. 800  (D) Rs. 840
6. `[Practice Question]` Find the Compound Interest on Rs. $10,000$ at $20\%$ p.a. for $1$ year, compounded half-yearly.
   (A) Rs. 2,000  (B) Rs. 2,100  (C) Rs. 2,050  (D) Rs. 2,200
7. `[Practice Question]` Find the difference between CI and SI on Rs. $4,000$ at $10\%$ p.a. for $2$ years.
   (A) Rs. 30  (B) Rs. 50  (C) Rs. 40  (D) Rs. 60
8. `[Practice Question]` If the difference between CI and SI on a certain sum at $5\%$ p.a. for $2$ years is Rs. $15$, find the sum.
   (A) Rs. 4,000  (B) Rs. 5,000  (C) Rs. 7,500  (D) Rs. 6,000
9. `[Practice Question]` A sum of money at Compound Interest triples itself in $4$ years. In how many years will it become $27$ times itself?
   (A) 12 years  (B) 10 years  (C) 8 years  (D) 16 years
10. `[Practice Question]` Simple Interest on a sum is $\frac{4}{9}$ of the principal, and the number of years equals the rate percent. Find the rate percent.
    (A) 5.5%  (B) 6.67%  (C) 6%  (D) 7.5%
11. `[Practice Question]` A sum of Rs. $16,000$ is invested at $20\%$ p.a. for $9$ months, compounded quarterly. Find the Compound Interest.
    (A) Rs. 2,400  (B) Rs. 2,500  (C) Rs. 2,522  (D) Rs. 2,600
12. `[Practice Question]` The SI on a sum for $2$ years is Rs. $400$ and the CI for the same period at the same rate is Rs. $420$. Find the rate of interest p.a.
    (A) 5%  (B) 8%  (C) 12%  (D) 10%
13. `[Practice Question]` Find the Principal in Question 12 (where $2$-yr SI = Rs. $400$, $2$-yr CI = Rs. $420$).
    (A) Rs. 2,000  (B) Rs. 1,500  (C) Rs. 2,500  (D) Rs. 3,000
14. `[Practice Question]` A sum amounts to Rs. $1,210$ in $2$ years and Rs. $1,331$ in $3$ years at Compound Interest. Find the rate percent p.a.
    (A) 8%  (B) 10%  (C) 9%  (D) 11%
15. `[Practice Question]` Find the Compound Interest on Rs. $20,000$ at $10\%$ p.a. for $3$ years.
    (A) Rs. 6,000  (B) Rs. 6,310  (C) Rs. 6,620  (D) Rs. 6,820
16. `[Practice Question]` Find the Simple Interest on Rs. $7,300$ at $5\%$ p.a. from $10$ May to $22$ July of the same year.
    (A) Rs. 63  (B) Rs. 93  (C) Rs. 83  (D) Rs. 73
17. `[Practice Question]` A sum of money becomes $5$ times itself in $20$ years at Simple Interest. Find the rate of interest.
    (A) 20%  (B) 15%  (C) 25%  (D) 30%
18. `[Practice Question]` What is the difference between CI and SI on Rs. $10,000$ at $10\%$ p.a. for $3$ years?
    (A) Rs. 300  (B) Rs. 310  (C) Rs. 320  (D) Rs. 331
19. `[Practice Question]` Rs. $1,200$ becomes Rs. $1,440$ in $4$ years at SI. If the rate is increased by $3\%$, what will it amount to in $4$ years?
    (A) Rs. 1,544  (B) Rs. 1,604  (C) Rs. 1,584  (D) Rs. 1,624
20. `[Practice Question]` What is the effective annual rate corresponding to a nominal rate of $12\%$ p.a. compounded half-yearly?
    (A) 12.24%  (B) 12.50%  (C) 12.48%  (D) 12.36%
21. `[Practice Question]` A sum of money amounts to Rs. $2,200$ in $1$ year and Rs. $2,400$ in $2$ years at Simple Interest. Find the Principal.
    (A) Rs. 2,000  (B) Rs. 1,900  (C) Rs. 1,800  (D) Rs. 2,100
22. `[Practice Question]` Find the Compound Interest on Rs. $5,000$ for $1.5$ years at $10\%$ p.a., compounded annually.
    (A) Rs. 750  (B) Rs. 775  (C) Rs. 800  (D) Rs. 825
23. `[Practice Question]` If a sum of Rs. $6,400$ amounts to Rs. $7,744$ in $2$ years at CI, find the rate percent p.a.
    (A) 8%  (B) 12%  (C) 10%  (D) 15%
24. `[Practice Question]` At what time will Rs. $1,000$ amount to Rs. $1,331$ at $20\%$ p.a., compounded half-yearly?
    (A) 1 year  (B) 2.5 years  (C) 2 years  (D) 1.5 years
25. `[Practice Question]` A man borrows Rs. $5,000$ at $4\%$ SI for $2$ years and immediately lends it at $6\%$ SI for $2$ years. Find his net gain.
    (A) Rs. 200  (B) Rs. 150  (C) Rs. 100  (D) Rs. 250
26. `[Practice Question]` If $\text{CI} - \text{SI}$ for $3$ years at $10\%$ p.a. is Rs. $93$, find the Principal.
    (A) Rs. 2,500  (B) Rs. 3,000  (C) Rs. 3,500  (D) Rs. 4,000
27. `[Practice Question]` A sum of Rs. $12,000$ deposited at CI doubles after $5$ years. How much will it be after $20$ years?
    (A) Rs. 96,000  (B) Rs. 1,44,000  (C) Rs. 1,92,000  (D) Rs. 2,40,000
28. `[Practice Question]` Simple interest on a certain sum at $10\%$ p.a. for $3$ years is Rs. $1,200$. What would be the Compound Interest on the same sum at the same rate for $2$ years?
    (A) Rs. 800  (B) Rs. 920  (C) Rs. 880  (D) Rs. 840
29. `[Practice Question]` Rs. $2,600$ is lent out in two parts: one at $10\%$ for $5$ years and the other at $9\%$ for $6$ years. If the SI on both parts is equal, find the first part.
    (A) Rs. 1,350  (B) Rs. 1,300  (C) Rs. 1,200  (D) Rs. 1,400
30. `[Practice Question]` Find the Compound Interest on Rs. $12,500$ at $8\%$ p.a. for $2$ years.
    (A) Rs. 2,000  (B) Rs. 2,080  (C) Rs. 2,160  (D) Rs. 2,240
31. `[Practice Question]` A sum of money lent at SI amounts to Rs. $880$ in $2$ years and Rs. $920$ in $3$ years. Find the sum.
    (A) Rs. 760  (B) Rs. 820  (C) Rs. 800  (D) Rs. 840
32. `[Practice Question]` What is the rate of SI if a sum becomes $\frac{7}{5}$ of itself in $4$ years?
    (A) 8%  (B) 15%  (C) 12%  (D) 10%
33. `[Practice Question]` Find the present worth of Rs. $1,352$ due $2$ years hence at $4\%$ p.a. Compound Interest.
    (A) Rs. 1,250  (B) Rs. 1,200  (C) Rs. 1,300  (D) Rs. 1,320
34. `[Practice Question]` A man invests Rs. $10,000$ in two schemes at $8\%$ and $12\%$ SI respectively. If his total annual interest is Rs. $960$, how much did he invest at $12\%$?
    (A) Rs. 3,000  (B) Rs. 4,000  (C) Rs. 5,000  (D) Rs. 6,000
35. `[Practice Question]` If CI for the $2$nd year on a certain sum at $10\%$ p.a. is Rs. $132$, find the Principal.
    (A) Rs. 1,000  (B) Rs. 1,100  (C) Rs. 1,200  (D) Rs. 1,320
36. `[Practice Question]` The difference between CI compounded half-yearly and CI compounded annually on Rs. $10,000$ for $1$ year at $10\%$ p.a. is:
    (A) Rs. 20  (B) Rs. 100  (C) Rs. 50  (D) Rs. 25
37. `[Practice Question]` A sum of Rs. $2,000$ is invested at $5\%$ SI. How long will it take for the interest to reach Rs. $500$?
    (A) 5 years  (B) 4 years  (C) 6 years  (D) 8 years
38. `[Practice Question]` If the rate of interest is $10\%$ for the $1$st year and $20\%$ for the $2$nd year, find the CI on Rs. $5,000$ for $2$ years.
    (A) Rs. 1,500  (B) Rs. 1,600  (C) Rs. 1,700  (D) Rs. 1,800
39. `[Practice Question]` At what rate percent p.a. CI will Rs. $1,000$ amount to Rs. $1,728$ in $3$ years?
    (A) 15%  (B) 18%  (C) 20%  (D) 25%
40. `[Practice Question]` A farmer borrows Rs. $2,100$ at $10\%$ p.a. CI and repays it in $2$ equal annual installments. Find each installment.
    (A) Rs. 1,150  (B) Rs. 1,200  (C) Rs. 1,250  (D) Rs. 1,210
41. `[Practice Question]` Simple interest on a sum for $5$ years is $\frac{1}{4}$ of the sum. Find the rate percent p.a.
    (A) 5%  (B) 4%  (C) 6%  (D) 8%
42. `[Practice Question]` Find the difference between CI and SI on Rs. $2,500$ at $4\%$ p.a. for $2$ years.
    (A) Rs. 2  (B) Rs. 4  (C) Rs. 6  (D) Rs. 8
43. `[Practice Question]` A sum becomes Rs. $4,500$ in $2$ years and Rs. $6,750$ in $4$ years at Compound Interest. Find the Principal.
    (A) Rs. 2,500  (B) Rs. 2,800  (C) Rs. 3,000  (D) Rs. 3,200
44. `[Practice Question]` How much interest does Rs. $3,000$ earn in $8$ months at $6\%$ p.a. SI?
    (A) Rs. 100  (B) Rs. 160  (C) Rs. 140  (D) Rs. 120
45. `[Practice Question]` What is the CI on Rs. $25,000$ for $2$ years at $4\%$ p.a.?
    (A) Rs. 2,040  (B) Rs. 2,000  (C) Rs. 2,080  (D) Rs. 2,120
46. `[Practice Question]` In how many years will Rs. $5,000$ earn Rs. $1,500$ as SI at $6\%$ p.a.?
    (A) 4 years  (B) 5 years  (C) 6 years  (D) 7 years
47. `[Practice Question]` If a sum doubles in $6$ years at SI, in how many years will it become $4$ times itself at the same rate?
    (A) 12 years  (B) 15 years  (C) 18 years  (D) 24 years
48. `[Practice Question]` Find the CI on Rs. $1,600$ at $25\%$ p.a. for $2$ years.
    (A) Rs. 800  (B) Rs. 1,100  (C) Rs. 1,000  (D) Rs. 900
49. `[Practice Question]` What is the SI on Rs. $12,000$ at $7.5\%$ p.a. for $4$ years?
    (A) Rs. 3,600  (B) Rs. 3,400  (C) Rs. 3,200  (D) Rs. 3,800
50. `[Practice Question]` If $P = \text{Rs. } 8,000$, $R = 10\%$ p.a., $T = 2$ years, find $\text{CI} - \text{SI}$.
    (A) Rs. 60  (B) Rs. 80  (C) Rs. 100  (D) Rs. 120
51. `[Practice Question]` A sum of Rs. $1,500$ is lent at $10\%$ p.a. CI. What is the amount after $2$ years?
    (A) Rs. 1,800  (B) Rs. 1,830  (C) Rs. 1,815  (D) Rs. 1,850
52. `[Practice Question]` At what rate percent p.a. SI will Rs. $2,500$ amount to Rs. $3,250$ in $3$ years?
    (A) 8%  (B) 9%  (C) 12%  (D) 10%

---

## 10. Answer Key with Detailed Solutions

1. **(A) Rs. 1,200** — $\frac{6000 \times 8 \times 2.5}{100} = 1200$.
2. **(B) Rs. 4,000** — $P\left(1 + \frac{60}{100}\right) = 6400 \Rightarrow 1.6P = 6400 \Rightarrow P = 4000$.
3. **(C) 8%** — $R = \frac{1080 \times 100}{4500 \times 3} = 8\%$.
4. **(D) 8 years** — $T = \frac{100}{12.5} = 8$ years.
5. **(A) Rs. 820** — $8000(1.05)^2 - 8000 = 8820 - 8000 = 820$.
6. **(B) Rs. 2,100** — Half-yearly: $R=10\%, n=2 \Rightarrow 10000(1.1)^2 - 10000 = 2100$.
7. **(C) Rs. 40** — $4000 \times (0.1)^2 = 40$.
8. **(D) Rs. 6,000** — $P(0.05)^2 = 15 \Rightarrow P = \frac{15}{0.0025} = 6000$.
9. **(A) 12 years** — $27 = 3^3 \Rightarrow 3 \times 4 = 12$ years.
10. **(B) 6.67%** — $\frac{4}{9}P = \frac{P \times R \times R}{100} \Rightarrow R^2 = \frac{400}{9} \Rightarrow R = \frac{20}{3}\% = 6.67\%$.
11. **(C) Rs. 2,522** — Quarterly: $R = 5\%, n = 3 \Rightarrow 16000(1.05)^3 - 16000 = 18522 - 16000 = 2522$.
12. **(D) 10%** — 1st yr SI $= 200$; extra CI in 2nd yr $= 20 \Rightarrow R = \frac{20}{200} \times 100 = 10\%$.
13. **(A) Rs. 2,000** — $10\%$ of $P = 200 \Rightarrow P = 2000$.
14. **(B) 10%** — $\frac{1331 - 1210}{1210} \times 100 = \frac{121}{1210} \times 100 = 10\%$.
15. **(C) Rs. 6,620** — $20000(1.1)^3 - 20000 = 26620 - 20000 = 6620$.
16. **(D) Rs. 73** — Days: May $(31-10=21)$ + June $(30)$ + July $(22) = 73$ days $= \frac{1}{5}$ yr. $\text{SI} = \frac{7300 \times 5 \times 1}{100 \times 5} = 73$.
17. **(A) 20%** — $(5-1) \times 100 = R \times 20 \Rightarrow R = 20\%$.
18. **(B) Rs. 310** — $10000(0.1)^2(3.1) = 100 \times 3.1 = 310$.
19. **(C) Rs. 1,584** — Extra interest $= 1200 \times 3\% \times 4 = 144 \Rightarrow 1440 + 144 = 1584$.
20. **(D) 12.36%** — $6 + 6 + \frac{36}{100} = 12.36\%$.
21. **(A) Rs. 2,000** — Annual SI $= 2400 - 2200 = 200 \Rightarrow P = 2200 - 200 = 2000$.
22. **(B) Rs. 775** — Yr 1 $= 5000(1.1) = 5500$; Next $0.5$ yr at $5\% = 5500(1.05) = 5775$. $\text{CI} = 775$.
23. **(C) 10%** — $\left(1 + \frac{R}{100}\right)^2 = \frac{7744}{6400} = \frac{121}{100} \Rightarrow 1 + \frac{R}{100} = \frac{11}{10} \Rightarrow R = 10\%$.
24. **(D) 1.5 years** — Half-yearly rate $= 10\%$. $(1.1)^n = \frac{1331}{1000} \Rightarrow n = 3$ half-years $= 1.5$ years.
25. **(A) Rs. 200** — Net gain $= 5000 \times (6\% - 4\%) \times 2 = 200$.
26. **(B) Rs. 3,000** — $P(0.01)(3.1) = 93 \Rightarrow 0.031P = 93 \Rightarrow P = 3000$.
27. **(C) Rs. 1,92,000** — $20$ yrs $= 4$ doublings $\Rightarrow 12000 \times 2^4 = 12000 \times 16 = 1,92,000$.
28. **(D) Rs. 840** — 1-yr SI $= 400 \Rightarrow P = 4000$. 2-yr CI $= 400 + 400 + 40 = 840$.
29. **(A) Rs. 1,350** — $50\%$ of $P_1 = 54\%$ of $P_2 \Rightarrow P_1 : P_2 = 54 : 50 = 27 : 25$. $P_1 = \frac{27}{52} \times 2600 = 1350$.
30. **(B) Rs. 2,080** — $12500 \times (1.08)^2 - 12500 = 14580 - 12500 = 2080$.
31. **(C) Rs. 800** — 1-yr SI $= 40 \Rightarrow P = 880 - 2(40) = 800$.
32. **(D) 10%** — Interest $= \frac{2}{5}P = 40\%$ in $4$ yrs $\Rightarrow R = 10\%$.
33. **(A) Rs. 1,250** — $\frac{1352}{(1.04)^2} = \frac{1352}{1.0816} = 1250$.
34. **(B) Rs. 4,000** — Avg rate $= 9.6\%$. Alligation: $(12 - 9.6) : (9.6 - 8) = 2.4 : 1.6 = 3 : 2$. $12\%$ part $= \frac{2}{5} \times 10000 = 4000$.
35. **(C) Rs. 1,200** — 2nd yr CI $= 11\%$ of $P = 132 \Rightarrow P = 1200$.
36. **(D) Rs. 25** — Half-yearly effective $= 10.25\%$; Annual $= 10\%$. Diff $= 0.25\%$ of $10000 = 25$.
37. **(A) 5 years** — $T = \frac{500 \times 100}{2000 \times 5} = 5$ years.
38. **(B) Rs. 1,600** — $5000 \times 1.1 \times 1.2 - 5000 = 6600 - 5000 = 1600$.
39. **(C) 20%** — $(1 + R/100)^3 = 1.728 = (1.2)^3 \Rightarrow R = 20\%$.
40. **(D) Rs. 1,210** — $\frac{x}{1.1} + \frac{x}{1.21} = 2100 \Rightarrow \frac{2.1x}{1.21} = 2100 \Rightarrow x = 1210$.
41. **(A) 5%** — $25\% = R \times 5 \Rightarrow R = 5\%$.
42. **(B) Rs. 4** — $2500 \times (0.04)^2 = 4$.
43. **(C) Rs. 3,000** — $\frac{4500}{P} = \frac{6750}{4500} = \frac{3}{2} \Rightarrow P = \frac{2}{3} \times 4500 = 3000$.
44. **(D) Rs. 120** — $\frac{3000 \times 6 \times (8/12)}{100} = 120$.
45. **(A) Rs. 2,040** — $25000(1.04)^2 - 25000 = 27040 - 25000 = 2040$.
46. **(B) 5 years** — $T = \frac{1500 \times 100}{5000 \times 6} = 5$ years.
47. **(C) 18 years** — Doubles ($+100\%$) in $6$ yrs; $4$ times ($+300\%$) takes $3 \times 6 = 18$ yrs.
48. **(D) Rs. 900** — $1600 \times (1.25)^2 - 1600 = 2500 - 1600 = 900$.
49. **(A) Rs. 3,600** — $\frac{12000 \times 7.5 \times 4}{100} = 3600$.
50. **(B) Rs. 80** — $8000 \times (0.1)^2 = 80$.
51. **(C) Rs. 1,815** — $1500 \times 1.21 = 1815$.
52. **(D) 10%** — $\text{SI} = 750$. $R = \frac{750 \times 100}{2500 \times 3} = 10\%$.

---

## 11. Quick Revision Notes & Exam Tips

- **SI** grows linearly (add same amount each year); **CI** grows exponentially (multiply by same factor each period).
- For **half-yearly** compounding: halve $R$, double $T$. For **quarterly**: divide $R$ by $4$, multiply $T$ by $4$.
- Use $D_2 = P(R/100)^2$ for 2-year $\text{CI}-\text{SI}$ difference.

---

## 12. Important Formulas for Examination Revision

- $\text{SI} = \frac{PRT}{100}$; $A_{\text{CI}} = P\left(1 + \frac{R}{100}\right)^n$
- $D_2 = P\left(\frac{R}{100}\right)^2$; $D_3 = P\left(\frac{R}{100}\right)^2\left(3 + \frac{R}{100}\right)$
- $2$-Year Effective CI Rate $= 2R + \frac{R^2}{100}$

---

## 13. Verified References

- ASRB / ICAR Technical Assistant (T-3 / T-4) Examination Portal: https://www.asrb.gov.in/
- NCERT Class 8 Mathematics (Comparing Quantities — Compound Interest): https://ncert.nic.in/textbook.php
