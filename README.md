# Anagram Dataset Analysis and Visualization

## Project Overview

# Introduction

This project uses the **anagrams dataset** from Seaborn, which comes from a psychology experiment studying how attention affects problem-solving.

Toy dataset

Imagine an experiment with 20 participants asked to solve word puzzles (anagrams):

- Half of them were allowed to **focus completely**.  
- The other half were **distracted** while solving.  
- Each participant attempted the puzzle **three times in a row**.  

In simple terms, the dataset compares **performance under divided attention versus focused attention**.

---

### Research Question
**Does focused attention improve performance compared to divided attention?**

---

## Dataset Information

The Anagrams dataset contains experimental data measuring participants' performance in solving word anagrams.

### Features

# Column - Meaning

| Column   | Meaning                                                                 |
|----------|-------------------------------------------------------------------------|
| **subidr** | Subject ID — a numeric identifier for each participant in the experiment. |
| **attnr**  | Attention condition — whether the participant was in the *divided* or *focused* attention group. |
| **num1**   | Numeric measure 1 — likely the number of correct anagrams solved (performance metric). |
| **num2**   | Numeric measure 2 — possibly average time taken or difficulty rating (continuous value, sometimes float). |
| **num3**   | Numeric measure 3 — another performance-related score (e.g., number of attempts, secondary accuracy measure). |


---

## Objectives

- Explore participant performance in anagram-solving tasks.
- Analyze variations across different attention conditions.
- Compare the number of correctly solved anagrams.
- Identify trends and patterns using statistical visualizations.
- Gain insights into cognitive performance under experimental settings.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Data Analysis Performed

### 1. Data Exploration
- Dataset overview
- Shape and structure inspection
- Statistical summary
- Missing value analysis

### 2. Data Visualization

#### Pair Plot
Displays relationships and distributions among the numbers of correctly solved anagrams across different test conditions.

#### lmplot (Linear Model Plot)
Visualizes trends and correlations between anagram-solving performances using a fitted regression line.

#### Line Plot
Shows how the number of correctly solved anagrams changes across different experimental conditions.

#### Histogram
Illustrates the distribution of anagram-solving scores among participants.

#### Box Plot
Compares score distributions, spread, and outliers across attention conditions.

#### Violin Plot
Displays score density and variation for each experimental condition.

#### Bar Plot
Shows average anagram-solving performance across different attention groups.

#### Heatmap
Visualizes correlations between numerical variables in the dataset.

---

## Conclusion
- Focused attention improves performance across all measures.
- Divided attention leads to lower and more variable scores.
- This project demonstrates how Seaborn can visualize psychological experiment data effectively.

# Real-World Examples of Attention in Anagram Tasks

## 🧠 Education
- Students focusing on exam preparation in a quiet room perform better than those multitasking with phones or music.
- Attentive learners grasp concepts faster compared to distracted ones.

## 💼 Workplace
- Employees who give full attention in meetings make fewer mistakes than those checking emails at the same time.
- Developers debugging code with focus solve problems faster than those constantly switching between apps.

## 🚗 Daily Life
- Focused drivers react quickly and avoid accidents, while distracted drivers (e.g., texting) have slower reactions.
- Cooking with focus produces better results, while multitasking leads to forgotten steps or ingredients.

## 📱 Technology
- Apps with minimal notifications help users complete tasks efficiently.
- Online learning platforms encourage focused study sessions for better retention.


---
