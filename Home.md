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

if we define fix ramp up 6 users in 6 seconds ie 1user /sec and loop count 1 then thread will fire 6 users suppose we want to fire more users in Runtime
 
jmeter/src/core/org/apache/jmeter/threads/ThreadGroup.java
@Override
 
    public JMeterThread addNewThread(int delay, StandardJMeterEngine engine) {
 
        long now = System.currentTimeMillis();
 
        JMeterContext context = JMeterContextService.getContext();
 
        JMeterThread newJmThread;
 
        int numThreads;
 
        synchronized (addThreadLock) {
 
            numThreads = getNumThreads();
 
            setNumThreads(numThreads + 1);
 
        }
 
        newJmThread = startNewThread(notifier, threadGroupTree, engine, numThreads, context, now, delay);
 
        JMeterContextService.addTotalThreads( 1 );
 
        log.info("Started new thread in group {}", groupNumber);
 
        return newJmThread;
 
    }
jmeter 3.2 has a function
 addNewThread(int delay, StandardJMeterEngine engine)
we can use feedback from master to add threads in realtime via slave
here is dummy code which can be used to add threads in realtime
    
    JMETER JSR SAMPLER
    def tg = ctx.threadGroup
    if ( tg.numThreads < 30) {
    tg.addNewThread(1000, ctx.engine)
    }
 
Take Feedback from controller send to slave so according to our use case
 
    JSR SAMPLER
    def tg = ctx.threadGroup
    if ( MASTERTHREADS < STEPLOAD) {
    tg.addNewThread(STEPDURATION, ctx.engine)
    }
here MASTERTHREADS is number of threads reported by MASTER node
we can use Redis to log and store current threads in master then using redis data config set to get the Master threads

[Redis](https://www.tutorialspoint.com/redis/index.htm)

 