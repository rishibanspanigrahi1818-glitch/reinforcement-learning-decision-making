# 🧠 Learning Optimal Decisions Using Reinforcement Learning

---

## 📌 Project Overview

This project demonstrates how an intelligent agent can learn **optimal decisions without any dataset**, using the fundamental principles of **Reinforcement Learning (RL)**.

Instead of learning from labeled examples, the agent improves its behavior through **trial and error**, guided only by **reward feedback** — similar to how humans learn from experience.

This project focuses on building **strong RL foundations** before moving to complex environments or Deep Reinforcement Learning.

---

## ❓ Problem Statement

How can a system learn when it is **never told the correct answer**?

The agent must:
- Select actions
- Observe rewards from the environment
- Learn which actions are better over time
- Balance **exploration** (trying new actions) and **exploitation** (using known good actions)

---

## 🧩 Key Concepts Covered

- Reinforcement Learning fundamentals  
- Online learning (no dataset required)  
- Exploration vs Exploitation  
- Action-value estimation  
- Incremental learning updates  
- Learning behavior analysis using visualizations  

---

## ⚙️ Methodology / Approach

- The environment provides **stochastic rewards** for each action  
- The agent starts with **no prior knowledge**  
- Actions are selected using an **epsilon-greedy strategy**  
- Action values are updated using an **incremental mean update rule**  
- Learning progress is tracked and visualized over time  

---

## 📊 Analysis & Visualizations

To understand the learning behavior, multiple visualizations are generated:

- Reward per episode  
- Average reward over time (learning convergence)  
- Action selection frequency  
- Comparison of different exploration rates  

These plots help analyze **how learning evolves**, not just the final result.

---

## 🛠️ Tech Stack

- **Python**
- **NumPy**
- **Matplotlib**
- **Jupyter Notebook**

> No external Reinforcement Learning libraries were used.  
> The RL logic is implemented **from scratch** for conceptual clarity.

---

## 📁 Project Structure

```text
reinforcement-learning-decision-making/
│
├── reinforcement_learning.ipynb
├── README.md
└── .gitignore
