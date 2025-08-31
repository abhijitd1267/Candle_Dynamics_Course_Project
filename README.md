# Candle Experiment 🕯️

## Overview

This simple Jupyter Notebook plots temperature changes over time, likely from a candle heating experiment. It uses Matplotlib to visualize the data points.

- **Data:** Temperature (°C) at various time intervals (seconds).  
- **Purpose:** Demonstrate basic line plotting in Python.  
- **Output:** A line graph with markers showing temperature rise.  

For full code, see [Candle.ipynb](Candle.ipynb).

## Importing Libraries

```python
!pip install seaborn  # Not used in plot, but installed
import matplotlib.pyplot as plt
```

## Data and Plotting

```python
temperature = [29, 30, 36, 51, 59, 72, 82, 93, 100]
time = [0, 1, 2, 3, 3.5, 4, 4.5, 5, 5.5]

# Plotting
plt.figure(figsize=(8, 5))
plt.plot(time, temperature, marker='o', linestyle='-', color='b')
plt.title('Temperature vs Time')
plt.xlabel('Time (seconds)')
plt.ylabel('Temperature (°C)')
plt.grid(True)
plt.show()
```

- **Visualization:** Line plot with markers, grid, and labels. Shows steady temperature increase.

## Requirements

- Python 3.x  
- Libraries: matplotlib (seaborn installed but unused)  

```bash
pip install matplotlib seaborn
```
