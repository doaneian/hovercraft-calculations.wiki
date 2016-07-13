OVERVIEW
---
This project explains how to build a hovercraft.  The webpage defaults to the how it works page, which provides a general overview for how a hovercraft works.  The calculations page returns blower specs for a set of inputs.  The calculations explanation page goes into more detail for how the calculations were performed.

Currently this project is front end only.

TECHNOLOGIES USED
---
- React/Redux
- Bootstrap
- Node

FILE STRUCTURE
---
```
.
+--_assets                                    ;images and diagrams  
+--_client                                    ;client side code  
|  |- config                                 ;configuration files  
|  |  |- initial-state  
|  |  |  |- initial-state.js                 ;defines the initial state  
|  |  |- app-constants.js                    ;defines constants for use throughout the app 
|  |- pages                                  ;front end pages  
|  |  |- calculation                         ;calculation page  
|  |  |  |- components  
|  |  |  |  |- inputs                        ;inputs for calculations
|  |  |  |  |  |- action-handlers  
|  |  |  |  |  |  |- inputs.action-handler.js  
|  |  |  |  |  |- actions  
|  |  |  |  |  |  |- inputs.actions.js  
|  |  |  |  |  |- reducers  
|  |  |  |  |  |  |- calculations.reducer.js
|  |  |  |  |  |  |- index.js
|  |  |  |  |  |- views  
|  |  |  |  |  |  |- inputs.js  
|  |  |  |  |  |  |- inputs.less  
|  |  |  |  |- outputs  
|  |  |  |  |  |- blower-chart.js  
|  |  |  |  |  |- outputs.js
|  |  |  |  |  |- outputs.less  
|  |  |  |  |- calculations.js  
|  |  |  |  |- calculations.less
|  |  |  |  |- inputs.js
|  |  |- calculations-explanation  
|  |  |  |- calculations-explanation.js  
|  |  |  |- 

```


CALCULATIONS EXPLANATION
---