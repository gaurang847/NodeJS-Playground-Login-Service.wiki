> *"If Google’s V8 Engine is the heart of your Node.js application, then callbacks are its veins."*  
  — Fred K. Schott ([The Node.js Way - Understanding Error-First Callbacks][callbacks-veins])

Asynchronicity with single-threaded-ness. That's part of Node.js's schtick that made it so popular so quickly.  
And callbacks are fundamental blocks that make its asynchronicity possible.  
Promises are a wrapper around callbacks. And async/await is a wrapper around promises. But in the end, all asynchronous code in Node.js directly or indirectly works with the help of callbacks.

Initially, I used to think that that's the end of it. That [it's callbacks all the way down][callbacks-all-the-way-down].  
I thought callback is like fairy dust that magically makes the asynchronous code to work.  
Suppose m1() is an asynchronous function that takes a callback. How does m1() do its asynchronous work? Does it use another function with a callback?  
If so, then where does this chain of callbacks end?
```javascript
m1(callback);                                        //the function m1
---
function m1(callback){                               //inside function m1
    callback(innerCallback);
}
---
function callback(innerCallback){                    //inside function callback
    innerCallback(innerInnerCallback);
}
---
function innerCallback(innerInnerCallback){          //inside function innerCallback
    innerInnerCallback(innerInnerInnerCallback);
}
```

This was at the time when I had just started learning JavaScript. Probably before I even started this project. I didn't clearly understand at that time how the synchronous and asynchronous implementations of the same method are fundamentally different.
```javascript
//implementation 1: synchronous
function(){
    const url = 'http://www.example.com';
    const downloadDirectory = './myDir';
    let img = downloadImage(url);
    saveImage(img, downloadDirectory);
}

//implementation 2: asynchronous with callback
function(){
    const url = 'http://www.example.com';
    downloadImage(url, function(img){
        const downloadDirectory = './myDir';
        saveImage(img, downloadDirectory);
    })
}
```
I just had a vague idea that asynchronicity meant that results of certain operations won't be available immediately.  
And I simply believed cascading the code into callbacks made the asynchronous code synchronous again.
I thought that the time between the asynchronous call being made and the result being fetched is supposed to be handled by me. And that since I'm passing a callback that executes once the result is available, I'm practically making my code to wait for the result. And so, that's the same as synchronous code.  

I asked my TL why do we have to write code in such wackadoo manner. And how do callbacks make asynchronous code synchronous anyway?  
And he told me they don't. And that Node.js is [event-driven][nodejs-events].  
And that's when it all started making sense.  
It's not callbacks all the way down. There's a concrete floor below. That's made of events.  
So, the callback eventually turns into an [event handler][callbacks-events].
```javascript
m1(callback);                                               //the function m1
---
function m1(callback){                                      //inside function m1
    callback(innerCallback);
}
---
function callback(innerCallback){                    
    let events = require('events');
    let eventEmitter = new events.EventEmitter();

    eventEmitter.on('async job complete', innerCallback);   //somewhere down the callback chain
}
```
Once the async job is completed, it emits an event that'll call the callback.  
But the Node.js thread won't be blocked until then. It is free to do any other tasks. And that's something Node.js handles automatically.  
Once the async job is complete, the corresponding ~callback~ handler will be added to the Node.js stack for execution.

If callbacks are the veins of your Node.js application, then events are its blood.  
The callbacks might be visible on the outside. But if you cut an (asynchronous) callback open, you'll beyond a doubt find events.

[callbacks-veins]: http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/
[callbacks-all-the-way-down]: https://en.wikipedia.org/wiki/Turtles_all_the_way_down
[nodejs-events]: https://www.sitepoint.com/nodejs-events-and-eventemitter/
[callbacks-events]: https://softwareengineering.stackexchange.com/a/194581