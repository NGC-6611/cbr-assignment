# Community First Aid Case-Based Reasoning (CBR) System

**Name:** Claire Kimani  
**Student ID:** 671206 
**Course:** Knowledge Base Systems 

---

## 🎯 Project Overview
This project implements a Case-Based Reasoning (CBR) system tailored for a **First Aid Situation**. The system assists a community health volunteer to assess minor medical issues by comparing current symptoms against a library of "Past Cases" (historical medical experiences).

## 🧠 What is Case-Based Reasoning (CBR)?
Case-Based Reasoning resolves new problems by adjusting previously successful solutions to similar problems. This approach, pioneered by **Roger Schank**, is inspired by human logical memory organization rather than rigid rule-based models.

### Foundations of CBR
* **Regularity:** Identical steps executed under the same circumstances tend to have similar outcomes.
* **Typicality:** Experiences tend to repeat themselves over time.
* **Consistency:** Minor changes in circumstances require merely small changes in the solution.
* **Adaptability:** When patterns replicate, differences tend to be minute and easy to compensate for.

---

## ⚙️ How the System Works (The 4 Rs Working Cycle)
The system follows the formal CBR workflow to arrive at a diagnosis:
1. **Retrieve:** The system explores the case base for the best coordinating match based on current facts.
2. **Reuse:** The recovered result is adjusted to fit the specific nuances of the new issue.
3. **Revise:** The modified solution is judged (evaluated) to ensure accuracy.
4. **Retain:** If the solution is verified as correct, the new case is added back to the knowledge base for future use.



---

## 🩺 Logic & Customization (Originality)
For this assignment, I modified the standard rain example into a **First Aid Assessment** system. This ensures the logic is practical and grounded in community service:

* **Facts:** The system identifies symptoms such as **"Red skin," "Blisters,"** or **"Swelling."**
* **Cases:** The case base includes profiles for **Second-degree burns**, **Scrapes**, and **Sprains**.
* **Similarity Measure:** The system uses **Set Intersection** to calculate a match score.

---

## ⚖️ Benefits and Limitations
### Benefits
* Supports ease of knowledge elicitation.
* Works efficiently without problem-solving bias.
* Suitable for complex and not completely formalized problem domains.
* Provides clear, human-understandable explanations for its decisions.

### Limitations
* Can become computationally complex with very large case bases.
* Difficult to solve highly dynamic domain problems.
* Less effective when handling significant amounts of noisy or inaccurate data.

**Source of Information:** GeeksforGeeks

---

## 📂 Project Structure
* `cbr.ipynb`: The Jupyter Notebook containing the executable code and visible outputs.
* `README.md`: This comprehensive documentation.

## 🚀 How to Run
1. Open the repository in VS Code or a Jupyter environment.
2. Run all cells in `cbr.ipynb`.
3. The output will display the **Match Score** and the **Recommended First Aid Action**.