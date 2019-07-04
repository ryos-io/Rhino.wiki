In non-reactive mode, the number of threads can be configured in properties file:

```
runner.parallelisim=4
```

In reactive mode, the framework spawns as many thread as it is necessary. There is no 1:1 relation between a user and thread, instead the users will be created by producers as long as the consumers have capacity to consume them.  Otherwise, the pipeline is to be back pressured. 