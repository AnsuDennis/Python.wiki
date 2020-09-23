Evaluating Classification Model Performance 

False Positives & False Negatives

Both model predicition r wrong
False positive (Type I error) --> We predicted that there will be an effect, but effect did not occur. Predicted positive but was negative.
False negative (Type II error) --> We predicted that there will not be any effect, but effect did occur.  Predicted negative but was positive.

Confusion Matrix 

quick overview of hhow ur model is performing . drawn against actual results vs predicted results.

Accuracy rate = correct predictions / total observations 

Error rate = wrong predictions / total observations 

Accuracy Paradox 

u should not entirely base on accuracy rate as in some cases if we consider the accuracy rate when model is not used ( predict all outcome to be 0 or 1) can be higher than when model is used 

CAP curve

plotting cap curve u will b able 2 compare models 2 each other and understand how much gain u get by shifting from one model to another. it can have random model, poor model, good model & crystal ball(ideal model) if any curve goes below random - its very bad model 

CAP = cumulative accuracy profile is not same as ROC = receiver operating characteristic 

CAP analysis -  
1 approach : 
area under good model / area under ideal model
closed to 1 better closer to 0 bad

2nd approach by only looking at the curve : 

50% population of total contacted - check the corresponding purchased population if the corresponding purchase population is x %

x < 60% model is rubbish 
60 % < x < 70 % model is poor 
70 % < x < 80 % model is good 
80 % < x < 90 % model is very good 
90 % < x < 100 % model is too good 

forward looking variable or overfitting model can make too good model. So need to check for them 
forward looking variable - It shouldn't be in the data because it is not looking into future. like 0 credit score customers left the bank and the model is getting good % because of their absence 
overfitting model - new dataset make model perform less accurately as model is over fitting the existing dataset 

u should choose the model based on whether ur problem is linear or non linear. 
if problem is linear, then go for logistic regression or SVM. 
if problem is non-linear, then go for K-NN, Naive Bayes, Decision Tree or Random Forest

then from business point of view, u would rather use 

-logistic regression or naive bayes when u want to rank ur predictions by their probability. For ex if u want to rank ur customers from the highest probability that they buy a certain pdt, to the lowest probability. eventually that allows u to target ur marketing campaigns. And of course for this type of business pbm, u should use logistic regression if ur prbm is linear, and naive bayes if ur prbm is nonlinear. 

SVM when u want to predict which segment ur customer belong to. segments can b any king of segments, for example some market segments u identified earlier with clustering. 

-decision tree when u want to have clear interpretation of ur model results 

-random tree when u r just looking for high performance with less need for interpretation 

The hyperparameters r parameters that r not learnt and that are fixed values inside the model equations. For ex, the regularization parameter lambda or the penalty parameter C r hyperparameters. so far we used the default value of these hyperparameters, & v haven't serached for their optimal value so that ur model reaches even hiher performance. finding their optimal value is exactly what parameter tuning is abt. 



  
