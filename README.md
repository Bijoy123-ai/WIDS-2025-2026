Markowitz Portfolio Optimization – My Assignment README
Quick Overview  : This project was all about digging into historical stock prices to see how risk, returns, and diversification actually play out using Markowitz's mean-variance theory. Over a few assignments, I messed around with asset behaviors, plotted some cool portfolio graphs, and built optimizers—first with brute-force hacks, then properly with CVXPY.

What I Actually Learned  
 Through this assignment, I learned how to calculate covariance and correlation between stocks to understand why some companies move together while others don’t. I also learned how to estimate risk–return profiles for individual stocks as well as for complete portfolios. One of the biggest takeaways was realizing that diversification really is magic—risk drops when assets don’t all crash at the same time. I created several visualizations, including risk–return scatter plots, the Efficient Frontier, and portfolio weight graphs, and those graphs were honestly wild because they made the theory feel real. I also saw why CVXPY completely outperforms brute-force or grid-search methods, since it delivers mathematically proven optimal portfolios. Finally, I learned that while historical data lets us partially peek into future stock behavior, those predictions come with serious limitations and should be handled carefully 
The graphs were honestly insane—turned this abstract theory into something I could see and feel.

Graph Highlights  
The risk–return plots clearly showed which portfolios were inefficient or dominated and which ones actually made sense to hold. The Efficient Frontier stood out as the ultimate curve representing the best possible trade-off between risk and return. Individual stocks often looked unimpressive on their own, but when combined with others, they became real game-changers through diversification. Comparing brute-force, random portfolios, and CVXPY optimization made it obvious that mathematical optimization wins by a wide margin. The contrast between normal and stressed market correlations also revealed a harsh truth—diversification tends to break down exactly when markets are under stress. Overall, this reinforced the idea that portfolio theory is really about the geometry of how assets move together, not just chasing high returns.

How I Did the Optimization (CVXPY)  
Set it up with weights as variables, minimize variance, constraints for 100% invested and no shorts.  
CVXPY vs. brute-force: smoother Frontier, no grid errors, scales like a boss. Went from "this is decent" to "this is optimal, prove me wrong."

Bugs That Drove Me Nuts  
1. Tata Motors Data Mess  
Missing dates and gaps wrecked my returns and cov matrix. Took forever to debug—lesson: financial data is fragile AF.  
2. Weird Negative Weight (w3 = -1e-10)  
In Assign 2, floats were like -1e-17 when they should've been zero. Long-only constraints kicked out good portfolios. Swapped `w3 = 0` for `w3 = -1e-10` as a hack for precision issues. Worked.  
3. Expected Returns & Cov Fails  
Screwed up with tiny datasets, wrong slicing before annualizing. Fixed it and realized: returns are noisy junk, cov matrices are more trustworthy. Order of ops matters big time.

Assignment 3 Was the Best  
Loved how it leveled up from clunky brute-force to slick convex opt. Feels like real quant finance now—precise, no BS.
Wrap-Up : Super fun project mixing code, viz, and theory. Got way better at building portfolios, handling risk, and dealing with messy data. Can't wait to try this on real money someday.

Tools I Used  
Python , NumPy, Pandas , Matplotlib , CVXPY 
