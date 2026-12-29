# Auto Insurance Claims Simulation and Pricing (Excel)

How much should an insurer charge for an auto policy, and how often would it still lose money at that price?

I built this Excel workbook to answer both questions using real French auto insurance data. It cleans the data, simulates 1,000 years of claims, and prices a group of 200 policies on an interactive dashboard.

## Main results

These use a €500 deductible, a €100,000 limit per claim, and 200 policies.

| Result | Amount |
|---|---|
| Average claims per policy per year | 0.0747 |
| Expected claims cost per policy | about €106 |
| Price per policy (adds 20% expenses and 5% profit) | about €141 |
| Expected claims per year, all 200 policies | about €21,200 |
| Chance of losing money in a year | about 1 in 4 |
| Claims in a 1-in-100 bad year | about €120,000 to €135,000 |

**Even a fair price loses money in about one year out of four.** Most years cost less than average, but a few very bad years cost far more.

## How it works

1. **Clean the data.** I used Power Query to match two files, one with claim counts and one with claim amounts. I found 9,116 policies that listed claims but had no amounts and removed them, along with a few other mismatches. Both files then agreed on 26,443 claims.
2. **Model how often claims happen.** I used a Poisson distribution, a common way to model the number of random events in a year.
3. **Model how large claims are.** I first tried a lognormal curve, but its average claim was about 21% too low. I switched to bootstrapping, which draws at random from the real claim amounts.
4. **Simulate 1,000 years.** Each year gets a random number of claims and a random size for each one. The deductible and limit are then applied.
5. **Set the price.** The price covers expected claims, expenses, and profit.
6. **Compare options.** The dashboard shows how price and risk change across 36 combinations of deductible and limit.

## What I learned

Low deductibles and low limits gave the most expected profit for the risk taken. A high deductible removes the small and predictable claims. A high limit adds rare and very large claims that make results swing much more from year to year.

## Using the workbook

1. Download the workbook and open it in desktop Excel.
2. On the Dashboard tab, change the yellow cells.
3. Press **F9** to recalculate.

Simulated results change each time slightly because the model uses random numbers.

## Limitations

- Every policy has the same expected claim rate. A real pricing model would account for things like driver age, vehicle, and region.
- The Poisson distribution assumes the variance of claim counts equals the average. Real claim counts often vary more than that.
- Bootstrapping can't produce a claim larger than the largest one in the data.
- With 1,000 simulated years, the 1-in-100 result is a rough estimate.

## Data and tools

- **Data:** freMTPL2freq and freMTPL2sev, French motor third-party liability data originally from the CASdatasets collection
- **Tools:** Excel, including Power Query, data tables, and charts
- **AI assistance:** I used Claude as a tutor to check my work and for help with parts of the dashboard and some written descriptions.
