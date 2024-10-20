***unit saph.promise***
# Motivation
This implementation of Promise in Object Pascal is an attempt to understand how the Javascript Promise object is a solution to the problem of managing async calls to the server. 

The JavaScript implementation allows you to define callback functions as one pleases, with parameters that one can decide at will. However, I continued to find it hard to understand the  underlying mechanism - it is entirely possible that my difficulty stemmed from being a hard-core fan of "strict-typing", especially the Object Pascal flavor of it.

This library implements the "freedom" of choosing any kind of response and reject callbacks by using a clever feature of Object Pascal - passing class types as variables.

If we have a class like this
```
type
	TPromiseCallback = class
		procedure Execute; virtual;
	end;
	
	TResolve = class(TPromiseCallBack);	
	TResolveClass = class of TResolve;
	
	TReject = class(TPromiseCallBack);
	TRejectClass = class of TReject;
	
```

Then we can have a function like this that returns a promise object

```
function promise(
		_execFunc: TPromiseExecFunc; 
		_resolveClass: TResolveClass;
		_rejectClass: TRejectClass
		): TPromise;
```

Further we can define specific implementations of the resolve class and use that to invoke `promise()`

*Note: This is representative. It is not an actual example *
```
type
	TResolveMakeAppointment = class(TResolve)
		appointmentID: string;
		personID: string;
		timeSlot: string;
		function updateOfficeCalendar: integer; // returns code
		function updatePersonCalendar: integer;
		
		procedure Execute; override;
	end;
	
	TRejectMakeAppointment = class(TReject)
		appointmentID: string;
		personID: string;
		timeSlot: string;
		function generateErrorMessage: string;	
				
		procedure Execute; override;
	end;
```

Inside the promise function we can decide whether we are going to resolve the promise or reject the promise and then assign the values to the object. To instantiate a promise object we do something like:

```
var
	appointmentPromise: TPromise;
begin
...
...
	appointmentPromise := Promise(
								@makeAppointment,
								TResolveMakeAppointment,    //Class. not object
								TRejectMakeAppointment      //Class. not object
							);
							
	appointmentPromise.run;
	
end;
```


# Design considerations
I discovered many things while trying to recreate this functionality but mostly I recognized some of the core differences of trying to achieve invocation freedom within a strictly typed language that is quite attractive about untyped scripting languages. One would have to approach the problem differently. There can be no one-to-one comparison between the two language paradigms (this is probably a redundant statement from my side).
## Self-explanatory code
First off, before using a  Promise in your application, you would have to derive the necessary subclasses for resolve and reject in order to handle the logic specific to the operation you are implementing. Although this seems to be quite tedious at first, the most obvious advantage to this approach is that the added tedium automatically prepares your code to be documented. You know immediately when you instantiate your promise, exactly what logic will be executed. Your resolve and reject classes can long and complex but they are all together in their own module (unit). When you come back to your code a year later, you can immediately find your way around the business rule. You can easily derive from your  Resolve class to implement a new or different business rule. 

The main point here is that such code makes it highly readable and maintainable. I have found this to not be the case when examining JavaScript codebases that were not put together thoughtfully. Creating a level of self-explanatory code is a matter of personal discipline. Object Pascal, on the other hand offers you an intrinsic module structure that encourages  that personal discipline. (imho).

## Resolving and Rejecting based on return value
I realized quickly that in Object Pascal, I would need to use function return values to inform the calling function what I intended to do with  - whether I want to resolve or reject.  My first iterations of this used resolve and reject as function pointers that I call from the promise function. But, because function pointers would have fixed parameters, achieving invocation freedom would then required parameters to be passed as pointers, which in turn would complicated the function body. 

The choice to send reject and resolve as object instances (which are instantiated from the ClassType variables passed to the Promise factory) make the code easier to follow and maintain.

So, you in addition to setting the required data to the resolve or reject object, you have to indicate in your function return value whether you have resolved the promise or rejected it. You can also raise an exception, which is caught in the Promise.run function, which in turn calls "catch".

Because the design required the use of function return values, I moved the invocation of the `resolve.execute` or `reject.execute` to the `Promise.run` function.  You can call resolve.execute within the promise function. There is no programmatic way to prevent that. However in order to guranatee that `resolve.execute` will be called even when you forget to call it explicitly, I implemented a call counter in the `TPromiseCallback` function that executes the `.execute` procedure only once in the lifetime of the object. So, if you call `.execute` inside your promise method, it won't be called again. If you forget to call it, it **will be called** in the `Promise.Run() `method.

## Chainablility
Javascript promises are chainable with `then()`.  This posed somewhat of a challenge to implement in Object Pascal. 

The current iteration stores each promise call in a list. Calling `then()` adds a call to the list. The `run()` method iterates through the list and calls the promise methods in the order they were added.

Unlike the Javascript implementation, `then()` does not return a new object. It returns the same object for method chaining.



