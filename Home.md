# Welcome to the elite-async wiki!

This Wiki contains documentation for elite-async control flow methods.

### 1. `every()`
Overview - `every(array,repetitorfn,callback)`

Signals `true` if every element in `array` passes truth test in `repititorfn` function or if `false` value is signaled then it will terminate the flow hence not iterating through the remaining elements in an array. 

At the completion of iteration through all values, the helper `callback` function is to mock through the flow with end result as per condition mentioned that if all elements in array are iterated and yet there is no `false` signal event occured, then the invocation `(err,results)` will have `results` as truthy value and `err` as null. Or else if `false` signal occured then it will terminate and return to this final callback and `err` will contain error message and `results` will be null. 

Parameters -
* `array` (Required) - An array as a data structure to iterate through test values
* `repetitorfn` (Requried) - A truth test function(async function) to signal boolean flag. Should be invoked with (item,callback)
* `callback` (Required) - Callback to possess end result and can **mock** the flow. Invoked with (err,result) and if `err` is not equal to `null` then the flow was terminated(due to `repetitorfn` returning false flag ) else success(viceversa).

Example - 
```js
every(
  ["yes", "yes", "yes"],
  function(answer, callback) {
    if (answer === "yes") {
      callback(null, true);
    } else {
      var err = "Error occurred";
      callback(null, false);
    }
  },
  function(err, result) {
    if (err) {
      console.log("err: ", err);
    } else {
      console.log("Result : ", result);
    }
  }
);
```

### 2. `filter()`
Overview - `filter(array,repetitorfn,callback)`

Returns a **resultant array consisting of values in `array`** which pass truth test in `repetitorfn`. You can get resultant array with helper callback provided to mock the flow

Parameters -
* `array` (Required) - An array as a data structure to iterate through test values
* `repetitorfn` (Requried) - A truth test function(async function) to signal boolean flag. Should be invoked with (item,callback)
* `callback` (Required) - Callback to possess end result and can **mock** the flow. Invoked with `(err,results)` and if `err !== null` , then contains error data/message or else `err === null` then else `results` contains a resultant array of values that passed truth test

Example -
```js
filter(
  ["file1", "file2", "file1"],
  function(path, callback) {
    if (path !== "file1") {
      setTimeout(function() {
        callback(null, true);
      }, 1000);
    } else {
      setTimeout(function() {
        var err = "Error occurred";
        callback(err);
      }, 1000);
    }
  },
  function(err, result) {
    if (err) {
      console.log("err: ", err);
    } else {
      console.log("Result : ", result);
    }
  }
);
```