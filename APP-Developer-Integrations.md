Primarily as a developer using the DAP to report data you’ll be using two main features.
1. Creating Focus Items in your App
2. Reporting Individual data

## Create a Program and individual focus items

Create a Program followed by creating individual focus items for each of the questions/tasks in the app (that you wish to track) – This is a one time event.  Once this is complete you’ll only need to add new focus items if you add extra features/questions to your app. Reference to the Focus Item ID (returned on creation) should be stored within your app for use when submitting analytics later.

See examples - `createProgram` and  `createFocusItem`

## Reporting Individual data
Create individual analytics items when users interact with your app. 

*Requires an ID reference to 

    - Student > Stored in your app on Login
    - Program > Hard coded in your app or use Get all programs and filter for your specific app
    - Focus Item > Stored in your app on creation ()

See examples - `createAnalyticItem`

## How To Structure Data
Each Question in an App should be considered a ‘Focus Item’. Focus Items can be grouped into Units and Sub-units to distinguish different parts of the app. 

### Hierarchy of Data
Programe > Unit > Sub Unit > Focus Item > [Individual analytic item]

For Example
Brainy Words 2000 Web > Pre-K > Restaurant > Quiz__Ice-Cream > [Student:123  –  Time:5000ms]

Some apps may need a deeper nested structure in which case you can use
Brainy Words 2000 Web(Pre-K) > Toys > Riding_toys > Quiz__Skateboard > [Student:123  –  Time:2000ms]


