# Connecting to equipment
## Creating a plugin
Step 1. Create a new javascript file in the api directory named after the equipment you wish to interact with. The file name you choose will be used throughout the lab to describe the equipment. It is called the plugin name. For example, a suitable file name to control tutorial equipment would be tutorial.js. In this case, `tutorial` is the plugin name.

Step 2. Create a folder in the api directory with the plugin name. This is where specifications that use the equipment will be stored. Following on from the previous example, I would create a new folder named `tutorial.`

Step 3. Open up the javascript file in your favourite editor and add the following.
```javascript
exports.actions = {};
```

## Writing an action
The lab server controls and communicates with the equipment using actions. An action is designed to be as simple as possible; for example, moving a motor or reading a sensor value. The exports.actions variable inside the plugin javascript file is a dictionary with the action names as keys and action functions as values. Each function takes three arguments; options, validate and callback. 

The following shows an example plugin javascript file with a single empty motor action.
```javascript
exports.actions = {
    motor: function(options, validate, callback) {
    }
};
```


Options is a javascript object (it’s up to you to decide what it will be) that contains any information needed to perform the action. For example, the options object for a motor action may be a floating point number that indicates the desired motor position. 

An initial validation is performed on an experiment specification when it is submitted. During validation, the specification and contained actions are run in validate mode. Actions running in validate mode (when the validate boolean is true) should only check whether the action is valid. It should not have any communications with the equipment. 
 
Callback is a function that should be called when an action is finished or an error occurred. The callback arguments depend on the action mode (execute or validate) and whether an error occurred. The table below shows the arguments for each situation.

|--------|-------|-----------|
|Scenario|Example|Description|
|--------|-------|-----------|
|error|callback({success:false, info:"error message");||
|validate|callback({success:true, time: 1});|time is a floating point number that represents the estimated action execution time.|
|execute|callback({success:true}, results);|results is a javascript object that contains the action results. If an action does not return anything (for example, moving a motor) then this can be undefined.|

The following shows an example plugin javascript file with a single motor action.
```javascript
exports.actions = {
    motor: function(options, validate, callback) {
    //Extract input parameters
    var input = parseFloat(options);

    //Validation
    if (!(input >= -180 && input <= 180)) {
        callback({success:false, info:"You can only enter an input value between -180 and 180 (" + options + ")"}, undefined);
        return;
    }

    //Are we only validating this function?
    if (validate) {
        callback({success:true, time: 1});
        return;
    }

    //Move the motor
    motor(number, input, function(success) {
        callback({success:true});
    });
    }
};
```