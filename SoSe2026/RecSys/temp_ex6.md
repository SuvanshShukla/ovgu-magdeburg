# RecSys Exercise 6

## 1. Stream Recommender (SR) with 3-NN

This recommender uses a **sliding window of five observations** and derives labels via **3-NN majority voting**. The ground truth "Like?" labels are taken from **Table 1: Stream of scientific paper**.

*   **Ground Truth Labels**: $t_1=1, t_2=1, t_3=0, t_4=1, t_5=0, t_6=0, t_7=0, t_8=1, t_9=0, t_{10}=1$.

**(a) 3-NN for observation at $t_6$**
*   **Similarity values**: $t_1: 0.4, t_2: 0.3, t_3: 0.7, t_4: 0.8, t_5: 0.8$.
*   **3 Nearest Neighbors**: $t_4, t_5,$ and $t_3$ (highest similarity values).
*   **Predicted Label**: The labels for these neighbors are $t_4(1), t_5(0),$ and $t_3(0)$. Majority vote is **0 (No)**.
*   **Prediction Result**: **Correct**. The actual label for $t_6$ is 0.

**(b) Sliding window at $t_7$**
The sliding window contains the five most recent observations *prior* to the current timepoint.
*   **Observations**: **{$t_2, t_3, t_4, t_5, t_6$}**.

**(c) 3-NN for $t_7$**
*   **Neighbors**: $t_3, t_4, t_6$ (all similarity 0.75).
*   **Predicted Label**: Labels are $t_3(0), t_4(1),$ and $t_6(0)$. Majority vote is **0 (No)**.
*   **Prediction Result**: **Correct**. The actual label for $t_7$ is 0.

**(d) Predicted labels for $t_8, t_9, t_{10}$**

| Time | 3-NN Neighbors | Labels of Neighbors | Predicted Label | Actual Label | Correct? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$t_8$** | $t_5, t_6, t_7$ | $0, 0, 0$ | **0** | 1 | **Wrong** |
| **$t_9$** | $t_5, t_6, t_8$ | $0, 0, 1$ | **0** | 0 | **Correct** |
| **$t_{10}$** | $t_5, t_8, t_9$ | $0, 1, 0$ | **0** | 1 | **Wrong** |

---

### 2. Incremental Recall (IR@4)

Incremental Recall at Rank 4 (IR@4) measures the fraction of relevant movies that appear within the **top 4 positions** of their respective recommendation lists. There are 8 relevant movies in set **R**.

*   **Evaluation of Figures 1 & 4**:
    1.  *The Others*: Rank 7 (Fail)
    2.  *Paranormal Activity*: Rank 6 (Fail)
    3.  *Seven*: Rank 5 (Fail)
    4.  *The Sixth Sense*: Rank 2 (**Hit**)
    5.  *The Ring*: Rank 4 (**Hit**)
    6.  *The Conjuring*: Rank 2 (**Hit**)
    7.  *The Possession*: Rank 4 (**Hit**)
    8.  *The Haunting of Hill House*: Rank 1 (**Hit**)

*   **Calculation**:
    *   Total Hits = 5.
    *   **IR@4** = $5 / 8 = \mathbf{0.625}$ **(62.5%)**.

---

### 3. Time-Aware Baseline Predictor Updates

The system updates latent parameters based on errors ($e_{u,i}$) for each rating in **Table 2**. Parameters include user bias ($b_u$), user drift ($\alpha_u$), user start time ($t_u$), item bias ($b_i$), and bin-specific item bias ($b_{i,Bin(t)}$). 
*   **Bins**: Bin1 =[0,10], Bin2 =[11,20].

| Time | User | Item | Latent Parameters Updated |
| :--- | :--- | :--- | :--- |
| **1** | $u_1$ | $i_3$ | $b_{u1}, \alpha_{u1}, t_{u1}, b_{i3}, b_{i3,Bin1}$ |
| **4** | $u_3$ | $i_3$ | $b_{u3}, \alpha_{u3}, t_{u3}, b_{i3}, b_{i3,Bin1}$ |
| **8** | $u_2$ | $i_1$ | $b_{u2}, \alpha_{u2}, t_{u2}, b_{i1}, b_{i1,Bin1}$ |
| **12** | $u_2$ | $i_3$ | $b_{u2}, \alpha_{u2}, t_{u2}, b_{i3}, b_{i3,Bin2}$ |
| **14** | $u_1$ | $i_2$ | $b_{u1}, \alpha_{u1}, t_{u1}, b_{i2}, b_{i2,Bin2}$ |
| **16** | $u_3$ | $i_2$ | $b_{u3}, \alpha_{u3}, t_{u3}, b_{i2}, b_{i2,Bin2}$ |
| **17** | $u_4$ | $i_1$ | $b_{u4}, \alpha_{u4}, t_{u4}, b_{i1}, b_{i1,Bin2}$ |

---

### 4. Timestamped Evaluation

**(a) Train/Test Split**
*   **$T_{train}$ ($t_1$ to $t_5$)**: ($u_1, 12M, 5$), ($u_2, Tit, 4$), ($u_1, BH, 5$), ($u_2, NB, 5$), ($u_1, Tit, 2$).
*   **$T_{test}$ ($t_6$ to $t_{10}$)**: ($u_3, FC, 4$), ($u_1, SS, 4$), ($u_2, Vow, 2$), ($u_3, AA, 5$), ($u_1, NB, 3$).
*   **Number of test predictions**: **5**.

**(b) Stream Prediction Accuracy**
Using **Table 4: Stream predictions**:
*   $t_6$: Pred Yes / Act Yes (Correct)
*   $t_7$: Pred No / Act Yes (Wrong)
*   $t_8$: Pred No / Act No (Correct)
*   $t_9$: Pred Yes / Act Yes (Correct)
*   $t_{10}$: Pred Yes / Act No (Wrong)
*   **Accuracy**: $3 / 5 = \mathbf{0.6}$ **(60%)**.

**(c) Realism and the Split Problem**
*   **Realism**: Time-aware evaluation is more realistic because it simulates future deployment by ensuring the system only uses **past data** to predict the future. Random splits can lead to "data leakage," where future information inadvertently helps predict past interactions.
*   **Problem with inactive users**: If a user has no interactions after the split time, they cannot be evaluated in the test set. This reduces **user-space coverage** for the evaluation. The system also loses the ability to determine if it has successfully adapted to that specific user's evolving preferences.
