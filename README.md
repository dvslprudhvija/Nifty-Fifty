
# NIFTY-50 Stock Price Analysis Using Markov Chain Model

## Project Overview
This project applies a **First-Order Markov Chain model** to analyze the probabilistic behavior of stock price movements in the **NIFTY-50 index** using real-world financial data.

Daily stock price movements are modeled as a stochastic process and classified into three discrete states:
- **UP**
- **DOWN**
- **STABLE**

The project studies short-term dependencies, long-run equilibrium behavior, and recurrence patterns in stock market movements.

---

## Objectives
- Model daily stock price movements using a First-Order Markov Chain  
- Classify market behavior into UP, DOWN, and STABLE states  
- Construct the Transition Probability Matrix (TPM)  
- Compute the Stationary Distribution (long-run equilibrium)  
- Analyze one-step and n-step transition probabilities  
- Calculate Mean Recurrence Time (MRT) for each state  
- Verify the First-Order Markov Property in financial time-series data  

---

## Dataset
- **Name**: NIFTY 50 Stock Market Data  
- **Source**: Kaggle (public dataset)  
- **Type**: Time-series financial data  

### Attributes Used
- Date  
- Closing Price  

### Preprocessing Steps
1. Converted date column to datetime format  
2. Sorted data chronologically  
3. Computed daily percentage change in closing price  
4. Defined market states:
   - UP: Change > +0.5%
   - DOWN: Change < −0.5%
   - STABLE: Otherwise  
5. Generated state transition sequences  

---

## Methodology

### Model
- **First-Order Markov Chain**
- **State Space**: {UP, DOWN, STABLE}

### Transition Probability Matrix
P(i → j) = Number of transitions from state i to state j
           ---------------------------------------------
             Total number of transitions from state i


### Stationary Distribution
π = πP 

π1 + π2 + π3 = 1


### n-Step Transition Probability
P(n) = P × P × ... × P   (n times)


### Mean Recurrence Time
MRT(i) = 1 / π(i)


---

## Tools & Technologies
- **Language**: Python  
- **Libraries**:
  - pandas
  - numpy
  - matplotlib
  - seaborn  
- **Environment**: Jupyter Notebook  

---

## Implementation Summary
- Loaded and cleaned stock market data  
- Calculated daily returns and classified market states  
- Constructed and normalized the Transition Probability Matrix  
- Visualized transition behavior using heatmaps  
- Computed stationary distribution using eigenvalue analysis  
- Analyzed one-step and five-step transition probabilities  
- Calculated mean recurrence times  

---

## Results & Insights
- High self-transition probabilities indicate short-term trend persistence  
- The STABLE state dominates the stationary distribution  
- n-step transitions converge to the stationary distribution  
- Mean recurrence time highlights frequent returns to neutral market conditions  

These findings confirm that financial markets exhibit short-term memory consistent with a First-Order Markov process.

---

## Conclusion
The First-Order Markov Chain provides an effective probabilistic framework for analyzing stock market dynamics. The model captures transition behavior, equilibrium tendencies, and recurrence patterns in NIFTY-50 stock movements.

---

## Future Scope
- Extend to higher-order Markov Chains  
- Apply Hidden Markov Models (HMMs) for regime detection  
- Combine Markov models with machine learning approaches  
- Perform comparative analysis across multiple NIFTY-50 stocks  

---

## References
Foundational and applied research on Markov Chains in financial markets, along with publicly available NIFTY-50 stock datasets, were used in this project.

