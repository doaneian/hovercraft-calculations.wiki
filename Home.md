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
|  
|- assets                                      ;images and diagrams  
|- client                                      ;client side code  
|  |- config                                   ;configuration files  
|  |  |- initial-state  
|  |  |  |- initial-state.js                   ;defines the initial state  
|  |  |- app-constants.js                      ;defines constants for use in the app
|  |- pages                                    ;front end pages  
|  |  |- calculation                           ;calculation page  
|  |  |  |- components  
|  |  |  |  |- inputs                          ;inputs for calculations
|  |  |  |  |  |- action-handlers  
|  |  |  |  |  |  |- inputs.action-handler.js  ;action handlers for calculation inputs  
|  |  |  |  |  |- actions  
|  |  |  |  |  |  |- inputs.actions.js         ;actions for calculation inputs  
|  |  |  |  |  |- reducers  
|  |  |  |  |  |  |- calculations.reducer.js   ;reducer for calculations
|  |  |  |  |  |  |- index.js                  ;combines calculations reducers
|  |  |  |  |  |- views  
|  |  |  |  |  |  |- inputs.js                 ;input component view  
|  |  |  |  |  |  |- inputs.less               ;styles for input component  
|  |  |  |  |- outputs  
|  |  |  |  |  |- blower-chart.js              ;sets up the pressure vs volume chart  
|  |  |  |  |  |- outputs.js                   ;outputs component view  
|  |  |  |  |  |- outputs.less                 ;outputs component view styles  
|  |  |  |  |- calculations.js                 ;calculations page view  
|  |  |  |  |- calculations.less               ;calculations page styles  
|  |  |- calculations-explanation              ;calculations explanation page  
|  |  |  |- calculations-explanation.js  
|  |  |  |- calculations-explanation.less  
|  |  |- how-it-works                          ;how it works page  
|  |  |  |- how-it-works.js  
|  |  |  |- how-it-works.less  
|  |  |- main.js                               ;main component for other pages  
|  |- utilities                                ;helper functions for rest of app
|  |  |- calculations                          ;calculations for rest of app
|  |  |  |- area.js                            ;calculate area and needed nozzle area  
|  |  |  |- flowrate.js   
|  |  |  |- pressure.js  
|  |  |  |- slope.js  
|  |  |  |- velocity.js                        ;calculates velocity given pressure
|  |  |- conversions                           ;useful unit conversion functions  
|  |  |  |- angle.js  
|  |  |  |- force.js
|  |  |  |- length.js  
|  |  |  |- pressure.conversion.js  
|  |  |  |- weight.js  
|- lib                                          ;build files from webpack
|  |- main.js
|  |- main.js.map
|- prod                                         ;production files to deploy
|  |- main.js
|- index.html  
|- package.json
|- README.md
|- webpack.config.js
```

CALCULATIONS EXPLANATION
---