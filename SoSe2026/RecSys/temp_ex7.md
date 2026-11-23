To solve **Exercise 7**, we apply the principles of **Matrix Factorization (MF)** as detailed in the source _RS_B3_neighbourhoods_and_streams.pdf_. Matrix Factorization maps users and items into a joint latent factor space of dimensionality $f$, where ratings are modeled as inner products in that space.

---

### 1. Rating Prediction and Matrix Selection

**a) Choice of Latent Matrices** To predict ratings for Table 1 (3 users, 3 items), we must choose a set where the user matrix $P$ and item matrix $Q$ have matching latent dimensions ($f$) and cover all entities.

- **Set (b) is the correct choice.** It provides 3 user vectors and 3 item vectors ($Q_2$ in snippet 8), all with $f=3$. It yields positive, realistic ratings (e.g., $\hat{r}_{11} = 4.44$).
- **Why the others cannot be taken:**
    - **Set (a):** While it has matching dimensions ($f=2$), predicting $\hat{r}_{11}$ results in a negative value ($-0.02$), which is invalid for standard star-based rating systems (typically 1–5).
    - **Set (c):** The provided $Q$ matrix ($Q_1$ in snippet 8) only contains vectors for 2 items ($q_1, q_2$). Because the table requires predictions for 3 items ($i_1, i_2, i_3$), this set is incomplete.

**b) Prediction Calculation** To calculate predictions, it is necessary to have a latent vector $p_u$ for every user and $q_i$ for every item, both of the same dimensionality $f$. The estimated rating is the **inner product**: $\hat{r}_{ui} = q_i^T p_u$.

**c) Recommendations** Using Set (b), the predicted ratings are:

- **$u_1$**: $i_1$(4.44), $i_2$(3.80), $i_3$(3.09) $\rightarrow$ Recommend **$i_1$**.
- **$u_2$**: $i_1$(3.48), $i_2$(4.16), $i_3$(2.00) $\rightarrow$ Recommend **$i_2$**.
- **$u_3$**: $i_1$(4.38), $i_2$(3.24), $i_3$(2.65) $\rightarrow$ Recommend **$i_1$**.

---

### 2. Basic Matrix Factorization with Gradient Descent

**a) Prediction Formula**: $\hat{r}_{ui} = q_i^T p_u = \sum_{k=1}^f p_{uk} \cdot q_{ik}$. **b) Estimated Rating ($\hat{r}_{u1,i1}$)**: $(2.73 \times 0.85) + (0.25 \times 1.15) = 2.3205 + 0.2875 = \mathbf{2.608}$. **c) Gradient Descent Update Formulas**: For each rating, we calculate the error $e_{ui} = r_{ui} - \hat{r}_{ui}$. The vectors are updated using the learning rate $\eta$:

- $p_u \leftarrow p_u + \eta \cdot e_{ui} \cdot q_i$
- $q_i \leftarrow q_i + \eta \cdot e_{ui} \cdot p_u$. **d) Computation for $u_1, i_1$**:
- **i. Error**: $5 - 2.608 = \mathbf{2.392}$.
- **ii. Updates ($\eta=0.1$):**
    - $p_1 = [2.73, 0.25] + 0.1(2.392)[0.85, 1.15] = \mathbf{[2.933, 0.525]}$
    - $q_1 = [0.85, 1.15] + 0.1(2.392)[2.73, 0.25] = \mathbf{[1.503, 1.210]}$

---

### 3. Latent Factor Model with Baseline Predictors

This model adds the global average ($\mu$), user bias ($b_u$), and item bias ($b_i$) to the latent inner product. **a) Without Regularization**

- **i. Prediction Formula**: $\hat{r}_{ui} = \mu + b_u + b_i + q_i^T p_u$.
- **ii. Update Formula**: $b_u \leftarrow b_u + \eta \cdot e_{ui}$; $b_i \leftarrow b_i + \eta \cdot e_{ui}$; vectors update as in Task 2.
- **iii. Incremental SGD**: Running one iteration through the ratings (starting with $u_1, i_1=5$):
    - $\hat{r}_{11} = 2.7 + (-0.2) + 0.1 + [(-0.05)(-0.1) + (0.04)(0.2)] = 2.613$.
    - $e_{11} = 5 - 2.613 = 2.387$.
    - Updated $b_{u1} = -0.2 + 0.1(2.387) = \mathbf{0.0387}$.

**b) With Regularization ($\lambda = 0.02$)**

- **i. Objective Function**: $\min \sum (r_{ui} - \hat{r}_{ui})^2 + \lambda (\sum b_u^2 + \sum b_i^2 + \sum ||q_i||^2 + \sum ||p_u||^2)$.
- **ii. Update Formula**: To prevent overfitting, parameters are penalized: $b_u \leftarrow b_u + \eta(e_{ui} - \lambda b_u)$; $p_u \leftarrow p_u + \eta(e_{ui}q_i - \lambda p_u)$.

---

### 4. SVD++ (Implicit Feedback)

**a) Prediction Formula**: $\hat{r}_{ui} = \mu + b_u + b_i + q_i^T \left( p_u + |R(u)|^{-1/2} \sum_{j \in R(u)} y_j \right)$. $R(u)$ represents items the user has interacted with (implicit feedback). For $u_1$, $R(u_1) = {i_1, i_3}$. **b) Update Formulas**: Updates include the implicit factor $y_j$: $y_j \leftarrow y_j + \eta(e_{ui} \cdot |R(u)|^{-1/2} \cdot q_i - \lambda y_j)$. **c) Parameters updated by $e_{u1,i1}$ and $e_{u1,i3}$**: Both errors update $b_{u1}, p_{u1}, y_1,$ and $y_3$ (because both $i_1, i_3$ are in $u_1$'s history). $e_{u1,i1}$ additionally updates $b_{i1}$ and $q_1$, while $e_{u1,i3}$ updates $b_{i3}$ and $q_3$.

---
Based on **Exercise 7** and the instructional slides in _**RS_B3_neighbourhoods_and_streams.pdf**_, here is the complete solution for **Question 4**.

---

### **Task 4: SVD++ Latent Factor Model**

This task requires applying the **SVD++ algorithm**, which enhances standard Matrix Factorization by incorporating **implicit feedback** (the fact that a user interacted with an item, regardless of the rating value).

#### **Given Parameters:**

- **Global Average ($\mu$)**: 2.7
- **Learning Rate ($\eta$)**: 0.1
- **Regularization ($\lambda$)**: 0.02 (applies to all parameters).

---

#### **(a) Prediction Formula**

The SVD++ formula for estimating the rating of user $u$ for item $i$ is: $$\hat{r}_{ui} = \mu + b_u + b_i + q_i^T \left( p_u + |R(u)|^{-1/2} \sum_{j \in R(u)} y_j \right)$$

- **$R(u)$**: The set of items user $u$ has rated (implicit feedback).
- **$y_j$**: Latent vector representing the implicit preference for item $j$.
- **$p_u$**: User's explicit latent vector.

---

#### **(b) Gradient Descent Update Formulas**

For every observed rating $r_{ui}$, the error is calculated as $e_{ui} = r_{ui} - \hat{r}_{ui}$. Using the learning rate $\eta$ and regularization $\lambda$, the parameters are updated in the direction that minimizes the squared error:

1. **User Bias**: $b_u \leftarrow b_u + \eta(e_{ui} - \lambda b_u)$
2. **Item Bias**: $b_i \leftarrow b_i + \eta(e_{ui} - \lambda b_i)$
3. **User Vector**: $p_u \leftarrow p_u + \eta(e_{ui} \cdot q_i - \lambda p_u)$
4. **Item Vector**: $q_i \leftarrow q_i + \eta(e_{ui} \cdot [p_u + |R(u)|^{-1/2} \sum_{j \in R(u)} y_j] - \lambda q_i)$
5. **Implicit Vectors**: For **all** items $j$ in the user's history $R(u)$: $$y_j \leftarrow y_j + \eta(e_{ui} \cdot |R(u)|^{-1/2} \cdot q_i - \lambda y_j)$$.

---

#### **(c) Updates for $u_1$ with $e_{u1,i1}$ and $e_{u1,i3}$**

**1. Identification of Parameters and History:** From **Table 3**, User $u_1$ has rated ${i_1, i_3}$. Thus, $R(u_1) = {i_1, i_3}$ and $|R(u_1)| = 2$.

- **Scaling factor**: $|R(u_1)|^{-1/2} = 1/\sqrt{2} \approx \mathbf{0.7071}$.

**2. Latent Parameters Updated:**

- **By $e_{u1,i1}$**: $b_{u1}, b_{i1}, p_1, q_1, \mathbf{y_1, y_3}$ (all items in $u_1$'s history).
- **By $e_{u1,i3}$**: $b_{u1}, b_{i3}, p_1, q_3, \mathbf{y_1, y_3}$ (all items in $u_1$'s history).

**3. Step-by-Step Update Calculation for $e_{u1,i1}$:**

- **Initial state for $u_1, i_1$**: $b_{u1} = -0.2, b_{i1} = 0.1, p_1 = [-0.05, 0.04], q_1 = [-0.1, 0.2], y_1 = [0.03, 0.07], y_3 = [0.01, 0.06]$.
- **Step 1: Calculate implicit adjustment**: $\sum y_j = y_1 + y_3 = [0.04, 0.13]$. Scaled sum = $0.7071 \cdot [0.04, 0.13] = [0.0283, 0.0919]$.
- **Step 2: Effective User Vector**: $p_{eff} = p_1 + [0.0283, 0.0919] = [-0.0217, 0.1319]$.
- **Step 3: Predicted Rating ($\hat{r}_{11}$)**: Inner product $q_1^T p_{eff} = (-0.1 \times -0.0217) + (0.2 \times 0.1319) = 0.0285$. $\hat{r}_{11} = 2.7 + (-0.2) + 0.1 + 0.0285 = \mathbf{2.6285}$.
- **Step 4: Error**: $e_{11} = 5 - 2.6285 = \mathbf{2.3715}$.
- **Step 5: Perform Sample Updates**:
    - **User Bias**: $b_{u1} \leftarrow -0.2 + 0.1(2.3715 - 0.02(-0.2)) = \mathbf{0.0375}$.
    - **Item Vector**: $q_1 \leftarrow [-0.1, 0.2] + 0.1(2.3715 \cdot [-0.0217, 0.1319] - 0.02[-0.1, 0.2]) \approx \mathbf{[-0.1049, 0.2309]}$.
    - **Implicit Factor ($y_3$)**: $y_3 \leftarrow [0.01, 0.06] + 0.1(2.3715 \cdot 0.7071 \cdot [-0.1, 0.2] - 0.02[0.01, 0.06]) \approx \mathbf{[-0.0068, 0.0935]}$.

**4. Update Calculation for $e_{u1,i3}$:** After updating the parameters with $e_{u1,i1}$, the system repeats the process for $e_{u1,i3} (r_{13}=4)$ using the **newly adjusted** values for $b_{u1}, p_1, y_1,$ and $y_3$, further refining the model's accuracy for user $u_1$.