### 1. Novelty and Serendipity in Recommendation Lists

**a) Novelty@5 and Successful Recommendations**

- **User $u_1$ Knowledge**: {12 Monkeys, Braveheart, Titanic, Fight Club}.
- **Watched after Recommendation**: {Titanic, The Notebook, The Sixth Sense}.
- **System A Analysis**:
    - The list contains: Titanic (Known), Braveheart (Known), 12 Monkeys (Known), Fight Club (Known), **The Notebook** (Unknown).
    - **Novelty@5**: 1 unknown / 5 total = **0.2**.
    - **Successful**: Titanic and The Notebook were watched. **Total = 2**.
- **System B Analysis**:
    - The list contains: **The Notebook** (U), **The Sixth Sense** (U), **Ad Astra** (U), **The Vow** (U), Titanic (K).
    - **Novelty@5**: 4 unknown / 5 total = **0.8**.
    - **Successful**: The Notebook, The Sixth Sense, and Titanic were watched. **Total = 3**.

**b) Novel and Successful Recommendations**

- **System A**: Only **The Notebook** is both unknown and watched. **Total = 1**.
- **System B**: **The Notebook** and **The Sixth Sense** are both unknown and watched. **Total = 2**.
- **Comparison**: **System B** is better for discovery because it has higher novelty and a higher number of successful novel recommendations.

**c) Success, Novelty, and Serendipity**

- **Successful but not Novel**: **Titanic** for System A. The user liked it (success), but already knew it (not novel).
- **Novel but not Useful**: **Ad Astra** or **The Vow** for System B. They were unknown (novel), but the user did not watch them (not useful/successful).
- **Serendipity**: This is a measure of how **surprising** the successful recommendations are. **The Sixth Sense** in System B could be serendipitous if it was unexpected for the user.
- **Extra Information Needed**: To confirm serendipity, you would need the **user’s profile** (long-term preferences) or a "natural" prediction model to see if the item deviates from what the user usually expects.

---

### 2. Biases in Offline Recommender Evaluation

**a) Removal and Retention**

- **Removed Movies**: **The Vow** (12 interactions) and **Ad Astra** (3 interactions) because they have fewer than 20 interactions.
- **Item-retention Rate**: 6 movies retained / 8 total = **0.75 (75%)**.
- **Fraction of Interactions Removed**:
    - Total interactions = $1000+850+700+500+300+40+12+3 = 3405$.
    - Removed = $12 + 3 = 15$.
    - Fraction = $15 / 3405 \approx \mathbf{0.0044}$ **(0.44%)**.

**b) Evaluation Bias**

- Removing movies with low counts creates a **bias against the long tail**. It makes the recommender look **better than it really is** because the system is only evaluated on popular "head" items, which are much easier to predict accurately than rare "tail" items.

**c) Missing Ratings and Realistic Design**

- **Problem with Missing Ratings**: Treating every missing rating as a negative preference is flawed because users often don't rate items simply because they are unaware of them, not because they dislike them (MNAR: Missing Not At Random).
- **Suggested Design**: The **"one-plus-random" protocol** is more realistic. You hide one item the user actually chose and several random items they didn't choose, then evaluate how high the chosen item ranks among the others.

---

### 3. Diversity of Recommendation Lists

**a) Genre Diversity@5**

- **System A**: Romance (x4), Drama (x1). **Diversity = 2** distinct genres.
- **System B**: Romance, Thriller, Drama, Sci-Fi. **Diversity = 4** distinct genres.
- **Result**: **System B** is more diverse.

**b) Why Diversity is Not Always Better**

- If a user has **very narrow preferences** (e.g., they only like Romance), a highly diverse list might include genres they have zero interest in, making the list less useful despite its variety.

**c) Relation to Novelty and Coverage**

- **Diversity**: Variety within a single list.
- **Novelty**: How unknown the items are to the user.
- **Coverage**: The proportion of the total catalogue that the system is able to recommend across all users.
- **Trade-off**: Increasing diversity often increases **item-space coverage**, but if the system recommends diverse items purely for variety, it may decrease **accuracy**.

---

### 4. Accuracy–Coverage Trade-off (A/B Test)

**a) Performance Metrics**

- **Watch Rate A**: $86/200 = \mathbf{0.43}$ **(43%)**.
- **Watch Rate B**: $74/200 = \mathbf{0.37}$ **(37%)**.
- **Absolute Difference**: $0.43 - 0.37 = \mathbf{0.06}$ **(6%)**.
- **Profit Difference**: $2.30 - 2.10 = \mathbf{0.20}$ **EUR per user**.

**b) A/B Test Components**

- **Subjects**: The 400 users in the study.
- **Treatments**: System A and System B.
- **Measured Outcomes**: Watch rate and Average profit per user.
- **Null Hypothesis ($H_0$)**: **There is no significant difference** in the profit achieved between System A and System B (or: System A is not better than B).

**c) Reliability and Methodology Comparison**

- **Observed Sample**: Looking better in a sample is not enough because the difference could be due to chance. You must compute a **p-value** to ensure the results are statistically significant.
- **Offline Evaluation**:
    - **Adv**: No risk to users; cheap.
    - **Lim**: Uses simulations and pre-collected data which may not reflect real current behavior.
- **User Studies**:
    - **Adv**: Collects quantitative and qualitative data (e.g., time taken, user satisfaction).
    - **Lim**: Small, potentially non-representative samples; users may behave differently because they are being observed.
- **Online A/B Testing**:
    - **Adv**: Real-world behavior and actual profit measurement.
    - **Lim**: Risk of **irritating or losing users** if a new system performs poorly.