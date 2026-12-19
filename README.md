# Bayesian Black-Box Optimization Capstone

Sequential black-box optimization of 8 synthetic functions (2D up to 8D) using Gaussian Process regression and Upper Confidence Bound (UCB) acquisition strategy in Python.

---

## 📂 Project Structure
- `notebooks/`: Contains evaluation notebooks for weekly query submissions, data processing, and technical reflections.

---

## 🚀 Project Overview & Real-World Relevance
This project focuses on systematically searching and optimizing unknown objective functions where analytical gradients are completely hidden. 
* **Real-World Application:** Mirrors complex scenarios like expensive physical simulations, hyperparameter tuning for machine learning models, and automated system configurations.
* **Career Impact:** Demonstrates advanced capabilities in surrogate modeling, uncertainty quantification, and decision-making under incomplete knowledge.

---

## 📊 Inputs & Outputs
* **Inputs:** Continuous coordinate vectors bounded between `0.0` and `1.0`, formatted as hyphen-separated 6-decimal float strings (spanning from 2D up to 8D).
* **Outputs:** Real-valued performance signals returned after evaluating query coordinates against the black-box functions.

---

## 🎯 Objectives & Constraints
* **Goal:** Maximize target performance metrics across eight distinct black-box functions.
* **Constraints:** Strict weekly query budgets, non-linear function structures, and the curse of dimensionality in higher-dimensional search spaces.

---

## ⚙️ Technical Approach & Methodology
* **Surrogate Model:** Gaussian Process (GP) regression providing posterior mean predictions and uncertainty estimates (standard deviation).
* **Exploration vs. Exploitation:** Managed via the UCB acquisition parameter (`beta`), shifting from broad exploration in early rounds to targeted exploitation around high-performing zones.
* **Theoretical Integration:** Explored the use of soft-margin Support Vector Machines (SVMs) with slack variables for classifying high vs. low performance regions, and Radial Basis Function kernels for non-linear response surfaces.
* **Model Limitations:** Accounted for cubic computational scaling bottlenecks ($\mathcal{O}(N^3)$) as sample sizes grow and the necessity of automated lengthscale tuning for high-dimensional features.

---

* **Week 1:** Setup, baseline models, and initial exploration.
* **Weeks 2 & 3:** Executed weekly query points across all 8 functions, tuned UCB parameters, and structured technical reflections.
* **Week 4:** Generated and submitted Week 4 query points using the cumulative Gaussian Process model, appended new evaluation results, and completed module reflections and documentation.
* **Week 5:** Generated and submitted Week 5 query points using the cumulative Gaussian Process model, appended evaluation data, and completed critical reflection bridging GP mechanics with deep learning theory.
* **Week 6:** Appended evaluated performance outputs, updated surrogate dataset sample counts, and optimized explicit UCB hyperparameters for Week 7 query generation.
* **Week 7:** Appended latest evaluation results (reaching 17 samples for Functions 1–2 and 22–47 for Functions 3–8), generated and submitted 6-decimal Week 7 query strings across all 8 functions using GP (Matérn 2.5 ARD), UCB, and multi-start L-BFGS-B, and completed the reflection on prompting, decoding, and scaling.
* **Week 8:** Appended Round 8 evaluation outputs to `data_dict` and updated the notebook with an automated, round-aware query generation workflow.
* **Week 9 (Module 20.1):** Appended latest evaluation results (reaching 18 samples for Functions 1–2, 23 for Function 3, 28 for Functions 5–6, 38 for Functions 4 and 7, and 48 for Function 8), generated and submitted Round 9 query strings using GP (Matérn 2.5 ARD), UCB ($\beta = 2.0$), and multi-start L-BFGS-B, and drafted the Module 20.1 reflection.
**Week 10 (Module 21.1):** Appended Week 9 evaluation results (reaching 19 samples for Functions 1–2, 24 for Function 3, 29 for Functions 5–6, 39 for Functions 4 and 7, and 49 for Function 8), generated and submitted Round 10 query strings using GP (Matérn 2.5 ARD), UCB ($\beta = 2.0$), and 15-start L-BFGS-B, and completed the Module 21.1 reflection on strategic reasoning, transparency, assumptions, biases, and limitations.
**Week 11 (Module 22):** Appended Week 10 evaluation results (reaching 20 samples for Functions 1–2, 25 for Function 3, 40 for Functions 4 and 7, 30 for Functions 5–6, and 50 for Function 8), generated and submitted Round 11 query strings using GP (Matérn 2.5 ARD), UCB ($\beta = 2.0$), and 15-start L-BFGS-B, and completed the Module 22 reflection examining query geometry and optimization trade-offs through a clustering lens[cite: 3].
**Week 12 (Module 23.1):** Appended Week 11 evaluation results (reaching 21 samples for Functions 1–2, 26 for Function 3, 41 for Functions 4 and 7, 31 for Functions 5–6, and 51 for Function 8), generated and submitted Round 12 query strings using GP (Matérn 2.5 ARD), UCB ($\beta = 2.0$), and 15-start L-BFGS-B, and completed the Module 23.1 reflection linking variance retention and dimensionality reduction insights from PCA to BBO strategy refinement.
