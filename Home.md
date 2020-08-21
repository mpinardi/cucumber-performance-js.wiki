## 1) [Install](https://www.npmjs.com/package/cucumber-perf)
``` 
$ npm i cucumber-perf
``` 
## 2) [Write a plan](https://github.com/mpinardi/cucumber-performance-js/wiki/Writing-Plans)
Cucumber Perf uses configuration files called Plans which are parsed using a language called Salad.
Create a plan that specify's which cucumber features to run and how.
``` 
Plan: test
Simulation: example
Group test.feature
	Runners: 2
```
## 3) Run
``` 
$ .\node_modules\.bin\cucumber-perf
``` 
Specify where your plan files and features are located. Learn more about [Runtime Options](https://github.com/mpinardi/cucumber-performance-js/wiki/runtime-options).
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