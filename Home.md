Pattern recognition on events is by itself a good idea.
We do it at Microsoft but not at this low level.
There’s no need to go that low to notice suspicious patterns.

It’s solution that’s too complex for this problem: you want to recognize the exact pattern of each app, which is interesting but not necessarily useful for security applications, as there are much easier solutions to detect malicious behavior. The quantity of data to process would be so huge that it may not be worth it to process it in real time.
Most importantly, do you have enough labelled data to prove that this method even works?

It may be interesting for select customers who need extreme security from APT (advanced persistent threats).
It’s not the market we’re interested in at Microsoft so I don’t know it that well.
But there are a lot of questions to answer / things to prove before knowing if it’s worth it.
Being good at Kernel programming will help a lot for the first steps of collection / preprocessing, to transform the raw data into signals on which you can train a neural network.

Last thought: the overhead on the endpoint to collect all these events needs to be measured. It sounds huge.


Links

*  http://www.cs.columbia.edu/~jdd/papers/isca13_malware.pdf On the Feasibility of Online Malware Detection with
Performance Counters