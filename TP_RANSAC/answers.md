# TP 3D Modelling — Plane detection by RANSAC

**Course:** RO17 — ENSTA
**Author:** Júlia Ellen Dias Leite

## Question 1

> *What does the prominent plane represent in the cloud? How many points does it count?*

- **Represents:** The floor of the room (horizontal plane)
- **Number of points:** 136,198 out of 412,756 points in total

| Full point cloud | Best plane | Remaining points |
|:---:|:---:|:---:|
| ![Full point cloud](images/single_all_points.jpg) | ![Best plane](images/single_best_plane.jpg) | ![Remaining points](images/single_remaining_points.jpg) |

---

## Question 2

> *How many tries do you need to get 99% chance of finding this plane?*

**Notation:**

- $N$: total number of points in the cloud = 412,756
- $n$: number of points in the plane = 136,198
- $k$: number of tries needed to get 99% chance of finding the plane

**Reasoning:**

1. Probability that one sampled point belongs to the plane: number of points in the plane / total number of points = $n/N$
2. Probability that all 3 sampled points belong to the plane: $(n/N)^3$
3. Probability of failing in $k$ tries: $(1 - (n/N)^3)^k$
4. Condition for 99% success: $(1 - (n/N)^3)^k < 0.01$

$$
k = \text{ceil}\left(\frac{\log(0.01)}{\log(1 - (n/N)^3)}\right)
$$

**Numerical result:**

$$
\frac{n}{N} \approx 0.330 \quad\Rightarrow\quad \left(\frac{n}{N}\right)^3 \approx 0.0359 \quad\Rightarrow\quad k = \text{ceil}(125.86) = 126 \text{ tries}
$$

---

## Question 3

> *Show a screenshot of the extracted planes. Are you satisfied with the extraction? Explain what produces this behaviour.*

| Full point cloud | Extracted planes | Remaining points |
|:---:|:---:|:---:|
| ![Full point cloud](images/multi_all_points.jpg) | ![Extracted planes](images/multi_best_planes.jpg) | ![Remaining points](images/multi_remaining_pointss.jpg) |

### Individual planes

| Plane | Screenshot | What it corresponds to |
|:---:|:---:|---|
| 1 | ![Plane 1](images/multi_plane_1.jpg) | The floor |
| 2 | ![Plane 2](images/multi_plane_2.jpg) | Tables and part of the wall |
| 3 | ![Plane 3](images/multi_plane_3.jpg) | Part of the chair seats and part of the wall |
| 4 | ![Plane 4](images/multi_plane_4.jpg) | Parts of the wall that are on the same plane |
| 5 | ![Plane 5](images/multi_plane_5.jpg) | Other part of the chair seats and part of the wall |

**Observations:** The planes extracted contain points that do not correspond to the same physical object, and their separation cuts through objects. The planes that include the top of the tables also include points from the walls.

**Explanation:** With the criterion of maximizing the number of points in the plane, the algorithm tends to select planes that contain more points, which are often horizontal surfaces like floors and tables, since they also include the points from the segments of the walls that cross this plane. That is reinforced by the fact that most walls are not on the same plane and therefore each wall would be detected as a separate plane with fewer points.
