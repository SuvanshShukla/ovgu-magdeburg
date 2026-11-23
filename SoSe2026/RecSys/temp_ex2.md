# RecSys Ex 3

### 1. Naive Bayes Classifier for User $u_1$

**a) Convert ratings into binary labels (Relevant/Irrelevant) for user $u_1$**
Relevance is defined as a rating higher than the user's average rating.
*   **Average rating for $u_1$**: $(4 + 4 + 1 + 2 + 4 + 2) / 6 = 17 / 6 \approx \mathbf{2.83}$.
*   **Binary Labels**:
    *   Twelve Monkeys (4 > 2.83): **Relevant (R)**
    *   Braveheart (4 > 2.83): **Relevant (R)**
    *   My Best Friend’s Wedding (1 < 2.83): **Irrelevant (IR)**
    *   Titanic (2 < 2.83): **Irrelevant (IR)**
    *   Fight Club (4 > 2.83): **Relevant (R)**
    *   The Notebook (2 < 2.83): **Irrelevant (IR)**

**b) Naive Bayes Classification for unseen movies**
*   **i. Total words ($N_{relevant}$ and $N_{irrelevant}$)**:
    *   **Relevant descriptions**: "mystery, drama, thriller, Brad_Pitt, Bruce_Willis" (5); "history, war, drama, action, romance, Mel_Gibson" (6); "action, thriller, drama, Brad_Pitt, Edward_Norton" (5).
        *   **$N_{relevant} = 5 + 6 + 5 = 16$**.
    *   **Irrelevant descriptions**: "comedy, drama, romance, Julia_Roberts, Dermot_Mulroney, Cameron_Diaz" (6); "disaster, drama, romance, Kate_Winslet, Leonardo_DiCaprio" (5); "romance, drama, Rachel_McAdams, Ryan_Gosling" (4).
        *   **$N_{irrelevant} = 6 + 5 + 4 = 15$**.
*   **ii. Vocabulary size ($|V|$)**:
    The unique terms from all descriptions (Table 1 and 3) are: *Action, Comedy, Mystery, Thriller, Drama, Romance, War, Disaster, History, Brad_Pitt, Bruce_Willis, Mel_Gibson, Julia_Roberts, Dermot_Mulroney, Cameron_Diaz, Kate_Winslet, Leonardo_DiCaprio, Edward_Norton, Rachel_McAdams, Ryan_Gosling, Channing_Tatum*.
    *   **$|V| = 21$**.
*   **iv & v. Classifying "The Sixth Sense"**:
    *   **Description**: *mystery, thriller, drama, Bruce_Willis*.
    *   **Priors**: $P(R) = 0.5$, $P(IR) = 0.5$ (since 3 movies are R and 3 are IR).
    *   **Likelihood Calculation (using Laplace correction)**:
        *   $P(R | Sixth Sense) \propto 0.5 \cdot \frac{1+1}{16+21} \cdot \frac{2+1}{37} \cdot \frac{3+1}{37} \cdot \frac{1+1}{37} \approx \mathbf{1.28 \times 10^{-5}}$
        *   $P(IR | Sixth Sense) \propto 0.5 \cdot \frac{0+1}{15+21} \cdot \frac{0+1}{36} \cdot \frac{3+1}{36} \cdot \frac{0+1}{36} \approx \mathbf{1.19 \times 10^{-6}}$
    *   **Result**: Since $1.28 \times 10^{-5} > 1.19 \times 10^{-6}$, the movie is classified as **Relevant** and **will be recommended** to $u_1$.

---

### 2. kNN Classifier for User $u_1$ ($k=3$, Jaccard similarity)

The Jaccard coefficient is $|A \cap B| / |A \cup B|$.
*   **i. "The Sixth Sense"**:
    *   **Similarity to training items**: *Twelve Monkeys* (0.8, R), *Fight Club* (~0.29, R), *The Notebook* (~0.14, IR).
    *   **Result**: Majority vote (2 R vs 1 IR) means it **will be recommended**.
*   **ii. "The Vow"**:
    *   **Similarity to training items**: *The Notebook* (0.6, IR), *Titanic* (~0.29, IR), *Braveheart* (0.25, R).
    *   **Result**: Majority vote (2 IR vs 1 R) means it **will not be recommended**.

---

### 3. Recommendation of "Ad Astra"

*   **Description**: *sci-fiction, mystery, disaster, drama, thriller, Brad_Pitt*.
*   Comparing to $u_1, u_2, u_3$ using labels derived from their respective averages:
    *   **$u_1$**: Top 3 neighbors are *Twelve Monkeys* (R), *Fight Club* (R), and *Titanic* (IR). Majority **R** $\rightarrow$ **Recommend**.
    *   **$u_2$**: Neighbors are the same movies, but $u_2$ labels are *Twelve Monkeys* (IR), *Fight Club* (IR), and *Titanic* (R). Majority **IR** $\rightarrow$ **Do not recommend**.
    *   **$u_3$**: Neighbors are the same movies, labels are *Twelve Monkeys* (R), *Fight Club* (R), and *Titanic* (IR). Majority **R** $\rightarrow$ **Recommend**.
*   **Final Result**: Recommend to **$u_1$ and $u_3$**.

---

### 4. New User Recommendations (Cold Start)

Since no user information is available, the system uses "informed guesses" like the average rating of items.
*   **Average Item Ratings**:
    1. Twelve Monkeys: 3.67
    2. Fight Club: 3.33
    3. My Best Friend’s Wedding & Titanic: 2.33
*   **Top 2 Recommendations**: **Twelve Monkeys** and **Fight Club**.

---

### 5. kNN with Euclidean Distance for User $u_1$

Using the Euclidean distance $\sqrt{\sum (x_i - y_i)^2}$ on features including RunTime, Budget, and term frequencies.
*   **b. "The Sixth Sense"**:
    The numeric features (RunTime 107, Budget 40) are closest to *My Best Friend’s Wedding* (105, 46; IR), *The Notebook* (124, 29; IR), and *Twelve Monkeys* (129, 29; R). Majority vote is **IR** $\rightarrow$ **Do not recommend**.
*   **c. "The Vow"**:
    Similarly, the closest items by runtime/budget are *My Best Friend’s Wedding* (IR), *The Notebook* (IR), and *Twelve Monkeys* (R). Majority vote is **IR** $\rightarrow$ **Do not recommend**.
