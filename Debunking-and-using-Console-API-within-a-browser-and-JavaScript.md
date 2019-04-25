## Summary
using the console API provides debugging standardized abilities within the browser. Treated as a global object the console can be read from both inline JavaScript as well as libraries loaded (i.e. Dynamics 365 web resources). Common usage includes logging (informational and exceptions), profiling, timing, deserialization, etc.

## Logging with the console API
Logging can be achieved using multiple methods informing the browser of the severity level:
* console.log
* console.info
* console.warn
* console.error
A common example for output to the console API is: 
`console.log('Hello World!');`
Another example from the Mozilla Referenc[Mozilla Reference - Console Usage](https://developer.mozilla.org/en-US/docs/Web/API/Console#Usage)Mozilla Reference could be:
`var someObject = { str: "Some text", id: 5 };
console.log(someObject);`
and the output:
`[09:27:13.475] ({str:"Some text", id:5})`