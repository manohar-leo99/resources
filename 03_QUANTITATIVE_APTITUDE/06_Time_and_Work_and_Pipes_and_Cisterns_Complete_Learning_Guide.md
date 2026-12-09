# Time and Work, and Pipes and Cisterns — Complete Learning Guide

**Target Exam:** ICAR Technical Assistant (T-3) & Senior Technical Assistant (T-4) Preliminary Examination (Paper-I)  
**Syllabus Section:** Quantitative Aptitude (Time and Work, Pipes and Cisterns)  
**Last Updated:** 2026-12-08  

---

## 1. Topic Introduction & Practical Example

Suppose two farmhands, **Ramesh** and **Suresh**, are harvesting a wheat plot. Ramesh alone finishes the plot in **12 days**, while Suresh alone finishes it in **18 days**. How long will they take working together? Instead of adding $12 + 18 = 30$ (which makes no sense—two people must take *less* time, not more!), we assume the total work equals $\text{LCM}(12, 18) = \mathbf{36\text{ units}}$. Ramesh does $3$ units/day and Suresh does $2$ units/day. Together they do $5$ units/day, finishing in $\frac{36}{5} = \mathbf{7.2\text{ days}}$! The exact same LCM method solves **Pipes & Cisterns**, where an outlet pipe simply has **negative efficiency**.

---

## 2. Learning Objectives

After completing this module, you will be able to:
- Solve Time & Work problems using both the **1-day fraction method** and the **LCM efficiency method**.
- Apply the **MDH Chain Rule** ($\frac{M_1 D_1 H_1}{W_1} = \frac{M_2 D_2 H_2}{W_2}$) and distribute wages fairly.
- Solve alternating-day work, leaving/joining mid-way, and men-women-boys efficiency equations.
- Solve Pipes & Cisterns problems involving inlet pipes, outlet pipes, and tank leaks.

---

## 3. Basic Concepts (Beginner to Exam Level)

- **Work & Time Relationship:** Time and Efficiency are **inversely proportional** ($\text{Work} = \text{Efficiency} \times \text{Time}$).
- **1-Day Work Rule:** If $A$ finishes a job in $n$ days, $A$'s 1-day work $= \frac{1}{n}$.
- **LCM Method (No Fractions!):** Assume $\text{Total Work} = \text{LCM of given days}$. Then $\text{Efficiency} = \frac{\text{Total Work}}{\text{Days}}$.
- **Wages Rule:** Wages are always divided in the ratio of **actual work done** (if everyone works for the same time, it equals the **efficiency ratio**).
- **Pipes & Cisterns:**
  - **Inlet pipe (fills):** Positive work ($+1/x$ per hour).
  - **Outlet pipe / Leak (empties):** Negative work ($-1/y$ per hour).

---

## 4. Important Formulas & Formula Explanations

| Concept | Formula | Explanation & Condition |
| :--- | :--- | :--- |
| **$A$ and $B$ Together** | $T = \frac{ab}{a + b}$ | If $A$ takes $a$ days and $B$ takes $b$ days alone. |
| **Inlet ($a$) + Outlet ($b$)** | $T_{\text{fill}} = \frac{ab}{b - a}$ | Tank fills only if $b > a$ (inlet faster than outlet). |
| **MDH Chain Rule** | $\frac{M_1 D_1 H_1 E_1}{W_1} = \frac{M_2 D_2 H_2 E_2}{W_2}$ | $M=$ Men, $D=$ Days, $H=$ Hours/day, $E=$ Efficiency, $W=$ Work. |
| **Efficiency Ratio** | If $A$ is $k$ times as efficient as $B$, $T_A : T_B = 1 : k$ | Higher efficiency $\Rightarrow$ proportionally fewer days. |

---

## 5. Step-by-Step Solved Problems

### Example 1: Working Together & Leaving Mid-Way
**Question:** $A$ can do a job in $10$ days and $B$ in $15$ days. They work together for $4$ days, then $A$ leaves. In how many more days will $B$ finish the remaining work?  
- **LCM Method:**
  1. $\text{Total Work} = \text{LCM}(10, 15) = 30$ units.
  2. $A$'s efficiency $= 3$ units/day; $B$'s efficiency $= 2$ units/day.
  3. Work done together in $4$ days $= 4 \times (3 + 2) = 20$ units.
  4. Remaining work $= 30 - 20 = 10$ units.
  5. Time for $B$ alone $= \frac{10}{2} = \mathbf{5\text{ days}}$.

### Example 2: MDH Chain Rule
**Question:** If $12$ men working $8$ hours a day can plough a field in $10$ days, how many days will $15$ men working $6$ hours a day take to plough the same field?  
- **Formula:** $M_1 D_1 H_1 = M_2 D_2 H_2$.  
- **Step-by-Step:**
  1. $12 \times 10 \times 8 = 15 \times D_2 \times 6$.
  2. $960 = 90 D_2 \Rightarrow D_2 = \frac{960}{90} = \frac{32}{3} = \mathbf{10\frac{2}{3}\text{ days}}$.

### Example 3: Pipe with a Leak
**Question:** A pipe can fill a tank in $6$ hours. Due to a leak at the bottom, it takes $8$ hours to fill. In how many hours can the leak alone empty the full tank?  
- **LCM Method:** $\text{Capacity} = \text{LCM}(6, 8) = 24$ L.
  1. Pipe fills $24/6 = +4$ L/hr.
  2. Pipe + Leak fills $24/8 = +3$ L/hr.
  3. Leak rate $= 3 - 4 = -1$ L/hr.
  4. Time to empty $= \frac{24}{1} = \mathbf{24\text{ hours}}$.

---

## 6. Shortcuts & Mental Maths Techniques

1. **Product over Sum / Difference:** For two workers ($a, b$), together $= \frac{ab}{a+b}$; one leaves/leak $= \frac{ab}{|a-b|}$.
2. **Alternating Days Shortcut:** Always group **1 full cycle** (e.g., Day 1 $A$ + Day 2 $B$ = 2 days' work), divide Total Work just short of completion, and finish the last bit turn-by-turn!
3. **Men OR Women vs Men AND Women:** If $3\text{M}$ or $5\text{W}$ take $20$ days, $\text{M}/\text{W}$ efficiency $= 5:3$, or use $\text{Days} = \frac{20}{\frac{M_2}{M_1} + \frac{W_2}{W_1}}$.

---

## 7. Common Mistakes & Examination Traps

- **Trap 1 (Alternating Days):** Dividing Total Work by the 2-day average and multiplying by $2$ when the remainder is odd—always check who works on the final day!
- **Trap 2 (Wages):** Dividing wages in the ratio of **days taken** instead of **efficiency/work done** (the faster worker earns *more*, not less!).
- **Trap 3 (MDH Work in Denominator):** Putting $W$ in the numerator. Remember: $M, D, H$ are in the numerator; **$W$ (work/rupees/metres) goes in the denominator**.

---

## 8. Warm-Up Practice Exercises

1. $A$ takes $20$ days, $B$ takes $30$ days. Together they take how many days? *(Ans: $12$ days)*
2. Pipe $P$ fills in $10$ hr, Pipe $Q$ empties in $15$ hr. Together they fill in how many hours? *(Ans: $30$ hr)*
3. $10$ men finish a job in $12$ days. How many men are needed for $8$ days? *(Ans: $15$ men)*
4. $A$ is twice as fast as $B$. Together they take $12$ days. How long does $A$ alone take? *(Ans: $18$ days)*

---

## 9. 52 Exam-Oriented MCQs (`[Practice Question]`)

1. `[Practice Question]` $A$ can complete a work in $15$ days and $B$ in $10$ days. In how many days can they complete it working together?
   (A) 6 days  (B) 5 days  (C) 7.5 days  (D) 8 days
2. `[Practice Question]` $A$ and $B$ together can do a piece of work in $12$ days, while $A$ alone can do it in $20$ days. In how many days can $B$ alone do it?
   (A) 25 days  (B) 30 days  (C) 35 days  (D) 40 days
3. `[Practice Question]` $A, B,$ and $C$ can complete a work in $10, 12,$ and $15$ days respectively. Working together, they will finish it in:
   (A) 3 days  (B) 5 days  (C) 4 days  (D) 6 days
4. `[Practice Question]` $A$ is thrice as good a workman as $B$ and therefore takes $20$ days less than $B$ to finish a job. In how many days can $B$ alone finish it?
   (A) 25 days  (B) 40 days  (C) 35 days  (D) 30 days
5. `[Practice Question]` $18$ men can complete a work in $15$ days. How many men are required to complete it in $9$ days?
   (A) 30  (B) 28  (C) 25  (D) 36
6. `[Practice Question]` If $15$ workers earn Rs. $4,500$ in $5$ days, how much will $20$ workers earn in $8$ days at the same rate?
   (A) Rs. 8,400  (B) Rs. 9,600  (C) Rs. 9,000  (D) Rs. 10,800
7. `[Practice Question]` A pipe can fill a tank in $12$ hours and another pipe can empty it in $18$ hours. If both are opened together, the tank will be full in:
   (A) 24 hours  (B) 30 hours  (C) 36 hours  (D) 42 hours
8. `[Practice Question]` Two pipes $A$ and $B$ can fill a cistern in $20$ min and $30$ min respectively. Both are opened together, but after $6$ min, pipe $A$ is closed. How much more time will $B$ take to fill the tank?
   (A) 12 min  (B) 20 min  (C) 18 min  (D) 15 min
9. `[Practice Question]` $A$ and $B$ undertake a work for Rs. $1,200$. $A$ alone can do it in $6$ days and $B$ in $8$ days. With the help of $C$, they finish it in $3$ days. Find $C$'s share.
   (A) Rs. 150  (B) Rs. 100  (C) Rs. 200  (D) Rs. 250
10. `[Practice Question]` $A$ can do a job in $8$ days and $B$ in $12$ days. If they work on alternate days starting with $A$, in how many days will the work be finished?
    (A) 9 days  (B) 9.5 days  (C) 10 days  (D) 10.5 days
11. `[Practice Question]` $3$ men or $5$ women can do a work in $12$ days. How long will $6$ men and $5$ women take to do it?
    (A) 3 days  (B) 5 days  (C) 4 days  (D) 6 days
12. `[Practice Question]` A tap fills a tank in $8$ hours. After half the tank is filled, $3$ more identical taps are opened. What is the total time taken to fill the tank completely?
    (A) 4.5 hours  (B) 6 hours  (C) 5.5 hours  (D) 5 hours
13. `[Practice Question]` $A$ and $B$ together do a work in $10$ days, $B$ and $C$ in $15$ days, and $C$ and $A$ in $12$ days. In how many days can $A, B, C$ together finish it?
    (A) 8 days  (B) 6 days  (C) 9 days  (D) 10 days
14. `[Practice Question]` In Question 13 ($A+B=10, B+C=15, C+A=12$), how many days will $B$ alone take?
    (A) 16 days  (B) 24 days  (C) 20 days  (D) 30 days
15. `[Practice Question]` A contractor hires $40$ men to finish a road in $30$ days. After $20$ days, he finds only half the road is done. How many extra men must he employ to finish on time?
    (A) 20  (B) 30  (C) 40  (D) 50
16. `[Practice Question]` Pipe $A$ fills a tank in $10$ hr, Pipe $B$ fills in $15$ hr, and Pipe $C$ empties in $30$ hr. If all three are opened together, in how many hours will the tank be full?
    (A) 6 hours  (B) 10 hours  (C) 8 hours  (D) 7.5 hours
17. `[Practice Question]` $A$ does $\frac{1}{2}$ of a work in $5$ days, $B$ does $\frac{3}{5}$ of the work in $9$ days, and $C$ does $\frac{2}{3}$ of the work in $8$ days. Together they will finish the whole work in:
    (A) 4 days  (B) 3 days  (C) 5 days  (D) 6 days
18. `[Practice Question]` A cistern has a leak which would empty it in $8$ hours. A tap is turned on which admits $6$ litres a minute into the cistern, and it is now emptied in $12$ hours. How many litres does the cistern hold?
    (A) 7,200 L  (B) 8,640 L  (C) 9,600 L  (D) 10,800 L
19. `[Practice Question]` $20$ women can do a work in $16$ days; $16$ men can do it in $15$ days. Find the ratio of the capacity of a man to that of a woman.
    (A) 3 : 2  (B) 5 : 4  (C) 4 : 3  (D) 2 : 1
20. `[Practice Question]` $A$ works twice as fast as $B$. If $B$ alone can complete a work in $18$ days, then $A$ and $B$ together can complete it in:
    (A) 4 days  (B) 9 days  (C) 8 days  (D) 6 days
21. `[Practice Question]` A garrison of $500$ men had provisions for $27$ days. After $3$ days, a reinforcement of $300$ men arrived. For how many more days will the remaining food last?
    (A) 15 days  (B) 12 days  (C) 18 days  (D) 20 days
22. `[Practice Question]` Two pipes $P$ and $Q$ can fill a tank in $24$ min and $32$ min respectively. If both are opened together, after how much time should $Q$ be closed so that the tank is full in $18$ minutes?
    (A) 6 min  (B) 8 min  (C) 10 min  (D) 12 min
23. `[Practice Question]` $A$ can do a piece of work in $20$ days and $B$ in $30$ days. They work together for $7$ days and both leave. $C$ finishes the remaining work in $10$ days. In how many days can $C$ alone do the whole work?
    (A) 20 days  (B) 25 days  (C) 24 days  (D) 30 days
24. `[Practice Question]` $12$ men and $16$ boys can do a piece of work in $5$ days; $13$ men and $24$ boys can do it in $4$ days. Find the ratio of daily work of a man to a boy.
    (A) 4 : 3  (B) 3 : 1  (C) 3 : 2  (D) 2 : 1
25. `[Practice Question]` A pump can fill a tank in $2$ hours. Because of a leak, it took $2\frac{1}{3}$ hours to fill the tank. The leak can drain all the water of the full tank in:
    (A) 14 hours  (B) 12 hours  (C) 10 hours  (D) 16 hours
26. `[Practice Question]` If $6$ men working $8$ hours a day earn Rs. $1,680$ per week, how much will $9$ men working $6$ hours a day earn per week?
    (A) Rs. 1,800  (B) Rs. 1,890  (C) Rs. 1,960  (D) Rs. 2,100
27. `[Practice Question]` $A$ is $50\%$ more efficient than $B$. If $A$ alone takes $12$ days to finish a job, how many days will $B$ alone take?
    (A) 15 days  (B) 16 days  (C) 18 days  (D) 20 days
28. `[Practice Question]` Three pipes $A, B, C$ can fill a tank in $6$ hours. After working together for $2$ hours, $C$ is closed and $A$ and $B$ fill the remaining part in $7$ hours. Find the time taken by $C$ alone to fill the tank.
    (A) 10 hours  (B) 12 hours  (C) 16 hours  (D) 14 hours
29. `[Practice Question]` $A$ and $B$ can do a work in $12$ days and $15$ days respectively. They started together, but $B$ left $3$ days before completion. In how many total days was the work completed?
    (A) 8 days  (B) 7 days  (C) 9 days  (D) 10 days
30. `[Practice Question]` If $10$ spiders make $10$ webs in $10$ days, then $1$ spider will make $1$ web in how many days?
    (A) 1 day  (B) 10 days  (C) 5 days  (D) 100 days
31. `[Practice Question]` Pipe $A$ is $3$ times as fast as Pipe $B$ and takes $32$ minutes less than $B$ to fill a tank. How long will they take together?
    (A) 10 min  (B) 14 min  (C) 12 min  (D) 16 min
32. `[Practice Question]` $A$ can build a wall in $30$ days, while $B$ alone can demolish it in $40$ days. If they work on alternate days starting with $A$, in how many days will the wall be built for the first time?
    (A) 241 days  (B) 234 days  (C) 240 days  (D) 233 days
33. `[Practice Question]` $8$ men can dig a pit in $20$ days. If a man works half as much again as a boy, in how many days can $4$ men and $9$ boys dig a similar pit?
    (A) 16 days  (B) 15 days  (C) 12 days  (D) 18 days
34. `[Practice Question]` Two pipes fill a tank in $15$ hours and $20$ hours respectively, while a third pipe empties it in $30$ hours. If all three are opened when the tank is empty, how long will it take to fill?
    (A) 10 hours  (B) 12 hours  (C) 15 hours  (D) 18 hours
35. `[Practice Question]` $A$ and $B$ together can complete a task in $8$ days, $B$ alone in $12$ days. $B$ works alone for $4$ days, then $A$ alone finishes the rest in how many days?
    (A) 12 days  (B) 14 days  (C) 16 days  (D) 18 days
36. `[Practice Question]` If $5$ engines consume $6$ metric tonnes of coal when each runs $9$ hours a day, how much coal will $8$ engines consume running $10$ hours a day, given that $3$ engines of the former type consume as much as $4$ of the latter?
    (A) 6 tonnes  (B) 10 tonnes  (C) 9 tonnes  (D) 8 tonnes
37. `[Practice Question]` A tank has two inlets $A$ and $B$ taking $12$ min and $15$ min respectively. Both are opened, and at the end of $3$ min $A$ is turned off. How much *more* time will $B$ take to fill the tank?
    (A) 8 min 15 sec  (B) 7 min 15 sec  (C) 8 min 45 sec  (D) 9 min 15 sec
38. `[Practice Question]` $A$ can do a piece of work in $14$ days and $B$ in $21$ days. They begin together, but $3$ days before the completion of the work, $A$ leaves. The total number of days to complete the work is:
    (A) 9.2 days  (B) 10.2 days  (C) 11.2 days  (D) 12 days
39. `[Practice Question]` $24$ men can complete a work in $16$ days. $32$ women can complete the same work in $24$ days. $16$ men and $16$ women started working and worked for $12$ days. How many more men are to be added to complete the remaining work in $2$ days?
    (A) 16  (B) 20  (C) 24  (D) 36
40. `[Practice Question]` A cistern is normally filled in $8$ hours, but takes $2$ hours longer to fill because of a leak in its bottom. If the cistern is full, the leak will empty it in:
    (A) 32 hours  (B) 36 hours  (C) 48 hours  (D) 40 hours
41. `[Practice Question]` $A$ and $B$ can do a job in $18$ and $24$ days respectively. They worked together for $8$ days and then $A$ left. The remaining work was finished by $B$ in:
    (A) 5.33 days  (B) 4 days  (C) 6 days  (D) 8 days
42. `[Practice Question]` $4$ men and $6$ women complete a work in $8$ days, while $3$ men and $7$ women complete it in $10$ days. In how many days will $10$ women complete it?
    (A) 32 days  (B) 40 days  (C) 36 days  (D) 44 days
43. `[Practice Question]` Two pipes $A$ and $B$ can fill a tank in $36$ min and $45$ min respectively. A waste pipe $C$ can empty the tank in $30$ min. First $A$ and $B$ are opened. After $7$ minutes, $C$ is also opened. In how much total time is the tank full?
    (A) 39 min  (B) 42 min  (C) 46 min  (D) 49 min
44. `[Practice Question]` $A$ does $80\%$ of a work in $20$ days. He then calls in $B$ and they together finish the remaining work in $3$ days. How long would $B$ alone take to do the whole work?
    (A) 25 days  (B) 30 days  (C) 40 days  (D) 37.5 days
45. `[Practice Question]` A farmer can plough a field in $6$ hours; his son can plough it in $12$ hours. Working together, how long will they take?
    (A) 4 hours  (B) 3 hours  (C) 4.5 hours  (D) 5 hours
46. `[Practice Question]` $12$ pumps working $6$ hours a day can empty a completely filled reservoir in $15$ days. How many such pumps working $9$ hours a day will empty the same reservoir in $12$ days?
    (A) 8  (B) 10  (C) 12  (D) 15
47. `[Practice Question]` $A, B, C$ earn Rs. $1,350$ together in $9$ days. $A$ and $C$ earn Rs. $470$ in $5$ days. $B$ and $C$ earn Rs. $760$ in $10$ days. Find the daily earning of $C$.
    (A) Rs. 15  (B) Rs. 25  (C) Rs. 20  (D) Rs. 30
48. `[Practice Question]` A water tank has three taps $A, B, C$. $A$ fills $4$ buckets in $24$ min, $B$ fills $8$ buckets in $1$ hour, and $C$ fills $2$ buckets in $20$ min. If all three taps fill the tank in $1.5$ hours, how many buckets does the tank hold?
    (A) 24 buckets  (B) 30 buckets  (C) 40 buckets  (D) 36 buckets
49. `[Practice Question]` $A$ takes twice as much time as $B$ or thrice as much time as $C$ to finish a piece of work. Working together, they can finish the work in $2$ days. $B$ alone can do the work in:
    (A) 6 days  (B) 4 days  (C) 8 days  (D) 12 days
50. `[Practice Question]` A cistern has two pipes: one fills it in $4$ hours, the other empties it in $16$ hours. If both are opened together, what fraction of the cistern is filled in $1$ hour?
    (A) 1/8  (B) 3/16  (C) 1/4  (D) 5/16
51. `[Practice Question]` $X$ can do a work in $16$ days and $Y$ in $24$ days. They start together and $X$ leaves after $4$ days. In how many days will $Y$ finish the remaining work?
    (A) 12 days  (B) 16 days  (C) 14 days  (D) 18 days
52. `[Practice Question]` $30$ men can do a piece of work in $16$ days. In how many days can $24$ men do the same work?
    (A) 18 days  (B) 24 days  (C) 22 days  (D) 20 days

---

## 10. Answer Key with Detailed Solutions

1. **(A) 6 days** — $\frac{15 \times 10}{15 + 10} = \frac{150}{25} = 6$ days.
2. **(B) 30 days** — $\frac{20 \times 12}{20 - 12} = \frac{240}{8} = 30$ days.
3. **(C) 4 days** — $\text{LCM}(10,12,15)=60$. Efficiencies: $6+5+4 = 15$. Days $= \frac{60}{15} = 4$.
4. **(D) 30 days** — Efficiency $A:B = 3:1 \Rightarrow$ Days $1:3$. Diff $2\text{ parts} = 20 \Rightarrow B = 3 \times 10 = 30$ days.
5. **(A) 30** — $18 \times 15 = M_2 \times 9 \Rightarrow M_2 = 30$.
6. **(B) Rs. 9,600** — $\frac{15 \times 5}{4500} = \frac{20 \times 8}{W_2} \Rightarrow W_2 = 160 \times 60 = 9600$.
7. **(C) 36 hours** — $\frac{12 \times 18}{18 - 12} = \frac{216}{6} = 36$ hours.
8. **(D) 15 min** — $\text{LCM}(20,30)=60$. Together $= 3+2=5$/min. In $6$ min $= 30$ done; left $= 30$. $B$ alone $= \frac{30}{2} = 15$ min.
9. **(A) Rs. 150** — $\text{LCM}(6,8,3)=24$. $A=4, B=3, A+B+C=8 \Rightarrow C=1$. $C$'s share $= \frac{1}{8} \times 1200 = 150$.
10. **(B) 9.5 days** — $\text{LCM}=24$, $A=3, B=2$. 2-day cycle $= 5$ units. 4 cycles ($8$ days) $= 20$ units. Day 9 ($A$): $+3 = 23$. Remaining $1$ unit done by $B$ in $\frac{1}{2}$ day $\Rightarrow 9.5$ days.
11. **(C) 4 days** — $3M = 5W \Rightarrow 6M + 5W = 10W + 5W = 15W$. $5W \times 12 = 15W \times D \Rightarrow D = 4$ days.
12. **(D) 5 hours** — Half tank by 1 tap $= 4$ hr. Remaining half by 4 taps $= \frac{4}{4} = 1$ hr. Total $= 5$ hours.
13. **(A) 8 days** — $\text{LCM}(10,15,12)=60$. $2(A+B+C) = 6+4+5 = 15 \Rightarrow A+B+C = 7.5$. Days $= \frac{60}{7.5} = 8$.
14. **(B) 24 days** — $B = (A+B+C) - (C+A) = 7.5 - 5 = 2.5 \Rightarrow \frac{60}{2.5} = 24$ days.
15. **(C) 40** — Half work done by $40$ men in $20$ days. Remaining half must be done in $10$ days $\Rightarrow 40 \times 20 = M_2 \times 10 \Rightarrow M_2 = 80$. Extra $= 80 - 40 = 40$ men.
16. **(D) 7.5 hours** — $\text{LCM}=30$. Net $= 3 + 2 - 1 = 4$/hr. Time $= \frac{30}{4} = 7.5$ hours.
17. **(A) 4 days** — Full days: $A=10, B=15, C=12$. $\text{LCM}=60$. Efficiencies: $6+4+5=15 \Rightarrow \frac{60}{15} = 4$ days.
18. **(B) 8,640 L** — $\text{LCM}(8,12)=24$. Leak $= -3$, Leak+Tap $= -2 \Rightarrow$ Tap $= +1$/hr. Tap takes $24$ hr. Capacity $= 24 \times 60 \times 6 = 8,640$ L.
19. **(C) 4 : 3** — $20 \times 16 W = 16 \times 15 M \Rightarrow 20W = 15M \Rightarrow \frac{M}{W} = \frac{20}{15} = \frac{4}{3}$.
20. **(D) 6 days** — $A$ takes $9$ days. Together $= \frac{9 \times 18}{27} = 6$ days.
21. **(A) 15 days** — Remaining food for $500$ men for $24$ days. Now $800$ men: $\frac{500 \times 24}{800} = 15$ days.
22. **(B) 8 min** — $\text{LCM}=96$. $P=4, Q=3$. $P$ runs full $18$ min $= 72$ units. Remaining $24$ units filled by $Q$ in $\frac{24}{3} = 8$ min.
23. **(C) 24 days** — $\text{LCM}=60$. $A=3, B=2$. In $7$ days $= 35$ units. Remaining $25$ units done by $C$ in $10$ days ($2.5$/day). Whole work $= \frac{60}{2.5} = 24$ days.
24. **(D) 2 : 1** — $5(12M + 16B) = 4(13M + 24B) \Rightarrow 60M + 80B = 52M + 96B \Rightarrow 8M = 16B \Rightarrow M:B = 2:1$.
25. **(A) 14 hours** — $\frac{1}{2} - \frac{3}{7} = \frac{1}{14} \Rightarrow 14$ hours.
26. **(B) Rs. 1,890** — $\frac{6 \times 8}{1680} = \frac{9 \times 6}{W_2} \Rightarrow W_2 = \frac{54 \times 1680}{48} = 1890$.
27. **(C) 18 days** — $A:B$ eff $= 3:2 \Rightarrow$ Days $2:3$. $2\text{ parts}=12 \Rightarrow B=18$ days.
28. **(D) 14 hours** — In $2$ hr, $A+B+C$ do $\frac{2}{6} = \frac{1}{3}$. Remaining $\frac{2}{3}$ done by $A+B$ in $7$ hr $\Rightarrow A+B$ full time $= \frac{21}{2}$ hr. $C = \frac{1}{6} - \frac{2}{21} = \frac{3}{42} = \frac{1}{14} \Rightarrow 14$ hours.
29. **(A) 8 days** — $\text{LCM}=60$, $A=5, B=4$. Add $B$'s $3$ missing days ($12$ units): $\frac{60+12}{5+4} = \frac{72}{9} = 8$ days.
30. **(B) 10 days** — $\frac{10 \times 10}{10} = \frac{1 \times D}{1} \Rightarrow D = 10$ days.
31. **(C) 12 min** — Eff $3:1 \Rightarrow$ Time $1:3$. Diff $2\text{ parts}=32 \Rightarrow A=16, B=48$. Together $= \frac{16\times 48}{64} = 12$ min.
32. **(D) 233 days** — $\text{LCM}=120$, $A=+4, B=-3$. 2-day cycle $= +1$. Reach $116$ in $116$ cycles $= 232$ days. Day $233$: $A$ adds $+4 = 120$ (done!).
33. **(A) 16 days** — $1M = 1.5B \Rightarrow 4M + 9B = 4M + 6M = 10M$. $\frac{8 \times 20}{10} = 16$ days.
34. **(B) 12 hours** — $\text{LCM}=60$. Net $= 4 + 3 - 2 = 5$/hr $\Rightarrow \frac{60}{5} = 12$ hours.
35. **(C) 16 days** — $\text{LCM}=24$. $A+B=3, B=2 \Rightarrow A=1$. $B$ in $4$ days $= 8$ units. Left $= 16$ units $\Rightarrow A$ takes $16$ days.
36. **(D) 8 tonnes** — $3E_1 = 4E_2 \Rightarrow E_1:E_2 = 4:3$. $\frac{5\times 9 \times 4}{6} = \frac{8 \times 10 \times 3}{C_2} \Rightarrow 30 = \frac{240}{C_2} \Rightarrow C_2 = 8$ tonnes.
37. **(A) 8 min 15 sec** — $\text{LCM}=60$. $A=5, B=4$. In $3$ min $= 27$ units. Left $= 33$ units. $B$ takes $\frac{33}{4} = 8\frac{1}{4}$ min $= 8$ min $15$ sec.
38. **(B) 10.2 days** — $\text{LCM}=42$, $A=3, B=2$. Add $A$'s $3$ days ($9$ units): $\frac{42+9}{5} = \frac{51}{5} = 10.2$ days.
39. **(C) 24** — $24\times 16 M = 32\times 24 W \Rightarrow M = 2W$. Total work $= 384M$. $16M + 16W = 24M$. In $12$ days $= 288M$. Left $= 96M$ to be done in $2$ days $\Rightarrow$ need $48M$. Extra $= 48 - 24 = 24$ men.
40. **(D) 40 hours** — $\frac{8 \times 10}{10 - 8} = 40$ hours.
41. **(A) 5.33 days** — $\text{LCM}=72$, $A=4, B=3$. In $8$ days $= 56$ units. Left $= 16$ units. $B$ takes $\frac{16}{3} = 5.33$ days.
42. **(B) 40 days** — $8(4M+6W) = 10(3M+7W) \Rightarrow 32M+48W = 30M+70W \Rightarrow 2M=22W \Rightarrow M=11W$. Total work $= 8(44W+6W) = 400W$. $10W$ take $\frac{400}{10} = 40$ days.
43. **(C) 46 min** — $\text{LCM}=180$. $A=5, B=4, C=-6$. First $7$ min: $7(9)=63$. Remaining $= 117$. Net with $C$ $= 5+4-6=3$/min $\Rightarrow \frac{117}{3} = 39$ min. Total $= 7 + 39 = 46$ min.
44. **(D) 37.5 days** — $A$ takes $\frac{20}{0.8} = 25$ days for full work. Remaining $20\%$ done by $A+B$ in $3$ days $\Rightarrow A+B$ full time $= 15$ days. $B = \frac{25 \times 15}{25 - 15} = 37.5$ days.
45. **(A) 4 hours** — $\frac{6 \times 12}{6 + 12} = \frac{72}{18} = 4$ hours.
46. **(B) 10** — $12 \times 6 \times 15 = P_2 \times 9 \times 12 \Rightarrow P_2 = \frac{90}{9} = 10$.
47. **(C) Rs. 20** — Daily: $A+B+C = \frac{1350}{9} = 150$; $A+C = \frac{470}{5} = 94$; $B+C = \frac{760}{10} = 76$. $C = (A+C)+(B+C)-(A+B+C) = 94 + 76 - 150 = 20$.
48. **(D) 36 buckets** — Rates per hour: $A = 4 \times \frac{60}{24} = 10$, $B = 8$, $C = 2 \times \frac{60}{20} = 6$. Total $= 24$ buckets/hr. In $1.5$ hours $= 24 \times 1.5 = 36$ buckets.
49. **(A) 6 days** — Let $A=6x \Rightarrow B=3x, C=2x$. $\frac{1}{6x} + \frac{1}{3x} + \frac{1}{2x} = \frac{1}{2} \Rightarrow \frac{6}{6x} = \frac{1}{2} \Rightarrow x = 2$. $B = 3(2) = 6$ days.
50. **(B) 3/16** — $\frac{1}{4} - \frac{1}{16} = \frac{3}{16}$.
51. **(C) 14 days** — $\text{LCM}=48$, $X=3, Y=2$. In $4$ days $= 20$ units. Left $= 28$ units. $Y$ takes $\frac{28}{2} = 14$ days.
52. **(D) 20 days** — $\frac{30 \times 16}{24} = 20$ days.

---

## 11. Quick Revision Notes & Exam Tips

- Use the **LCM method** to eliminate fractions in 90% of Time & Work and Pipes problems.
- In **MDH**, work/earnings/length always go in the **denominator**.
- In **alternate-day** problems involving negative work (like building/demolishing), stop one full cycle *before* the end so the positive worker finishes on the final step!

---

## 12. Important Formulas for Examination Revision

- Together: $T = \frac{ab}{a+b}$; With outlet/leak: $T = \frac{ab}{b-a}$
- Chain Rule: $\frac{M_1 D_1 H_1}{W_1} = \frac{M_2 D_2 H_2}{W_2}$

---

## 13. Verified References

- ASRB / ICAR Technical Assistant (T-3 / T-4) Examination Portal: https://www.asrb.gov.in/
- NCERT Class 8 Mathematics (Direct and Inverse Proportions): https://ncert.nic.in/textbook.php
