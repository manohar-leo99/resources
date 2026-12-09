# Geometry, Trigonometry and Mensuration — Complete Learning Guide

**Target Exam:** ICAR Technical Assistant (T-3) & Senior Technical Assistant (T-4) Preliminary Examination (Paper-I)  
**Syllabus Section:** Quantitative Aptitude (Geometry, Trigonometry, Heights & Distances, 2D & 3D Mensuration)  
**Last Updated:** 2026-12-08  

---

## 1. Topic Introduction & Practical Example

An agricultural engineer needs to design a **cylindrical grain silo** of radius $7\text{ m}$ and height $10\text{ m}$ topped with a **conical roof** of height $3\text{ m}$, and also measure the height of a nearby water tower using a **clinometer angle of $30^\circ$**. Calculating the silo's storage volume requires **3D Mensuration**, measuring the tower uses **Trigonometry (Heights & Distances)**, and verifying structural angles uses **Geometry**. Together, these three pillars form the highest-formula-density portion of ICAR Paper-I.

---

## 2. Learning Objectives

After completing this module, you will be able to:
- Apply properties of **triangles** (centroid, incentre, circumcentre, orthocentre, congruence, similarity), **circles** (chords, tangents, common tangents, angles), and **regular polygons**.
- Convert between degrees and radians, evaluate standard trigonometric ratios ($0^\circ$ to $90^\circ$), and apply trigonometric identities and complementary-angle rules.
- Solve **Heights & Distances** problems using $30^\circ\text{–}60^\circ\text{–}90^\circ$ and $45^\circ\text{–}45^\circ\text{–}90^\circ$ triangles.
- Compute area, surface area, and volume for **Right Prism, Cylinder, Cone, Sphere, Hemisphere, Rectangular Parallelepiped (Cuboid), and Right Pyramid** (triangular & square base).

---

## 3. Basic Concepts (Beginner to Exam Level)

### A. Geometry
- **Triangle Centres:**
  - **Centroid ($G$):** Intersection of medians; divides each median in **$2 : 1$** from vertex.
  - **Incentre ($I$):** Intersection of angle bisectors; equidistant from all 3 sides ($\angle BIC = 90^\circ + \frac{\angle A}{2}$).
  - **Circumcentre ($O$):** Intersection of perpendicular bisectors; equidistant from all 3 vertices ($\angle BOC = 2\angle A$).
  - **Orthocentre ($H$):** Intersection of altitudes ($\angle BHC = 180^\circ - \angle A$).
- **Congruence & Similarity:**
  - **Congruent** ($\cong$): Same shape AND same size (SSS, SAS, ASA, AAS, RHS).
  - **Similar** ($\sim$): Same shape (AA, SAS, SSS); ratio of areas $= (\text{ratio of corresponding sides})^2$.
- **Circles:**
  - Equal chords subtend equal angles at the centre.
  - Angle subtended by an arc at the centre is **double** the angle at the remaining circle; angle in a **semicircle is $90^\circ$**.
  - Tangent is perpendicular to radius at contact point; two tangents from an external point are **equal in length**.
  - **Direct Common Tangent (DCT):** $\sqrt{d^2 - (r_1 - r_2)^2}$; **Transverse Common Tangent (TCT):** $\sqrt{d^2 - (r_1 + r_2)^2}$.
- **Regular Polygon ($n$ sides):**
  - Sum of interior angles $= (n - 2) \times 180^\circ$; Each exterior angle $= \frac{360^\circ}{n}$; Number of diagonals $= \frac{n(n-3)}{2}$.

### B. Trigonometry
- **Degree & Radian:** $\pi\text{ radians} = 180^\circ \Rightarrow 1\text{ rad} \approx 57.3^\circ$; $\text{Deg} \rightarrow \text{Rad}$ multiply by $\frac{\pi}{180}$.
- **Ratios (SOH-CAH-TOA):** $\sin\theta = \frac{P}{H}$, $\cos\theta = \frac{B}{H}$, $\tan\theta = \frac{P}{B}$.
- **Complementary Angles:** $\sin(90^\circ - \theta) = \cos\theta$, $\tan(90^\circ - \theta) = \cot\theta$, $\sec(90^\circ - \theta) = \csc\theta$.

---

## 4. Important Formulas & Formula Explanations

| Shape / Topic | Formula | Explanation & Condition |
| :--- | :--- | :--- |
| **Trig Identities** | $\sin^2\theta + \cos^2\theta = 1$ | Also $1+\tan^2\theta = \sec^2\theta$; $1+\cot^2\theta = \csc^2\theta$. |
| **Cuboid (Rect. Parallelepiped)** | $\text{Vol} = lbh,\; \text{TSA} = 2(lb+bh+hl)$ | Space diagonal $= \sqrt{l^2 + b^2 + h^2}$. |
| **Cube (side $a$)** | $\text{Vol} = a^3,\; \text{TSA} = 6a^2$ | Diagonal $= a\sqrt{3}$. |
| **Right Prism** | $\text{Vol} = \text{Base Area} \times h,\; \text{LSA} = \text{Base Perim} \times h$ | $\text{TSA} = \text{LSA} + 2(\text{Base Area})$. |
| **Right Circular Cylinder** | $\text{Vol} = \pi r^2 h,\; \text{CSA} = 2\pi r h$ | $\text{TSA} = 2\pi r(r + h)$. |
| **Right Circular Cone** | $\text{Vol} = \frac{1}{3}\pi r^2 h,\; \text{CSA} = \pi r l$ | Slant height $l = \sqrt{r^2 + h^2}$; $\text{TSA} = \pi r(r+l)$. |
| **Sphere & Hemisphere** | Sphere: $\text{Vol} = \frac{4}{3}\pi r^3,\; \text{SA} = 4\pi r^2$ | Hemisphere: $\text{Vol} = \frac{2}{3}\pi r^3,\; \text{CSA} = 2\pi r^2,\; \text{TSA} = 3\pi r^2$. |
| **Right Pyramid** | $\text{Vol} = \frac{1}{3} \times \text{Base Area} \times h$ | $\text{LSA} = \frac{1}{2} \times \text{Base Perim} \times \text{Slant Height } l$. |

---

## 5. Step-by-Step Solved Problems

### Example 1: Similarity & Areas
**Question:** Two similar triangles have corresponding sides in the ratio $3 : 5$. If the area of the smaller triangle is $27\text{ cm}^2$, find the area of the larger triangle.  
- **Rule:** $\frac{\text{Area}_1}{\text{Area}_2} = \left(\frac{s_1}{s_2}\right)^2$.  
- **Step-by-Step:** $\frac{27}{\text{Area}_2} = \left(\frac{3}{5}\right)^2 = \frac{9}{25} \Rightarrow \text{Area}_2 = \frac{27 \times 25}{9} = \mathbf{75\text{ cm}^2}$.

### Example 2: Heights & Distances
**Question:** From a point $20\text{ m}$ away from the foot of a tower, the angle of elevation of its top is $60^\circ$. Find the height of the tower.  
- **Step-by-Step:** $\tan 60^\circ = \frac{h}{20} \Rightarrow \sqrt{3} = \frac{h}{20} \Rightarrow h = \mathbf{20\sqrt{3}\text{ m}}$.

### Example 3: Square-Base Right Pyramid
**Question:** Find the volume of a right pyramid with a square base of side $6\text{ cm}$ and vertical height $10\text{ cm}$.  
- **Step-by-Step:**
  1. $\text{Base Area} = 6^2 = 36\text{ cm}^2$.
  2. $\text{Volume} = \frac{1}{3} \times 36 \times 10 = \mathbf{120\text{ cm}^3}$.

---

## 6. Shortcuts & Mental Maths Techniques

1. **Pythagorean Triplets:** Memorize $(3,4,5)$, $(5,12,13)$, $(7,24,25)$, $(8,15,17)$, $(9,40,41)$ and their multiples—saves massive time in right triangles, cones ($r, h, l$), and chords!
2. **Height & Distance Ratios:**
   - $30^\circ\text{–}60^\circ\text{–}90^\circ \Rightarrow$ sides are $1 : \sqrt{3} : 2$.
   - $45^\circ\text{–}45^\circ\text{–}90^\circ \Rightarrow$ sides are $1 : 1 : \sqrt{2}$.
3. **$\sec\theta + \tan\theta = k$:** Immediately $\sec\theta - \tan\theta = \frac{1}{k}$ (because $\sec^2\theta - \tan^2\theta = 1$). Similarly for $\csc\theta \pm \cot\theta$.
4. **Sphere–Cylinder–Cone Volume Ratio:** For equal radius $r$ and height $h = 2r$, $\text{Cone} : \text{Sphere} : \text{Cylinder} = 1 : 2 : 3$!

---

## 7. Common Mistakes & Examination Traps

- **Trap 1 (Hemisphere TSA):** Using $2\pi r^2$ instead of **$3\pi r^2$** for Total Surface Area of a solid hemisphere (the flat circular base adds $\pi r^2$!).
- **Trap 2 (Pyramid vs Prism):** Forgetting the **$\frac{1}{3}$** factor in Pyramid/Cone volume, or forgetting **$\frac{1}{2}$** in Pyramid LSA.
- **Trap 3 (Common Tangents):** Confusing DCT ($\sqrt{d^2 - (r_1 - r_2)^2}$) with TCT ($\sqrt{d^2 - (r_1 + r_2)^2}$).

---

## 8. Warm-Up Practice Exercises

1. Find each interior angle of a regular hexagon ($n=6$). *(Ans: $120^\circ$)*
2. Convert $60^\circ$ into radians. *(Ans: $\frac{\pi}{3}$)*
3. If $\sin\theta = \frac{3}{5}$, find $\tan\theta$ (acute $\theta$). *(Ans: $\frac{3}{4}$)*
4. Find the volume of a cylinder of radius $7\text{ cm}$ and height $10\text{ cm}$ ($\pi = 22/7$). *(Ans: $1540\text{ cm}^3$)*

---

## 9. 52 Exam-Oriented MCQs (`[Practice Question]`)

1. `[Practice Question]` In $\triangle ABC$, $I$ is the incentre and $\angle A = 50^\circ$. Find $\angle BIC$.
   (A) 115 deg  (B) 100 deg  (C) 125 deg  (D) 130 deg
2. `[Practice Question]` In $\triangle ABC$, $O$ is the circumcentre and $\angle A = 65^\circ$. Find $\angle BOC$.
   (A) 65 deg  (B) 130 deg  (C) 115 deg  (D) 155 deg
3. `[Practice Question]` In $\triangle ABC$, $G$ is the centroid and median $AD = 12$ cm. Find the length of $AG$.
   (A) 4 cm  (B) 6 cm  (C) 8 cm  (D) 9 cm
4. `[Practice Question]` Two similar triangles have areas $64\text{ cm}^2$ and $121\text{ cm}^2$. Find the ratio of their corresponding sides.
   (A) 4 : 11  (B) 64 : 121  (C) 11 : 8  (D) 8 : 11
5. `[Practice Question]` A chord of length $16$ cm is at a distance of $6$ cm from the centre of a circle. Find the radius of the circle.
   (A) 10 cm  (B) 8 cm  (C) 12 cm  (D) 14 cm
6. `[Practice Question]` From a point $P$ at distance $13$ cm from the centre of a circle of radius $5$ cm, a tangent $PT$ is drawn. Find the length of $PT$.
   (A) 8 cm  (B) 12 cm  (C) 10 cm  (D) 14 cm
7. `[Practice Question]` Two circles of radii $8$ cm and $3$ cm have centres $13$ cm apart. Find the length of their Direct Common Tangent (DCT).
   (A) 10 cm  (B) 14 cm  (C) 12 cm  (D) 15 cm
8. `[Practice Question]` Two circles of radii $5$ cm and $3$ cm have centres $10$ cm apart. Find the length of their Transverse Common Tangent (TCT).
   (A) 4 cm  (B) 9 cm  (C) 8 cm  (D) 6 cm
9. `[Practice Question]` How many diagonals does a regular octagon ($n = 8$) have?
   (A) 20  (B) 16  (C) 24  (D) 28
10. `[Practice Question]` Each exterior angle of a regular polygon is $40^\circ$. How many sides does it have?
    (A) 8  (B) 9  (C) 10  (D) 12
11. `[Practice Question]` Convert $135^\circ$ into radians.
    (A) 2pi/3  (B) 5pi/6  (C) 3pi/4  (D) 3pi/5
12. `[Practice Question]` Convert $\frac{5\pi}{6}$ radians into degrees.
    (A) 120 deg  (B) 135 deg  (C) 160 deg  (D) 150 deg
13. `[Practice Question]` If $\cos\theta = \frac{5}{13}$ ($0^\circ < \theta < 90^\circ$), find $\sin\theta + \tan\theta$.
    (A) 216/65  (B) 12/13  (C) 144/65  (D) 17/13
14. `[Practice Question]` Evaluate: $\sin^2 25^\circ + \sin^2 65^\circ$.
    (A) 0  (B) 1  (C) 1/2  (D) 2
15. `[Practice Question]` Evaluate: $\tan 15^\circ \cdot \tan 25^\circ \cdot \tan 65^\circ \cdot \tan 75^\circ$.
    (A) 0  (B) sqrt(3)  (C) 1  (D) 1/sqrt(3)
16. `[Practice Question]` If $\sec\theta + \tan\theta = 4$, find $\sec\theta - \tan\theta$.
    (A) 4  (B) 0.5  (C) 2  (D) 0.25
17. `[Practice Question]` Evaluate: $\frac{\sin 30^\circ + \tan 45^\circ}{\cos 60^\circ + \cot 45^\circ}$.
    (A) 1  (B) 1/2  (C) 3/2  (D) 2
18. `[Practice Question]` A ladder $10$ m long leans against a wall making an angle of $30^\circ$ with the ground. How high up the wall does it reach?
    (A) 5*sqrt(3) m  (B) 5 m  (C) 10/sqrt(3) m  (D) 8 m
19. `[Practice Question]` The shadow of a vertical pole is $\sqrt{3}$ times its height. Find the angle of elevation of the Sun.
    (A) 60 deg  (B) 45 deg  (C) 30 deg  (D) 75 deg
20. `[Practice Question]` Find the area of a circle whose circumference is $44$ cm ($\pi = 22/7$).
    (A) 144 cm^2  (B) 308 cm^2  (C) 176 cm^2  (D) 154 cm^2
21. `[Practice Question]` Find the area of an equilateral triangle of side $8$ cm.
    (A) 16*sqrt(3) cm^2  (B) 12*sqrt(3) cm^2  (C) 8*sqrt(3) cm^2  (D) 32*sqrt(3) cm^2
22. `[Practice Question]` Find the area of a rhombus whose diagonals are $12$ cm and $16$ cm.
    (A) 48 cm^2  (B) 96 cm^2  (C) 84 cm^2  (D) 192 cm^2
23. `[Practice Question]` Find the length of the longest rod that can be placed in a cuboid (rectangular parallelepiped) of dimensions $12\text{ m} \times 4\text{ m} \times 3\text{ m}$.
    (A) 15 m  (B) 14 m  (C) 13 m  (D) 19 m
24. `[Practice Question]` Find the Total Surface Area (TSA) of a cube of volume $343\text{ cm}^3$.
    (A) 196 cm^2  (B) 245 cm^2  (C) 343 cm^2  (D) 294 cm^2
25. `[Practice Question]` Find the Curved Surface Area (CSA) of a right circular cylinder of radius $7$ cm and height $15$ cm ($\pi = 22/7$).
    (A) 660 cm^2  (B) 440 cm^2  (C) 770 cm^2  (D) 880 cm^2
26. `[Practice Question]` Find the volume of a right circular cone of radius $6$ cm and height $7$ cm ($\pi = 22/7$).
    (A) 220 cm^3  (B) 264 cm^3  (C) 308 cm^3  (D) 396 cm^3
27. `[Practice Question]` A cone has radius $3$ cm and height $4$ cm. Find its Curved Surface Area in terms of $\pi$.
    (A) 12*pi cm^2  (B) 18*pi cm^2  (C) 15*pi cm^2  (D) 24*pi cm^2
28. `[Practice Question]` Find the surface area of a sphere of radius $7$ cm ($\pi = 22/7$).
    (A) 308 cm^2  (B) 462 cm^2  (C) 770 cm^2  (D) 616 cm^2
29. `[Practice Question]` Find the Total Surface Area (TSA) of a solid hemisphere of radius $7$ cm ($\pi = 22/7$).
    (A) 462 cm^2  (B) 308 cm^2  (C) 616 cm^2  (D) 924 cm^2
30. `[Practice Question]` A right prism has a triangular base of sides $3, 4, 5$ cm and height $10$ cm. Find its volume.
    (A) 30 cm^3  (B) 60 cm^3  (C) 90 cm^3  (D) 120 cm^3
31. `[Practice Question]` Find the volume of a regular right pyramid with a square base of side $9$ cm and height $8$ cm.
    (A) 144 cm^3  (B) 192 cm^3  (C) 216 cm^3  (D) 288 cm^3
32. `[Practice Question]` A solid metallic sphere of radius $6$ cm is melted and recast into small spheres of radius $2$ cm. How many small spheres are formed?
    (A) 9  (B) 18  (C) 36  (D) 27
33. `[Practice Question]` In a cyclic quadrilateral $ABCD$, $\angle A = 75^\circ$. Find $\angle C$.
    (A) 105 deg  (B) 95 deg  (C) 75 deg  (D) 115 deg
34. `[Practice Question]` An angle subtended by a diameter at any point on the circumference of a circle is:
    (A) 45 deg  (B) 90 deg  (C) 60 deg  (D) 180 deg
35. `[Practice Question]` If $\sin A = \cos A$ ($0^\circ \le A \le 90^\circ$), find $A$.
    (A) 30 deg  (B) 60 deg  (C) 45 deg  (D) 90 deg
36. `[Practice Question]` Find the area of a trapezium whose parallel sides are $10$ cm and $14$ cm, and the distance between them is $6$ cm.
    (A) 60 cm^2  (B) 96 cm^2  (C) 84 cm^2  (D) 72 cm^2
37. `[Practice Question]` If the perimeter of a semicircle is $36$ cm ($\pi = 22/7$), find its radius.
    (A) 7 cm  (B) 5 cm  (C) 10 cm  (D) 14 cm
38. `[Practice Question]` A right pyramid has an equilateral triangular base of side $6$ cm and vertical height $4\sqrt{3}$ cm. Find its volume.
    (A) 24 cm^3  (B) 36 cm^3  (C) 48 cm^3  (D) 72 cm^3
39. `[Practice Question]` In $\triangle ABC$, $DE \parallel BC$ with $D$ on $AB$ and $E$ on $AC$. If $AD = 2$ cm, $DB = 4$ cm, and $AE = 3$ cm, find $EC$.
    (A) 4 cm  (B) 5 cm  (C) 6 cm  (D) 9 cm
40. `[Practice Question]` If $\tan\theta + \cot\theta = 2$, find $\tan^2\theta + \cot^2\theta$.
    (A) 1  (B) 4  (C) 3  (D) 2
41. `[Practice Question]` A cylinder and a cone have equal radii and equal heights. What is the ratio of the volume of the cylinder to that of the cone?
    (A) 3 : 1  (B) 2 : 3  (C) 1 : 3  (D) 3 : 2
42. `[Practice Question]` Find the Lateral Surface Area (LSA) of a right prism whose base perimeter is $24$ cm and height is $10$ cm.
    (A) 120 cm^2  (B) 240 cm^2  (C) 180 cm^2  (D) 480 cm^2
43. `[Practice Question]` Two angles of a triangle are $48^\circ$ and $62^\circ$. Find the third angle.
    (A) 60 deg  (B) 80 deg  (C) 70 deg  (D) 90 deg
44. `[Practice Question]` If $\sin 3A = \cos(A - 26^\circ)$ where $3A$ is acute, find $A$.
    (A) 25 deg  (B) 27 deg  (C) 31 deg  (D) 29 deg
45. `[Practice Question]` A rectangular field is $80$ m long and $60$ m wide. Find the length of its diagonal.
    (A) 100 m  (B) 90 m  (C) 110 m  (D) 120 m
46. `[Practice Question]` The volume of a hemisphere of radius $3$ cm in terms of $\pi$ is:
    (A) 9*pi cm^3  (B) 18*pi cm^3  (C) 27*pi cm^3  (D) 36*pi cm^3
47. `[Practice Question]` Find the sum of all interior angles of a pentagon ($n = 5$).
    (A) 360 deg  (B) 720 deg  (C) 540 deg  (D) 900 deg
48. `[Practice Question]` In a circle, two chords $AB$ and $CD$ intersect internally at $P$. If $AP = 4$ cm, $PB = 6$ cm, and $CP = 3$ cm, find $PD$.
    (A) 6 cm  (B) 7 cm  (C) 9 cm  (D) 8 cm
49. `[Practice Question]` If the radius of a sphere is doubled, its volume increases by how many times?
    (A) 8 times  (B) 4 times  (C) 6 times  (D) 2 times
50. `[Practice Question]` Find the value of $\cos 0^\circ + \sin 90^\circ + \sqrt{2}\sin 45^\circ$.
    (A) 1  (B) 3  (C) 2  (D) 4
51. `[Practice Question]` A right circular cylinder has base radius $5$ cm and height $8$ cm. Find its volume in terms of $\pi$.
    (A) 100*pi cm^3  (B) 150*pi cm^3  (C) 200*pi cm^3  (D) 400*pi cm^3
52. `[Practice Question]` From the top of a $60$-m-high cliff, the angle of depression of a boat is $45^\circ$. Find the distance of the boat from the base of the cliff.
    (A) 30 m  (B) 45 m  (C) 60*sqrt(3) m  (D) 60 m

---

## 10. Answer Key with Detailed Solutions

1. **(A) 115 deg** — $\angle BIC = 90^\circ + \frac{50^\circ}{2} = 90^\circ + 25^\circ = 115^\circ$.
2. **(B) 130 deg** — $\angle BOC = 2\angle A = 2 \times 65^\circ = 130^\circ$.
3. **(C) 8 cm** — Centroid divides median in $2:1$, so $AG = \frac{2}{3} \times 12 = 8$ cm.
4. **(D) 8 : 11** — Ratio of sides $= \sqrt{\frac{64}{121}} = \frac{8}{11}$.
5. **(A) 10 cm** — Half-chord $= 8$ cm, distance $= 6$ cm $\Rightarrow r = \sqrt{8^2 + 6^2} = 10$ cm.
6. **(B) 12 cm** — $PT = \sqrt{13^2 - 5^2} = \sqrt{169 - 25} = 12$ cm.
7. **(C) 12 cm** — $\text{DCT} = \sqrt{13^2 - (8 - 3)^2} = \sqrt{169 - 25} = 12$ cm.
8. **(D) 6 cm** — $\text{TCT} = \sqrt{10^2 - (5 + 3)^2} = \sqrt{100 - 64} = 6$ cm.
9. **(A) 20** — $\frac{8(8 - 3)}{2} = \frac{40}{2} = 20$.
10. **(B) 9** — $n = \frac{360^\circ}{40^\circ} = 9$.
11. **(C) 3pi/4** — $135 \times \frac{\pi}{180} = \frac{3\pi}{4}$.
12. **(D) 150 deg** — $\frac{5 \times 180^\circ}{6} = 150^\circ$.
13. **(A) 216/65** — $P = 12, B = 5, H = 13$. $\sin\theta + \tan\theta = \frac{12}{13} + \frac{12}{5} = \frac{60 + 156}{65} = \frac{216}{65}$.
14. **(B) 1** — $\sin 65^\circ = \cos 25^\circ \Rightarrow \sin^2 25^\circ + \cos^2 25^\circ = 1$.
15. **(C) 1** — $\tan 75^\circ = \cot 15^\circ$, $\tan 65^\circ = \cot 25^\circ \Rightarrow$ pairs cancel to $1 \times 1 = 1$.
16. **(D) 0.25** — $\sec\theta - \tan\theta = \frac{1}{4} = 0.25$.
17. **(A) 1** — $\frac{0.5 + 1}{0.5 + 1} = 1$.
18. **(B) 5 m** — $h = 10 \sin 30^\circ = 10 \times \frac{1}{2} = 5$ m.
19. **(C) 30 deg** — $\tan\theta = \frac{h}{h\sqrt{3}} = \frac{1}{\sqrt{3}} \Rightarrow \theta = 30^\circ$.
20. **(D) 154 cm^2** — $2\pi r = 44 \Rightarrow r = 7$ cm. Area $= \frac{22}{7} \times 7^2 = 154\text{ cm}^2$.
21. **(A) 16*sqrt(3) cm^2** — $\frac{\sqrt{3}}{4} a^2 = \frac{\sqrt{3}}{4} \times 64 = 16\sqrt{3}\text{ cm}^2$.
22. **(B) 96 cm^2** — $\frac{1}{2} d_1 d_2 = \frac{1}{2} \times 12 \times 16 = 96\text{ cm}^2$.
23. **(C) 13 m** — $\sqrt{12^2 + 4^2 + 3^2} = \sqrt{144 + 16 + 9} = \sqrt{169} = 13$ m.
24. **(D) 294 cm^2** — $a^3 = 343 \Rightarrow a = 7$ cm. $\text{TSA} = 6(7^2) = 6 \times 49 = 294\text{ cm}^2$.
25. **(A) 660 cm^2** — $2 \times \frac{22}{7} \times 7 \times 15 = 44 \times 15 = 660\text{ cm}^2$.
26. **(B) 264 cm^3** — $\frac{1}{3} \times \frac{22}{7} \times 36 \times 7 = 12 \times 22 = 264\text{ cm}^3$.
27. **(C) 15*pi cm^2** — $l = \sqrt{3^2 + 4^2} = 5$ cm. $\text{CSA} = \pi r l = \pi(3)(5) = 15\pi\text{ cm}^2$.
28. **(D) 616 cm^2** — $4 \times \frac{22}{7} \times 49 = 4 \times 154 = 616\text{ cm}^2$.
29. **(A) 462 cm^2** — $\text{TSA} = 3\pi r^2 = 3 \times \frac{22}{7} \times 49 = 3 \times 154 = 462\text{ cm}^2$.
30. **(B) 60 cm^3** — Base is right triangle ($3,4,5$) $\Rightarrow \text{Base Area} = \frac{1}{2}(3)(4) = 6$. $\text{Vol} = 6 \times 10 = 60\text{ cm}^3$.
31. **(C) 216 cm^3** — $\frac{1}{3} \times 9^2 \times 8 = 27 \times 8 = 216\text{ cm}^3$.
32. **(D) 27** — $N = \left(\frac{6}{2}\right)^3 = 3^3 = 27$.
33. **(A) 105 deg** — Opposite angles of cyclic quad sum to $180^\circ$: $180^\circ - 75^\circ = 105^\circ$.
34. **(B) 90 deg** — Angle in a semicircle is always $90^\circ$.
35. **(C) 45 deg** — $\tan A = 1 \Rightarrow A = 45^\circ$.
36. **(D) 72 cm^2** — $\frac{1}{2}(10 + 14) \times 6 = 12 \times 6 = 72\text{ cm}^2$.
37. **(A) 7 cm** — $r(\pi + 2) = 36 \Rightarrow r\left(\frac{22}{7} + 2\right) = r\left(\frac{36}{7}\right) = 36 \Rightarrow r = 7$ cm.
38. **(B) 36 cm^3** — $\text{Base Area} = \frac{\sqrt{3}}{4}(36) = 9\sqrt{3}$. $\text{Vol} = \frac{1}{3}(9\sqrt{3})(4\sqrt{3}) = 3 \times 12 = 36\text{ cm}^3$.
39. **(C) 6 cm** — By BPT (Thales' Theorem): $\frac{AD}{DB} = \frac{AE}{EC} \Rightarrow \frac{2}{4} = \frac{3}{EC} \Rightarrow EC = 6$ cm.
40. **(D) 2** — $(\tan\theta + \cot\theta)^2 - 2\tan\theta\cot\theta = 4 - 2 = 2$.
41. **(A) 3 : 1** — $\pi r^2 h : \frac{1}{3}\pi r^2 h = 3 : 1$.
42. **(B) 240 cm^2** — $\text{LSA} = \text{Base Perimeter} \times h = 24 \times 10 = 240\text{ cm}^2$.
43. **(C) 70 deg** — $180^\circ - (48^\circ + 62^\circ) = 70^\circ$.
44. **(D) 29 deg** — $3A + A - 26^\circ = 90^\circ \Rightarrow 4A = 116^\circ \Rightarrow A = 29^\circ$.
45. **(A) 100 m** — $\sqrt{80^2 + 60^2} = 100$ m.
46. **(B) 18*pi cm^3** — $\frac{2}{3}\pi (3^3) = 18\pi\text{ cm}^3$.
47. **(C) 540 deg** — $(5 - 2) \times 180^\circ = 540^\circ$.
48. **(D) 8 cm** — $AP \times PB = CP \times PD \Rightarrow 4 \times 6 = 3 \times PD \Rightarrow PD = 8$ cm.
49. **(A) 8 times** — Volume $\propto r^3 \Rightarrow 2^3 = 8$ times.
50. **(B) 3** — $1 + 1 + \sqrt{2}\left(\frac{1}{\sqrt{2}}\right) = 1 + 1 + 1 = 3$.
51. **(C) 200*pi cm^3** — $\pi(5^2)(8) = 200\pi\text{ cm}^3$.
52. **(D) 60 m** — $\tan 45^\circ = \frac{60}{d} \Rightarrow 1 = \frac{60}{d} \Rightarrow d = 60$ m.

---

## 11. Quick Revision Notes & Exam Tips

- **Triangle Centres:** $I$ (angle bisectors), $O$ (perpendicular bisectors), $G$ (medians, $2:1$), $H$ (altitudes).
- **3D Mensuration:** Prism $= \text{Base Area} \times h$; Pyramid $= \frac{1}{3}\text{Base Area} \times h$.
- **Hemisphere:** $\text{CSA} = 2\pi r^2$, $\text{TSA} = 3\pi r^2$.

---

## 12. Important Formulas for Examination Revision

- $\text{DCT} = \sqrt{d^2 - (r_1 - r_2)^2}$; $\text{TCT} = \sqrt{d^2 - (r_1 + r_2)^2}$
- $\sin^2\theta + \cos^2\theta = 1$; $1+\tan^2\theta=\sec^2\theta$; $1+\cot^2\theta=\csc^2\theta$
- $\text{Cone Vol} = \frac{1}{3}\pi r^2 h$; $\text{Sphere Vol} = \frac{4}{3}\pi r^3$; $\text{Pyramid Vol} = \frac{1}{3}\text{Base Area}\times h$

---

## 13. Verified References

- ASRB / ICAR Technical Assistant (T-3 / T-4) Examination Portal: https://www.asrb.gov.in/
- NCERT Class 9–10 Mathematics (Triangles, Circles, Trigonometry, Surface Areas & Volumes): https://ncert.nic.in/textbook.php
