# Employee Shift Optimization System

## Overview
This project implements an **AI-based Employee Shift Optimization System** using **Local Search algorithms**.  
The system helps organizations **minimize workload clashes** between employees by finding the **optimal shift order**.

The optimization considers **workload scores** for each employee and provides **three AI algorithms** for comparison:

1. **Hill Climbing**
2. **Random Restart Hill Climbing**
3. **Simulated Annealing**

The system includes a **GUI interface** for easy input and shows a **graph of algorithm performance**. Results can also be **saved to a file**.

---

## Features

- Add **any number of employees** with names and workload values
- Supports **Hill Climbing**, **Random Restart**, and **Simulated Annealing**
- Compares algorithm performance with a **bar chart visualization**
- Saves optimized schedules in `optimized_schedule.txt`
- Easy-to-use **Tkinter GUI**
- Validates user inputs and prevents errors

---

## Installation

1. Make sure **Python 3** is installed.
2. Install required packages:

```bash
pip install matplotlib
