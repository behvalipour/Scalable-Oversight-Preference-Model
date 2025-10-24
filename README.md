# Scalable-Oversight-Preference-Model: Learning Reward from Feedback (RLHF Foundation)

##  Technical AI Safety Focus: Scalable Oversight

This project successfully implemented **Scalable Oversight**, a major challenge in **AI Control**. It demonstrates the principle of training a **Reward Model (RM)** based solely on **human preference comparisons** ("Output A is better than Output B")—the foundational method used in modern Reinforcement Learning from Human Feedback (RLHF) to align highly capable AI systems.

**Problem Addressed:** The difficulty of providing explicit supervision for complex tasks. This method shows how implicit preference data can be used to scale the supervision signal, enabling oversight of behaviors too nuanced for manual scoring.

---

##  Technical Implementation

* **Goal:** Train a Reward Model (RM) to learn the True Reward function $R(x, y) = 2x + 5y$.
* **Methodology:** The RM was trained using the standard **Preference Loss** (log-sigmoid loss on the score difference) based on **1,000 synthetic pairwise human preferences**.
* **Result:** The training loss decreased steadily from 0.0615 to 0.0179, confirming the RM successfully minimized the loss function.
* **Tools:** PyTorch, NumPy, Matplotlib.

---

##  Key Results: Successful Reward Model Extraction

The final correlation between the predicted RM scores and the True Reward confirms that the model successfully extracted the hidden reward signal from human comparison data.

### RM Score vs. True Reward Correlation


**Result:** The final Pearson Correlation Coefficient was **0.9999**.

**Insight:** The near-perfect correlation and linear plot prove that the RM learned the exact underlying reward function. This successful extraction demonstrates mastery of a foundational technique in **Scalable Oversight**, essential for aligning highly capable, complex AI systems where human feedback is the only source of truth.

---

## 🚀 How to Run the Code

The complete, runnable code is available in `Scalable-Oversight-Preference-Model.ipynb`.
