2 types 

# 1. Apriori 

"People who brought also brought something else also" 

Algorithm has 3 parts 

## Support 

Movie Recommendation : support (M) = num of users watchlist containing movie M / total num of users watchlist 
Market Basket Optimization : support (I) = num of transactions containing I / total num of transactions

## Confidence 

Movie Recommendation : confidence (M1 > M2) = num of users watchlists containing movie M1 & M2 / total num of users watchlist containing movie M1
Market Basket Optimization : confidence (I1 > I2)  = num of transactions containing I1 & I2 / total num of transactions containing I1

Lift

Movie Recommendation : lift (M1 > M2) = confidence (M1 > M2) / support (M1)
Market Basket Optimization : lift (I1 > I2)  = confidence (I1 > I2) / support (I1)

