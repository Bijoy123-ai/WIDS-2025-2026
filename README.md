Markowitz Portfolio Optimization – My Assignment README
Quick Overview  
This project was all about digging into historical stock prices to see how risk, returns, and diversification actually play out using Markowitz's mean-variance theory. Over a few assignments, I messed around with asset behaviors, plotted some cool portfolio graphs, and built optimizers—first with brute-force hacks, then properly with CVXPY.

What I Actually Learned  
- How to calculate covariance and correlation between stocks and figure out why some companies move in sync (or not).  
- Estimating risk-return for single stocks and whole portfolios.  
- Diversification is magic—it cuts risk because assets don't all tank together.  
- Made a ton of graphs: risk-return scatters, the Efficient Frontier, weight visualizations. Those were wild.  
- CVXPY crushes brute-force or grid searches—gives you the math-proven best portfolio.  
- You can kinda peek into future stock moves from history... but yeah, big caveats there.  

The graphs were honestly insane—turned this abstract theory into something I could see and feel.

Graph Highlights  
- Risk-return plots showed which portfolios sucked (dominated) vs. the efficient ones.  
- Efficient Frontier = the ultimate risk vs. return tradeoff curve.  
- Solo stocks looked meh sometimes, but mixed in? Game-changers.  
- Brute-force vs. random vs. CVXPY? Optimization wins hands down.  
- Stressed market correlations vs. normal ones proved diversification fails when you need it most.  
Portfolio theory is basically geometry of how assets vibe together, not just chasing high returns.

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

Wrap-Up  
Super fun project mixing code, viz, and theory. Got way better at building portfolios, handling risk, and dealing with messy data. Can't wait to try this on real money someday.

Tools I Used  
- Python  
- NumPy, Pandas  
- Matplotlib  
- CVXPY 
