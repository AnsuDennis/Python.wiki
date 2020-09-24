Reinforcement Learning is used to solve interacting prbms where the data observed up to time t is considered to decide which action to take at time t + 1. It is also used for AI when training machines to perform task such as walking. Desired outcomes provide the AI with reward, undesired with punishment. Machine learn through trial and error. 

In this part, u will understand and learn how to implement the following ~ models
1. Upper confidence bound(UCB)
2. Thompson Sampling

# Upper confidence bound(UCB)

The multi-armed bandit prbm 

* we have d arms. for ex: arms r ads that v display to users each time they connect to a web page 
* each time a user connects to this web page, that makes a round 
* at each round n, we choose one ad to display to the user 
* at each round n, ad i gives reward ri(n) elem of {0,1}:ri(n) = 1 if the user clicked on the ad i, 0 if the user didn't
* our goal is to maximize the total reward we get over many rounds 

UCB Algorithm

* Step 1: 
At each round n, we consider 2 num for each ad i:
* * Ni(n) - the num of times the ad i was selected up to round n,
* * Ri(n) - the sum of rewards of the ad i up to round n 
* Step 2: 
from these 2 num we compute:
* * the ave reward of ad i up to round n  ri(n) = Ri(n) / Ni(n)
* * the confidence interval at round n 
* Step 3: 
we select the ad i that has max UCB which is sum of step 2 o/p s 

# 2. Thompson Sampling

Algorithm

* Step 1: 
At each round n, we consider 2 num for each ad i:
N ito1 (n) - the no of times the ad i got reward 1 up to round n
N ito0 (n) - the no of times the ad i got reward 0 up to round n
* Step 2:
for each ad i, we take a random draw from the distribution 
* Step 3: we select the ad that that highest draw

everytime u add info distribution becomes more & more refined. 

UCB - deterministic. it is very st fwd of wht is going to happen. it knows wht the variable r to b used    
 UCB needs update at every round - algorithm need to b updated to 

Thompson - probabilistic,
can accommodate delayed feedback - ex websites/ ads where u could not get instant feedback
better empirical evidence
better than UCB




