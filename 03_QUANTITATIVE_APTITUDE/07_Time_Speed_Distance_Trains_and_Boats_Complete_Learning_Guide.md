# Time, Speed, Distance, Trains and Boats — Complete Learning Guide

**Target Exam:** ICAR Technical Assistant (T-3) & Senior Technical Assistant (T-4) Preliminary Examination (Paper-I)  
**Syllabus Section:** Quantitative Aptitude (Time and Distance, Speed, Trains, Boats & Streams)  
**Last Updated:** 2026-12-08  

---

## 1. Topic Introduction & Practical Example

An ICAR field officer drives from the headquarters to a research farm **120 km** away at **40 km/h** (taking **3 hours**) and returns along the same route at **60 km/h** (taking **2 hours**). Total distance is **240 km** and total time is **5 hours**, so his **average speed** is $\frac{240}{5} = \mathbf{48\text{ km/h}}$ (NOT $50$ km/h!). The same core relationship $\text{Distance} = \text{Speed} \times \text{Time}$ governs **Trains** (where train length is part of distance) and **Boats & Streams** (where river current adds or subtracts speed).

---

## 2. Learning Objectives

After completing this module, you will be able to:
- Convert speeds seamlessly between $\text{km/h}$ and $\text{m/s}$ using $\frac{5}{18}$ and $\frac{18}{5}$.
- Compute average speed, relative speed, and ratio-based time/distance problems.
- Solve Train problems (crossing poles, platforms, bridges, and moving trains).
- Solve Boats & Streams problems using downstream/upstream speed formulas.

---

## 3. Basic Concepts (Beginner to Exam Level)

- **Core Formula:** $\text{Distance} = \text{Speed} \times \text{Time}$.
- **Proportionality:**
  - When **Distance is constant**, $\text{Speed} \propto \frac{1}{\text{Time}}$ (if speed ratio is $a:b$, time ratio is $b:a$).
  - When **Time is constant**, $\text{Distance} \propto \text{Speed}$.
- **Unit Conversion:**
  - $\text{km/h} \rightarrow \text{m/s}$: multiply by $\frac{5}{18}$ (since $\frac{1000\text{ m}}{3600\text{ s}} = \frac{5}{18}$).
  - $\text{m/s} \rightarrow \text{km/h}$: multiply by $\frac{18}{5}$.
- **Relative Speed:**
  - **Opposite directions:** $S_{\text{rel}} = S_1 + S_2$.
  - **Same direction:** $S_{\text{rel}} = |S_1 - S_2|$.

---

## 4. Important Formulas & Formula Explanations

| Concept | Formula | Explanation & Condition |
| :--- | :--- | :--- |
| **Average Speed** | $\frac{\text{Total Distance}}{\text{Total Time}}$ | For 2 **equal distances** at $x, y$: $\frac{2xy}{x+y}$. |
| **Train Crossing Pole/Man** | $T = \frac{L_{\text{train}}}{S_{\text{train}}}$ | Pole/standing man has negligible width. |
| **Train Crossing Platform/Bridge** | $T = \frac{L_{\text{train}} + L_{\text{platform}}}{S_{\text{train}}}$ | Train must cover **both** lengths. |
| **Two Trains Crossing** | $T = \frac{L_1 + L_2}{S_1 \pm S_2}$ | $+$ for opposite directions, $-$ for same direction. |
| **Boat Downstream ($D$)** | $D = B + S$ | $B=$ Boat speed in still water, $S=$ Stream speed. |
| **Boat Upstream ($U$)** | $U = B - S$ | Boat moves against the current ($B > S$). |
| **Boat & Stream from $D, U$** | $B = \frac{D + U}{2},\quad S = \frac{D - U}{2}$ | Always check $D > U$. |
| **Late/Early Arrival Shortcut** | $d = \frac{S_1 S_2}{|S_1 - S_2|} \times \Delta T$ | $\Delta T$ in hours (e.g., 10 min early + 5 min late $= 15$ min $= 1/4$ hr). |

---

## 5. Step-by-Step Solved Problems

### Example 1: Train Crossing a Platform
**Question:** A $150$-m-long train running at $54$ km/h crosses a $250$-m platform in how many seconds?  
- **Step 1 (Convert speed):** $54 \times \frac{5}{18} = 15$ m/s.  
- **Step 2 (Total distance):** $150 + 250 = 400$ m.  
- **Step 3 (Time):** $T = \frac{400}{15} = \frac{80}{3} = \mathbf{26\frac{2}{3}\text{ seconds}}$.

### Example 2: Early/Late Arrival
**Question:** Walking at $4$ km/h, a student reaches school $10$ minutes late. Walking at $5$ km/h, he reaches $5$ minutes early. Find the distance to school.  
- **Traditional:** $\frac{d}{4} - \frac{d}{5} = \frac{15}{60} \Rightarrow \frac{d}{20} = \frac{1}{4} \Rightarrow d = 5$ km.  
- **Faster Exam Method:** $d = \frac{4 \times 5}{5 - 4} \times \frac{10 + 5}{60} = 20 \times \frac{1}{4} = \mathbf{5\text{ km}}$.

### Example 3: Boats & Streams
**Question:** A boat rows $24$ km downstream in $3$ hours and $16$ km upstream in $4$ hours. Find the speed of the boat in still water and the speed of the stream.  
- **Step-by-Step:**
  1. $D = \frac{24}{3} = 8$ km/h; $U = \frac{16}{4} = 4$ km/h.
  2. $B = \frac{8 + 4}{2} = \mathbf{6\text{ km/h}}$.
  3. $S = \frac{8 - 4}{2} = \mathbf{2\text{ km/h}}$.

---

## 6. Shortcuts & Mental Maths Techniques

1. **Multiples of $18$ in $\text{km/h}$:** $18$ km/h $= 5$ m/s, $36 = 10$ m/s, $54 = 15$ m/s, $72 = 20$ m/s, $90 = 25$ m/s, $108 = 30$ m/s.
2. **Same Direction vs Opposite Direction Time:** If a train passes a man standing on a platform in $t_1$ sec and the platform in $t_2$ sec, then $\frac{L_{\text{train}}}{L_{\text{platform}}} = \frac{t_1}{t_2 - t_1}$.
3. **Passing a Man Sitting Inside Another Train:** Distance is **ONLY the length of the train that is passing** (not the sum of both train lengths!).

---

## 7. Common Mistakes & Examination Traps

- **Trap 1 (Unit Mismatch):** Dividing distance in **metres** by speed in **km/h**! Always convert to matching units first.
- **Trap 2 (Average Speed):** Taking $\frac{x+y}{2}$ for equal distances instead of $\frac{2xy}{x+y}$.
- **Trap 3 (Man Sitting in Train):** Adding both train lengths when the problem asks how long Train A takes to pass a **passenger sitting in Train B**.

---

## 8. Warm-Up Practice Exercises

1. Convert $72$ km/h into m/s. *(Ans: $20$ m/s)*
2. A car travels equal distances at $30$ km/h and $60$ km/h. Find average speed. *(Ans: $40$ km/h)*
3. A $200$-m train at $36$ km/h crosses a pole in how many seconds? *(Ans: $20$ s)*
4. $D = 14$ km/h, $U = 8$ km/h. Find $B$ and $S$. *(Ans: $B=11$, $S=3$ km/h)*

---

## 9. 52 Exam-Oriented MCQs (`[Practice Question]`)

1. `[Practice Question]` Convert $90$ km/h into metres per second.
   (A) 25 m/s  (B) 20 m/s  (C) 30 m/s  (D) 35 m/s
2. `[Practice Question]` A car covers $240$ km in $4$ hours. What is its speed in m/s?
   (A) 15 m/s  (B) 16.67 m/s  (C) 18 m/s  (D) 20 m/s
3. `[Practice Question]` A cyclist travels $30$ km at $15$ km/h and another $30$ km at $10$ km/h. Find his average speed for the whole journey.
   (A) 13 km/h  (B) 12.5 km/h  (C) 12 km/h  (D) 13.5 km/h
4. `[Practice Question]` A $180$-m-long train running at $54$ km/h crosses an electric pole in:
   (A) 10 sec  (B) 18 sec  (C) 15 sec  (D) 12 sec
5. `[Practice Question]` A $240$-m-long train crosses a $360$-m platform in $30$ seconds. Find the speed of the train in km/h.
   (A) 72 km/h  (B) 64 km/h  (C) 60 km/h  (D) 80 km/h
6. `[Practice Question]` Two trains of lengths $120$ m and $180$ m run in opposite directions at $40$ km/h and $50$ km/h. In how many seconds will they cross each other?
   (A) 10 sec  (B) 12 sec  (C) 15 sec  (D) 18 sec
7. `[Practice Question]` Two trains of lengths $150$ m and $250$ m run in the same direction at $72$ km/h and $54$ km/h. How long will the faster train take to completely overtake the slower one?
   (A) 60 sec  (B) 75 sec  (C) 80 sec  (D) 90 sec
8. `[Practice Question]` A boat's speed in still water is $12$ km/h and the stream speed is $3$ km/h. How far will it go downstream in $2$ hours?
   (A) 18 km  (B) 24 km  (C) 36 km  (D) 30 km
9. `[Practice Question]` A man rows $30$ km downstream in $3$ hours and returns upstream in $5$ hours. Find the speed of the stream.
   (A) 2 km/h  (B) 1.5 km/h  (C) 2.5 km/h  (D) 3 km/h
10. `[Practice Question]` Walking at $\frac{3}{4}$ of his usual speed, a man is $20$ minutes late to his office. Find his usual time to reach the office.
    (A) 40 min  (B) 60 min  (C) 50 min  (D) 80 min
11. `[Practice Question]` Two cities $A$ and $B$ are $300$ km apart. A train leaves $A$ for $B$ at $8:00$ AM at $40$ km/h, and another leaves $B$ for $A$ at $9:00$ AM at $60$ km/h. At what time will they meet?
    (A) 11:12 AM  (B) 12:00 PM  (C) 11:36 AM  (D) 12:12 PM
12. `[Practice Question]` Excluding stoppages, a bus travels at $50$ km/h, and including stoppages, at $40$ km/h. For how many minutes does the bus stop per hour?
    (A) 10 min  (B) 18 min  (C) 15 min  (D) 12 min
13. `[Practice Question]` A thief is spotted by a policeman from $200$ m away. The thief runs at $10$ km/h and the policeman chases at $12$ km/h. How far does the thief run before being caught?
    (A) 1000 m  (B) 800 m  (C) 1200 m  (D) 1500 m
14. `[Practice Question]` A train passes a standing man in $10$ seconds and a $200$-m platform in $20$ seconds. Find the length of the train.
    (A) 150 m  (B) 200 m  (C) 250 m  (D) 300 m
15. `[Practice Question]` A boat takes twice as long to row a distance upstream as to row the same distance downstream. If the stream speed is $4$ km/h, find the speed of the boat in still water.
    (A) 8 km/h  (B) 10 km/h  (C) 12 km/h  (D) 16 km/h
16. `[Practice Question]` A person crosses a $600$-m-long street in $5$ minutes. What is his speed in km/h?
    (A) 3.6 km/h  (B) 6.0 km/h  (C) 8.4 km/h  (D) 7.2 km/h
17. `[Practice Question]` A train running at $72$ km/h crosses a bridge in $30$ seconds. If the train is $250$ m long, find the length of the bridge.
    (A) 350 m  (B) 300 m  (C) 400 m  (D) 450 m
18. `[Practice Question]` If a boy walks at $5$ km/h, he misses a train by $7$ minutes. If he walks at $6$ km/h, he reaches $5$ minutes early. Find the distance to the station.
    (A) 4 km  (B) 6 km  (C) 5 km  (D) 7 km
19. `[Practice Question]` A train $100$ m long is running at $50$ km/h. In what time will it pass a man running at $4$ km/h in the opposite direction?
    (A) 6 sec  (B) 7.5 sec  (C) 6.67 sec  (D) 8 sec
20. `[Practice Question]` A train $150$ m long passes a man running at $6$ km/h in the same direction in $10$ seconds. Find the speed of the train.
    (A) 54 km/h  (B) 72 km/h  (C) 66 km/h  (D) 60 km/h
21. `[Practice Question]` A man rows to a place $48$ km away and comes back in $14$ hours. He finds he can row $4$ km with the stream in the same time as $3$ km against the stream. Find the rate of the stream.
    (A) 1 km/h  (B) 1.5 km/h  (C) 2 km/h  (D) 2.5 km/h
22. `[Practice Question]` Ratio of speeds of $A, B, C$ is $2 : 3 : 6$. Find the ratio of time taken by them to cover the same distance.
    (A) 2 : 3 : 6  (B) 3 : 2 : 1  (C) 6 : 3 : 2  (D) 1 : 2 : 3
23. `[Practice Question]` A car covers $\frac{1}{3}$ of a distance at $20$ km/h, $\frac{1}{3}$ at $30$ km/h, and $\frac{1}{3}$ at $60$ km/h. Find the average speed.
    (A) 35 km/h  (B) 32 km/h  (C) 30 km/h  (D) 36 km/h
24. `[Practice Question]` A train leaves Delhi at $6:00$ AM and reaches Jaipur at $10:00$ AM. Another train leaves Jaipur at $8:00$ AM and reaches Delhi at $11:30$ AM. At what time do they cross each other?
    (A) 8:45 AM  (B) 9:15 AM  (C) 9:00 AM  (D) 8:56 AM
25. `[Practice Question]` In a $100$-m race, $A$ beats $B$ by $10$ m and $C$ by $13$ m. In a $180$-m race, $B$ will beat $C$ by:
    (A) 6 m  (B) 5 m  (C) 4.5 m  (D) 9 m
26. `[Practice Question]` A boat's speed in still water is $15$ km/h and the rate of current is $3$ km/h. The distance travelled downstream in $12$ minutes is:
    (A) 2.4 km  (B) 3.6 km  (C) 3.0 km  (D) 4.2 km
27. `[Practice Question]` A $270$-m-long train running at $120$ km/h crosses another train running in the opposite direction at $80$ km/h in $9$ seconds. What is the length of the other train?
    (A) 210 m  (B) 250 m  (C) 230 m  (D) 270 m
28. `[Practice Question]` A man completes a journey in $10$ hours. He travels the first half of the journey at $21$ km/h and the second half at $24$ km/h. Find the total distance.
    (A) 200 km  (B) 252 km  (C) 240 km  (D) 224 km
29. `[Practice Question]` A train travels $40\%$ faster than a car. Both start from point $A$ at the same time and reach point $B$ $140$ km away at the same time, because the train lost $20$ minutes at stations. Find the speed of the car.
    (A) 120 km/h  (B) 110 km/h  (C) 100 km/h  (D) 140 km/h
30. `[Practice Question]` A man can row $9\frac{1}{3}$ km/h in still water and finds that it takes him thrice as much time to row up than as to row down the same distance in a river. Find the speed of the current.
    (A) 4 km/h  (B) 4.67 km/h  (C) 5 km/h  (D) 5.5 km/h
31. `[Practice Question]` Two trains start at the same time from $A$ and $B$ and proceed towards each other at $36$ km/h and $42$ km/h. When they meet, it is found that one train has travelled $48$ km more than the other. Find the distance between $A$ and $B$.
    (A) 584 km  (B) 600 km  (C) 624 km  (D) 648 km
32. `[Practice Question]` A jogger running at $9$ km/h alongside a railway track is $240$ m ahead of the engine of a $120$-m-long train running at $45$ km/h in the same direction. In how much time will the train pass the jogger?
    (A) 24 sec  (B) 30 sec  (C) 42 sec  (D) 36 sec
33. `[Practice Question]` A boat goes $8$ km in $1$ hour in still water, and takes thrice as much time in going the same distance against the current. Find the speed of the current.
    (A) 16/3 km/h  (B) 8/3 km/h  (C) 4 km/h  (D) 2 km/h
34. `[Practice Question]` An aeroplane covers a certain distance at $240$ km/h in $5$ hours. To cover the same distance in $1\frac{2}{3}$ hours, it must travel at a speed of:
    (A) 600 km/h  (B) 720 km/h  (C) 660 km/h  (D) 750 km/h
35. `[Practice Question]` A monkey climbs a $60$-m-high greased pole. He climbs $6$ m in the first minute and slips $3$ m in the next minute. In how many minutes will he reach the top?
    (A) 35 min  (B) 39 min  (C) 37 min  (D) 40 min
36. `[Practice Question]` Sound travels at $330$ m/s. If the sound of thunder is heard $10$ seconds after lightning is seen, how far away is the lightning?
    (A) 3.0 km  (B) 33 km  (C) 3.6 km  (D) 3.3 km
37. `[Practice Question]` A $160$-m train passes a $240$-m tunnel in $20$ seconds. Find its speed in m/s.
    (A) 20 m/s  (B) 18 m/s  (C) 22 m/s  (D) 24 m/s
38. `[Practice Question]` A river flows at $2$ km/h. A boatman rows $24$ km upstream and $24$ km downstream in $5$ hours. Find the speed of the boat in still water.
    (A) 8 km/h  (B) 10 km/h  (C) 12 km/h  (D) 14 km/h
39. `[Practice Question]` On a circular track of $1200$ m, $A$ and $B$ start from the same point in the same direction at $18$ km/h and $27$ km/h. After how much time will they meet for the first time?
    (A) 360 sec  (B) 420 sec  (C) 480 sec  (D) 540 sec
40. `[Practice Question]` A train $110$ m long is moving at $60$ km/h. How long will it take to cross a woman running at $6$ km/h in the opposite direction?
    (A) 5 sec  (B) 8 sec  (C) 7 sec  (D) 6 sec
41. `[Practice Question]` If a person travels $x$ km at $10$ km/h and $x$ km at $15$ km/h, taking $5$ hours in total, find $x$.
    (A) 30 km  (B) 25 km  (C) 35 km  (D) 40 km
42. `[Practice Question]` A train $300$ m long crosses a platform of equal length in $30$ seconds. Find its speed in km/h.
    (A) 60 km/h  (B) 72 km/h  (C) 80 km/h  (D) 90 km/h
43. `[Practice Question]` Downstream speed of a boat is $18$ km/h and upstream speed is $12$ km/h. Find the speed of the boat in still water.
    (A) 14 km/h  (B) 16 km/h  (C) 15 km/h  (D) 17 km/h
44. `[Practice Question]` A man walks $10$ km in $2$ hours and then $14$ km in $4$ hours. Find his average speed for the entire walk.
    (A) 3.5 km/h  (B) 5 km/h  (C) 4.5 km/h  (D) 4 km/h
45. `[Practice Question]` A bus covers a distance in $40$ minutes if it runs at $45$ km/h. What speed must it maintain to cover the same distance in $30$ minutes?
    (A) 60 km/h  (B) 55 km/h  (C) 50 km/h  (D) 65 km/h
46. `[Practice Question]` Two trains $140$ m and $160$ m long run on parallel tracks in opposite directions at $60$ km/h and $48$ km/h. How long will they take to clear each other?
    (A) 8 sec  (B) 10 sec  (C) 12 sec  (D) 15 sec
47. `[Practice Question]` A boat takes $4$ hours to go $36$ km downstream. If the stream speed is $3$ km/h, how long will it take to go $36$ km upstream?
    (A) 6 hours  (B) 8 hours  (C) 12 hours  (D) 10 hours
48. `[Practice Question]` Convert $15$ m/s into km/h.
    (A) 45 km/h  (B) 50 km/h  (C) 60 km/h  (D) 54 km/h
49. `[Practice Question]` A train $200$ m long crosses a man standing on a platform in $10$ seconds. Find the speed of the train in km/h.
    (A) 72 km/h  (B) 64 km/h  (C) 60 km/h  (D) 80 km/h
50. `[Practice Question]` If $A$ covers $100$ m in $10$ seconds and $B$ covers $100$ m in $12.5$ seconds, find the ratio of $A$'s speed to $B$'s speed.
    (A) 4 : 5  (B) 5 : 4  (C) 3 : 4  (D) 4 : 3
51. `[Practice Question]` A boatman can row $1$ km in $5$ minutes downstream and $1$ km in $12$ minutes upstream. Find the speed of the stream.
    (A) 3 km/h  (B) 4 km/h  (C) 3.5 km/h  (D) 4.5 km/h
52. `[Practice Question]` A car travels at $80$ km/h for $2.5$ hours. How much distance does it cover?
    (A) 180 km  (B) 240 km  (C) 220 km  (D) 200 km

---

## 10. Answer Key with Detailed Solutions

1. **(A) 25 m/s** — $90 \times \frac{5}{18} = 25$ m/s.
2. **(B) 16.67 m/s** — $60$ km/h $\times \frac{5}{18} = \frac{50}{3} = 16.67$ m/s.
3. **(C) 12 km/h** — $\frac{2(15)(10)}{15 + 10} = \frac{300}{25} = 12$ km/h.
4. **(D) 12 sec** — $54 \times \frac{5}{18} = 15$ m/s. $T = \frac{180}{15} = 12$ sec.
5. **(A) 72 km/h** — $S = \frac{240 + 360}{30} = 20$ m/s $= 20 \times \frac{18}{5} = 72$ km/h.
6. **(B) 12 sec** — $S_{\text{rel}} = 90$ km/h $= 25$ m/s. $T = \frac{120 + 180}{25} = \frac{300}{25} = 12$ sec.
7. **(C) 80 sec** — $S_{\text{rel}} = 72 - 54 = 18$ km/h $= 5$ m/s. $T = \frac{150 + 250}{5} = \frac{400}{5} = 80$ sec.
8. **(D) 30 km** — $D = 12 + 3 = 15$ km/h; Distance $= 15 \times 2 = 30$ km.
9. **(A) 2 km/h** — $D = 10, U = 6 \Rightarrow S = \frac{10 - 6}{2} = 2$ km/h.
10. **(B) 60 min** — Speed ratio $4:3 \Rightarrow$ Time ratio $3:4$. Diff $1\text{ part} = 20$ min $\Rightarrow$ Usual $= 3 \times 20 = 60$ min.
11. **(C) 11:36 AM** — From $8$ to $9$ AM, Train A covers $40$ km; remaining $= 260$ km. $S_{\text{rel}} = 100$ km/h $\Rightarrow T = 2.6$ hr $= 2$ hr $36$ min after $9:00$ AM $= 11:36$ AM.
12. **(D) 12 min** — $\frac{50 - 40}{50} \times 60 = \frac{10}{50} \times 60 = 12$ min/hr.
13. **(A) 1000 m** — $S_{\text{rel}} = 2$ km/h $= \frac{5}{9}$ m/s. Catch time $= \frac{200}{5/9} = 360$ s $= 0.1$ hr. Thief runs $10 \times 0.1 = 1$ km $= 1000$ m.
14. **(B) 200 m** — Extra $10$ s covers $200$ m $\Rightarrow S = 20$ m/s. Train length $= 20 \times 10 = 200$ m.
15. **(C) 12 km/h** — $D:U = 2:1$. $B = 3\text{ parts}, S = 1\text{ part} = 4 \Rightarrow B = 12$ km/h.
16. **(D) 7.2 km/h** — $S = \frac{600}{300} = 2$ m/s $= 2 \times \frac{18}{5} = 7.2$ km/h.
17. **(A) 350 m** — $72$ km/h $= 20$ m/s. Total distance $= 20 \times 30 = 600$ m. Bridge $= 600 - 250 = 350$ m.
18. **(B) 6 km** — $d = \frac{5 \times 6}{6 - 5} \times \frac{7 + 5}{60} = 30 \times \frac{1}{5} = 6$ km.
19. **(C) 6.67 sec** — $S_{\text{rel}} = 54$ km/h $= 15$ m/s. $T = \frac{100}{15} = 6.67$ sec.
20. **(D) 60 km/h** — $S_{\text{rel}} = \frac{150}{10} = 15$ m/s $= 54$ km/h. Train speed $= 54 + 6 = 60$ km/h.
21. **(A) 1 km/h** — $D:U = 4:3$. Let $D=4x, U=3x$. $\frac{48}{4x} + \frac{48}{3x} = 14 \Rightarrow \frac{12}{x} + \frac{16}{x} = 14 \Rightarrow x = 2$. $D=8, U=6 \Rightarrow S = \frac{8-6}{2} = 1$ km/h.
22. **(B) 3 : 2 : 1** — $\frac{1}{2} : \frac{1}{3} : \frac{1}{6} = 3 : 2 : 1$.
23. **(C) 30 km/h** — Let total distance $= 180$ km ($60$ km each). Time $= 3 + 2 + 1 = 6$ hr $\Rightarrow \frac{180}{6} = 30$ km/h.
24. **(D) 8:56 AM** — Let distance $= 28$ km ($T_1=4$ hr $\Rightarrow S_1=7$; $T_2=3.5$ hr $\Rightarrow S_2=8$). At $8:00$ AM, Train 1 covered $14$ km; remaining $14$ km at $S_{\text{rel}} = 15 \Rightarrow \frac{14}{15} \times 60 = 56$ min $\Rightarrow 8:56$ AM.
25. **(A) 6 m** — $B:C = 90:87 = 30:29$. When $B=180$, $C = 29 \times 6 = 174$ m. Beats by $6$ m.
26. **(B) 3.6 km** — $D = 18$ km/h. Distance $= 18 \times \frac{12}{60} = 3.6$ km.
27. **(C) 230 m** — $S_{\text{rel}} = 200$ km/h $= \frac{500}{9}$ m/s. Total length $= \frac{500}{9} \times 9 = 500$ m. Other train $= 500 - 270 = 230$ m.
28. **(D) 224 km** — Avg speed $= \frac{2(21)(24)}{45} = 22.4$ km/h. Distance $= 22.4 \times 10 = 224$ km.
29. **(A) 120 km/h** — Speed ratio $7:5 \Rightarrow$ Time ratio $5:7$. Diff $2\text{ parts} = 20$ min $\Rightarrow$ Car time $= 70$ min $= \frac{7}{6}$ hr. Car speed $= \frac{140}{7/6} = 120$ km/h.
30. **(B) 4.67 km/h** — $D:U = 3:1 \Rightarrow B:S = 2:1 \Rightarrow S = \frac{1}{2}B = \frac{1}{2} \times \frac{28}{3} = \frac{14}{3} = 4.67$ km/h.
31. **(C) 624 km** — Diff in speed $= 6$ km/h gives $48$ km in $\frac{48}{6} = 8$ hr. Total distance $= (36 + 42) \times 8 = 78 \times 8 = 624$ km.
32. **(D) 36 sec** — Total distance $= 240 + 120 = 360$ m. $S_{\text{rel}} = 36$ km/h $= 10$ m/s $\Rightarrow T = 36$ sec.
33. **(A) 16/3 km/h** — $B=8, U = \frac{8}{3} \Rightarrow S = B - U = 8 - \frac{8}{3} = \frac{16}{3}$ km/h.
34. **(B) 720 km/h** — Distance $= 1200$ km. Speed $= \frac{1200}{5/3} = 720$ km/h.
35. **(C) 37 min** — Net $+3$ m in $2$ min. Reach $54$ m in $18$ cycles $= 36$ min. Min $37$: climbs $+6$ m $= 60$ m (top!).
36. **(D) 3.3 km** — $330 \times 10 = 3300$ m $= 3.3$ km.
37. **(A) 20 m/s** — $\frac{160 + 240}{20} = 20$ m/s.
38. **(B) 10 km/h** — $\frac{24}{B+2} + \frac{24}{B-2} = 5$. Testing $B=10$: $\frac{24}{12} + \frac{24}{8} = 2 + 3 = 5$ hours.
39. **(C) 480 sec** — $S_{\text{rel}} = 27 - 18 = 9$ km/h $= 2.5$ m/s. $T = \frac{1200}{2.5} = 480$ sec.
40. **(D) 6 sec** — $S_{\text{rel}} = 66$ km/h $= \frac{55}{3}$ m/s. $T = \frac{110}{55/3} = 6$ sec.
41. **(A) 30 km** — $\frac{x}{10} + \frac{x}{15} = 5 \Rightarrow \frac{5x}{30} = 5 \Rightarrow x = 30$ km.
42. **(B) 72 km/h** — $\frac{600}{30} = 20$ m/s $= 72$ km/h.
43. **(C) 15 km/h** — $\frac{18 + 12}{2} = 15$ km/h.
44. **(D) 4 km/h** — $\frac{10 + 14}{2 + 4} = \frac{24}{6} = 4$ km/h.
45. **(A) 60 km/h** — $45 \times \frac{40}{60} = 30$ km. Speed $= \frac{30}{0.5} = 60$ km/h.
46. **(B) 10 sec** — $S_{\text{rel}} = 108$ km/h $= 30$ m/s. $T = \frac{140 + 160}{30} = 10$ sec.
47. **(C) 12 hours** — $D = \frac{36}{4} = 9$ km/h $\Rightarrow B = 9 - 3 = 6$ km/h $\Rightarrow U = 6 - 3 = 3$ km/h. Time $= \frac{36}{3} = 12$ hours.
48. **(D) 54 km/h** — $15 \times \frac{18}{5} = 54$ km/h.
49. **(A) 72 km/h** — $S = \frac{200}{10} = 20$ m/s $= 72$ km/h.
50. **(B) 5 : 4** — Speed ratio $= \text{inverse of time ratio} = 12.5 : 10 = 5 : 4$.
51. **(C) 3.5 km/h** — $D = 12$ km/h, $U = 5$ km/h $\Rightarrow S = \frac{12 - 5}{2} = 3.5$ km/h.
52. **(D) 200 km** — $80 \times 2.5 = 200$ km.

---

## 11. Quick Revision Notes & Exam Tips

- $\text{km/h} \times \frac{5}{18} = \text{m/s}$; $\text{m/s} \times \frac{18}{5} = \text{km/h}$.
- Always check whether the train is crossing a **pole/man** ($L_1$) or a **platform/tunnel/another train** ($L_1 + L_2$).
- In Boats & Streams, $D > B > U$ is always true.

---

## 12. Important Formulas for Examination Revision

- $\text{Average Speed (equal distances)} = \frac{2xy}{x+y}$
- $B = \frac{D + U}{2},\; S = \frac{D - U}{2}$
- $d = \frac{S_1 S_2}{|S_1 - S_2|} \times \Delta T$

---

## 13. Verified References

- ASRB / ICAR Technical Assistant (T-3 / T-4) Examination Portal: https://www.asrb.gov.in/
- NCERT Class 7–10 Mathematics & Physics (Motion, Speed, Linear Equations): https://ncert.nic.in/textbook.php
