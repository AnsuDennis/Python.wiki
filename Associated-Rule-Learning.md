2 types 

# 1. Apriori 

~ is abt "People who brought also brought something else also" 

Algorithm has 3 parts 

## Support 

Movie Recommendation : support (M) = num of users watchlist containing movie M / total num of users watchlist 
Market Basket Optimization : support (I) = num of transactions containing item I / total num of transactions

## Confidence 

Movie Recommendation : confidence (M1 > M2) = num of users watchlists containing movie M1 & M2 / total num of users watchlist containing movie M1
Market Basket Optimization : confidence (I1 > I2)  = num of transactions containing I1 & I2 / total num of transactions containing I1

## Lift

Movie Recommendation : lift (M1 > M2) = confidence (M1 > M2) / support (M1)
Market Basket Optimization : lift (I1 > I2)  = confidence (I1 > I2) / support (I1)

Ex : if 10 ppl among total 100 ppl watch ex machina then support = 10 %
if 40 ppl among 100 ppl watched interstellar and among them 7 watched ex machina then confidence = 7/40 = 17.5% 
and the lift = 17.5/10 = 1.75  

**Algorithm**

* Step 1 : Set up min support & confidence
* Step 2 : take all subsets in transactions having higher support than min support 
* Step 3 : take all rules of these subsets having higher confidence than min confidence
* Step 4 : sort the rules by decreasing lift

rule with highest lift is something v need to look into to based for creating business rule / insight 

Amazon news, etc .. use combinations of specifically tailor made algorithm. Apriori is base 

# 2. Eclat

recommender system similar to apriori. Eclat algorithm has support 

## Support 

Movie Recommendation : support (M) = num of users watchlist containing movie M / total num of users watchlist 
Market Basket Optimization : support (I) = num of transactions containing item I / total num of transactions

Algorithm 

* Step 1: Set a min support
* Step 2: take all subsets in transactions having higher support than min support 
* Step 3: sort these subsets by decreasing support 

