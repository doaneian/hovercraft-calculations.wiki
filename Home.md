OVERVIEW
---
This project explains how to build a hovercraft.  The webpage defaults to the how it works page, which provides a general overview for how a hovercraft works.  The calculations page returns blower specs for a set of inputs.  The calculations explanation page goes into more detail for how the calculations were performed.

Currently this project is front end only.

BACKGROUND
---
My dad and I built a hovercraft while I was in high school.  Our goals were for it to be rideable, actually hover (no special effects), and most importantly, be safe.  It took us several years to reach these goals, mainly because of all the things we had to learn along the way.  Initially we wanted to provide plans for our exact hovercraft, but we later decided it would be better to leave the design open ended.  Instead, we want to share the lessons that we learned that were crucial to getting the hovercraft to work, such as what are the fundamental principles for a hovercraft skirt design as well as the importance of achieving high efficiency on the drive system.  We also want to provide users with the ability to calculate what size blower they will need to get their design to work.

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
|  |  |  |- calculations.js                    ;calculations page view  
|  |  |  |- calculations.less                  ;calculations page styles  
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
|- lib                                         ;build files from webpack
|  |- main.js
|  |- main.js.map
|- prod                                        ;production files to deploy
|  |- main.js
|- index.html  
|- package.json
|- README.md
|- webpack.config.js
```

TESTING
---
Mocha is used for testing.  Unit tests are named after the file they are testing (ex. length.spec.js).  The npm test script runs mocha with the option to look for any file that ends in .spec.js.  The test file should appear in the same location as the file it is testing.