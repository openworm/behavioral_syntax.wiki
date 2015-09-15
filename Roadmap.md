##The current roadmap in brief: 
1. Build tools for analysis of discrete sequences(n-gram models, grammar inference algorithms...) 
2. Analyse the effectiveness of these tools for phentoyping C. Elegans behavior. 
3. Use effective tools for building classification algorithms. 
4. Answer this: How do we abstract what the worm is actually 'doing' from how the worm is actually performing a particular behavior? 

###Big questions:
1. We will never understand what the sequence of shapes mean in themselves. We have the same problem as NLP researchers because the sequence of symbols(postures) are an abstraction of result of the analysis of multiple data streams(pressure, temperature, chemical gradients, fatigue, hunger). 
2. An n-gram model without constraints will not be very good at predicting behavioral output. The two previous postures might give an idea of the next posture, but that's it. Predicting the behavior of the worm with a great deal of accuracy is probably impossible due to its stochastic nature. 
3. To what extent is the behavior of the worm predictable? 
4. Can behavior be decomposed into a deterministic and stochastic function of inputs? i.e. B(x1,x2,...) = Derm(x1,x2,...)+Stoch(x1,x2,x3,...)



