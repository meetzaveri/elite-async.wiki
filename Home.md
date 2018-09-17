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
* `callback` (Required) - Callback to possess end result and can **mock** the flow. Invoked with `(err,results)` and if `err !== null` , then contains error data/message or else `err === null` then else `results` contains a resultant array of values that passed truth test.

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


### 3. `waterfall()`
Overview - `waterfall(array,callback)`

Executes functions stored in `array` in series manner, **each one passing their end results to another one.**

Functions should be pattern of like this example -

```js
function(arg, callback) {
      console.log("Use prevData 1", arg);
      var caption = "works 0";
      if (arg === "yes") {
        callback(null, caption); // passing caption as end result (i.e. this function's) to next function
      } else {
        console.log("arg else", arg);
        var err = "Some error occured in fn.1";
        callback(err, null); // passing error(err) and null as second parameter to terminate whole series
      }
    }
```

If callback is invoked with `(err,null)` then it will terminate the operation there immediately. You can catch resultant error at final `callback` which will be end mock of the flow.

Parameters -
* `array` (Required) - An array as a data structure to iterate through functions
* `callback` (Required) - Callback to receive resultant error and result(s) at the end of the operation. 

Example -
```js
waterfall(
  [
    function(callback) {
      callback(null, "yess");
    },
    function(arg, callback) {
      console.log("Use prevData 1", arg);
      var caption = "works 0";
      if (arg === "yes") {
        callback(null, caption);
      } else {
        console.log("arg else", arg);
        var err = "Some error occured in fn.2";
        callback(err, null);
      }
    },
    function(caption, callback) {
      console.log("Use prevData 2", caption);
      var caption = false;
      callback(null, caption);
    },
    function(bool, callback) {
      if (bool) {
        console.log("Use prevData 3", bool);
        var caption = " works 2!";
        callback(null, caption);
      } else {
        var err = "Some error occured in fn.3";
        callback(err, null);
      }
    }
  ],
  function(err, results) {
    console.log(err, results);
    if (err) {
      console.log("err === ", err);
    } else {
      console.log("Return nothing. Execution successful");
    }
  }
);
```

### 4. `auto()`
Overview - `auto(tasks,callback)`

Determines the best order for running the AsyncFunctions in tasks, based on their requirements. Each function can optionally depend on other functions being completed first, and each function is run as soon as its requirements are satisfied.

If a function is dependent on one or more, express it like `fn3 : ['fn1','fn2',function(results,callback){ // results of fn1 and fn2 }]`.

If not, then simply express it as `fn1 : function(cb){ cb(null,'dataToPass')}`.

To write function's name as a key in object

Parameters -
* `tasks` (Required) - An object as a data structure with **key** describing function name and **value** with actual function.
* `callback` (Required) - Callback to possess end result and can **mock** the flow. Invoked with `(err,results)` and if `err !== null` , then contains error data/message or else `err === null` then else `results` contains a resultant array of values that passed truth test.

Example -
```js
auto(
  {
    get_data: function(callback) {
      console.log("in get_data");
      // async code to get some data

      setTimeout(function() {
        callback(null, "data", "converted to array");
      }, 3000);
    },
    make_folder: function(callback) {
      console.log("in make_folder");
      // async code to create a directory to store a file in
      // this is run at the same time as getting the data

      setTimeout(function() {
        callback(null, "folder");
      }, 2000);
    },
    write_file: [
      "get_data",
      "make_folder",
      function(results, callback) {
        console.log("in write_file", JSON.stringify(results));
        // once there is some data and the directory exists,
        // write the data to a file in the directory
        callback(null, "filename");
      }
    ],
    make_file: [
      "write_file",
      function(results, callback) {
        console.log("in make_file", JSON.stringify(results));
        // once there is some data and the directory exists,
        // write the data to a file in the directory
        callback(null, { file: results, email: "user@example.com" });
      }
    ]
  },
  function(err, results) {
    console.log("err = ", err);
    console.log("results = ", results);
  }
);
```

### 5. `each()`
Overview - `each(tasks,repetitorfn,callback)`

Applies the function iteratee(repetitorfn) to each item in `tasks`, in parallel. The `repetitorfn` is called with an item from the list, and a callback for when it has finished. If the `repetitorfn` passes an error to its callback, the main callback (for the each function) is immediately called with the error.

Note, that since this function applies iteratee to each item in parallel, there is no guarantee that the iteratee functions will complete in order.

Parameters -
* `tasks` (Required) - An object as a data structure with **key** describing function name and **value** with actual function.
* `repetitorfn` (Requried) - An async function to apply to each item in coll. Invoked with (item, callback). The array index is not passed to the iteratee. 
* `callback` (Required) - Callback to possess end result and can **mock** the flow. Invoked with `(err,results)` and if `err !== null` , then contains error data/message or else `err === null` then else `results` contains a resultant array of values that passed truth test.

Example -
```js
var openFiles = ["dijkstra", "prims", "kruskal", "bellman-ford"];
// assuming openFiles is an array of file names
each(
  openFiles,
  function(file, callback) {
    // Perform operation on file here.
    console.log("Processing file " + file);

    // Simulating async behaviour with setTimeout
    setTimeout(function() {
      if (file.length > 9) {
        console.log("This file name is too long", file);
        callback("File name too long");
      } else {
        // Do work to process file here
        console.log("File processed");
        callback();
      }
    }, 2000);
  },
  function(err) {
    // if any of the file processing produced an error, err would equal that error
    if (err) {
      // One of the iterations produced an error.
      // All processing will now stop.
      console.log("A file(s) failed to process : ", err);
      return;
    } else {
      console.log("All files have been processed successfully");
    }
  }
);
```