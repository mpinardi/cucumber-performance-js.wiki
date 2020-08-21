```
$ .\node_modules\.bin\cucumber-perf
``` 
Specify where your plan files and features are located.
``` 
$ .\node_modules\.bin\cucumber-perf -p \plans \features
``` 
And what tags to use
``` 
$ .\node_modules\.bin\cucumber-perf -p \plans --perf-tags @first \features -t @example
```
Use [Plugins](https://github.com/mpinardi/cucumber-performance-js/wiki/plugins)
``` 
$ .\node_modules\.bin\cucumber-perf -p \plans \features -f summary
```