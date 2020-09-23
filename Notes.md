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







  
