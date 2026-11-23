This response provides the solutions to the tasks in **Exercise Sheet 4**, based on the provided rating data and recommendation lists.

### 1. Rating Prediction Accuracy

**a) Calculate Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE)**
The test set consists of $|T| = 6$ user-movie pairs.

*   **System A Calculations:**
    *   Errors ($|\hat{r} - r|$): $|4-5|=1, |3-2|=1, |4-5|=1, |5-4|=1, |3-4|=1, |2-1|=1$.
    *   **MAE**: $\frac{\sum |error|}{6} = \frac{6}{6} = \mathbf{1.0}$.
    *   Squared Errors: $1^2, 1^2, 1^2, 1^2, 1^2, 1^2 = 1, 1, 1, 1, 1, 1$.
    *   **RMSE**: $\sqrt{\frac{\sum error^2}{6}} = \sqrt{\frac{6}{6}} = \mathbf{1.0}$.

*   **System B Calculations:**
    *   Errors ($|\hat{r} - r|$): $|5-5|=0, |4-2|=2, |5-5|=0, |2-4|=2, |4-4|=0, |1-1|=0$.
    *   **MAE**: $\frac{0+2+0+2+0+0}{6} = \frac{4}{6} \approx \mathbf{0.67}$.
    *   Squared Errors: $0^2, 2^2, 0^2, 2^2, 0^2, 0^2 = 0, 4, 0, 4, 0, 0$.
    *   **RMSE**: $\sqrt{\frac{0+4+0+4+0+0}{6}} = \sqrt{\frac{8}{6}} = \sqrt{1.33} \approx \mathbf{1.15}$.

**b) Better System and RMSE Sensitivity**
*   **According to MAE**: System B (0.67) is better than System A (1.0).
*   **According to RMSE**: System A (1.0) is better than System B (1.15).
*   **Explanation**: RMSE reacts more strongly to large errors because it **squares the errors** before averaging them. While System B is more accurate on most items, its two 2-point errors are penalized heavily by RMSE.

**c) Avoiding Very Bad Recommendations**
To avoid "very bad" (extreme) errors, **RMSE** is preferred. Because it disproportionately penalizes larger errors, a system with a lower RMSE is less likely to make significant mispredictions for an individual user.

---

### 2. Evaluation of Top-3 Recommendation Lists

Using the relevant movies (Table 2) and Top-3 recommendations (Table 3):

**a) Precision@3 and Recall@3**
*   **$u_1$**: 1 hit (12 Monkeys). **Prec**: $1/3 \approx 0.33$, **Rec**: $1/2 = 0.5$.
*   **$u_2$**: 2 hits (The Notebook, Braveheart). **Prec**: $2/3 \approx 0.67$, **Rec**: $2/2 = 1.0$.
*   **$u_3$**: 0 hits. **Prec**: $0/3 = 0.0$, **Rec**: $0/1 = 0.0$.
*   **$u_4$**: 2 hits (The Sixth Sense, 12 Monkeys). **Prec**: $2/3 \approx 0.67$, **Rec**: $2/2 = 1.0$.
*   **Averages**: **Avg Precision**: $\approx \mathbf{0.417}$, **Avg Recall**: $\mathbf{0.625}$.

**b) Hit Rate@3**
Three out of four users ($u_1, u_2, u_4$) received at least one relevant recommendation.
*   **Hit Rate**: $3/4 = \mathbf{0.75}$.

**c) Mean Reciprocal Rank (MRR)**
*   $u_1$: Hit at rank 1 $\rightarrow 1/1$. $u_2$: Hit at rank 2 $\rightarrow 1/2$. $u_3$: No hits $\rightarrow 0$. $u_4$: Hit at rank 1 $\rightarrow 1/1$.
*   **MRR**: $\frac{1 + 0.5 + 0 + 1}{4} = \mathbf{0.625}$.

**d) Finding One Movie Quickly**
**MRR** is most appropriate because it focuses on the **rank of the first relevant item**, rewarding systems that place useful items at the very top of the list.

**e) Misleading Effects of Increasing N**
Hit Rate and Recall improve by increasing N simply because recommending more items increases the statistical probability of including a relevant one. This is misleading because it doesn't reflect an improvement in the system's ability to learn user preferences, but rather just an increase in the number of suggestions.

---

### 3. Coverage, Cold-Start, and the Long Tail

**a) Coverage Calculations**
*   **Item-space coverage**: 6 distinct movies recommended out of 8 in catalogue = $6/8 = \mathbf{0.75}$.
*   **User-space coverage**: 5 users served out of 6 total = $5/6 \approx \mathbf{0.833}$.

**b) Long-tail Problem**
*   **Over-recommended**: **12 Monkeys** (top of 4/5 lists), which is the most popular movie (1000 interactions).
*   **Never recommended**: **Titanic** and **Ad Astra**.
*   This illustrates the **long-tail problem**, where popular "head" items are recommended to everyone, while "tail" items are ignored, reducing diversity.

**c) $u_6$ Recommendations**
$u_6$ may receive no recommendations because they are a **cold-start user** (no interaction history) or because the system's **confidence threshold** for accuracy wasn't met for that user.

**d) Ad Astra Cold-Start**
Ad Astra is an **item cold-start** case because it has 0 interactions, meaning Collaborative Filtering cannot be used. It could still be recommended using **Content-Based Filtering** by matching its description (sci-fi, mystery, Brad Pitt) to users who like those features.

**e) Accuracy vs. Coverage**
A recommender can have high accuracy but poor coverage by only recommending a few **very popular** items that most users like. While the predictions are likely correct, the system fails to explore the rest of the catalogue.

---

### 4. Accuracy–Coverage Trade-off

**a) User-space Coverage**
*   **System A**: $3/6 = \mathbf{0.5}$. **System B**: $6/6 = \mathbf{1.0}$.

**b & c) Hit Rate@2 for System A**
*   **Among served users**: $3/3 = \mathbf{1.0}$ (All 3 users received hits).
*   **Among all users**: $3/6 = \mathbf{0.5}$ (Counting $u_3, u_5, u_6$ as failures).

**d) Comparison**
**System B** has better coverage (100%). **System A** is more accurate for the users it chooses to serve (100% hits vs. System B's 83% hits), but it leaves half the users unserved.

**e) The Trade-off**
This illustrates the **trade-off between accuracy and coverage**: to maximize accuracy, a system may abstain from recommending when it is uncertain (System A), but this lowers coverage. To maximize coverage (System B), a system must take more risks, which can lead to lower accuracy.
