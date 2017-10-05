Welcome to the JmeterKnowledgeBase wiki!

# Adding Threads in Runtime 
Starting from jmeter 3.2 we haven an option to Add threads on fly as much as we need during <strong>runtime</strong>

before we start going over code base we need to be familiar with jmeter threads lets take for an example thread Group
![](https://github.com/mayank3636/JmeterKnowledgeBase/blob/master/JmeterRuntimeThreadCreation/Image/thread.PNG)

a simple thread has three parameters
1. Number of threads (users)
2.Ramp-up Period (sec)
3.Loop count(Number of iterations)

if we define fix ramp up 6 users in 6 seconds ie 1user /sec and loop count 1 then thread will fire 6 users suppose we want to fire more users in Runtime 


 