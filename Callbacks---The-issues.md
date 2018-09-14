Using callbacks, any code that is dependent on the asynchronous method needs to be passed as a callback function.  
So, if you're converting a synchronous program to an asynchronous one, every time you come across an asynchronous method call, you'll have to break the code and create a new callback. Every method you create will always have to end with an asynchronous method call.  
