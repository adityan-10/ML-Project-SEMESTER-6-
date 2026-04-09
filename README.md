# ML Project - Semester 6

## Project Title
Transparent Stealth Agent Using Decision Tree

## Project Idea
This project builds an NPC (non-player character) AI agent that decides one of three actions:
- Hide
- Patrol
- Attack

The decision is made using a Decision Tree model based on player state and environment inputs.

## Problem Statement
In stealth/action games, NPC behavior should be understandable, realistic, and fast to compute. The goal is to design a transparent AI system where decisions can be explained clearly, instead of using a black-box model.

## Objective
- Train a Decision Tree classifier for NPC action selection.
- Use game-state features like player distance and visibility.
- Generate interpretable decision rules.
- Visualize the trained tree for the lab report.

## Example Decision Logic
If Player_Distance < 5.0 and Is_Crouching = False -> Attack

## Input Features (Initial)
- Player_Distance
- Player_Visible
- Is_Player_Crouching
- NPC_Health
- Last_Known_Player_Position_Age
- Noise_Level

## Output Classes
- Hide
- Patrol
- Attack

## Why Decision Tree?
- Easy to interpret and explain.
- Works well for discrete rule-based behavior.
- Supports visual tree diagrams for reporting.
- Useful for game AI prototyping.

## Proposed Workflow
1. Define features and action labels.
2. Create or simulate training data.
3. Train Decision Tree model.
4. Evaluate using accuracy, confusion matrix, and class-wise precision/recall.
5. Export and visualize the decision tree.
6. Integrate logic into simple NPC simulation.

## Tech Stack (Planned)
- Python 3
- scikit-learn
- pandas
- matplotlib / graphviz (for tree visualization)
- Jupyter Notebook or Python scripts

## Deliverables
- Dataset used for training/testing
- Trained Decision Tree model
- Tree visualization image/diagram
- Performance metrics and analysis
- Final report and presentation

## Real-World Relevance
Game AI systems in tactical/stealth games use decision logic for high-level behavior selection. This project demonstrates a simplified and explainable version of that concept for academic use.

## Current Status
Project idea finalized. Next step is dataset design and feature engineering.
