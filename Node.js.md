# What is Node.js?
I often get asked by my friends what Node.js is. And I often tell them the same thing.  
JavaScript is limited to the browser. So, some people took the engine that powered JavaScript in Google Chrome ([Chrome V8][javascript-engines]) and put it out on the table.  
So that now, you can make JavaScript work outside of your browser. You can plug in various packages, modules, and middleware and use it to build web-apps ([Express.js][expressjs website]), desktop-apps ([Proton Native][proton native website]), and mobile-apps ([React Native][react native website]).  
Since the outside environment is much larger and so very different from that of a browser, we consider *JavaScript-on-the-table* as a separate entity in itself and call it `Node.js`  

If I still have their attention by this time after all the theory, I also tell them that just like JavaScript, Node.js is also ***asynchronous***.  
That is, the program execution won't wait for an asynchronous method (a method that deals with I/O operations, network requests, database queries, etc) to return a result. So, if you write:
```javascript
function async_method(){
    //database or I/O related code here that takes time
    //at the end of operation, it returns 0 to indicate success and -1 otherwise
    if(success) return 0;
    else return -1;
}

let a = async_method();
console.log(a)            //prints undefined
```
The code after the method call will run without awaiting the result of `async_method` and variable `a` will have the value `undefined`.  

This catches their attention. So, I also mention that Node.js is ***single-threaded***.  
Unlike in an Apache server, where a thread is generally created on a per-user basis, a single thread is responsible for handling all the requests in Node.js.  
The plus side is that since there's only one thread running, it is significantly less intensive on the server RAM. But, the obvious downside is that a single unhandled error can kill the thread and bring the entire site down.  
(Imagine a big service like Netflix having its servers down for an hour all over the world because some random guy at Walmart put the wrong password while trying to log in. Now, you know the reason for my paranoia?)

Also, Node.js is ***event-driven*** and it's [*event-loop*][event-loop video] makes it a great choice for real-time applications.  
While in traditional client-server architecture, the client always _initiates_ communication and the server _sends back_ a response, now we can have a two-way communication with the help of web-sockets.  
Ideal for real-time applications such as chat-apps where a server-side emitter can be created that emits an event *to its clients* whenever a message is received.  
More info on HTTP and WebSockets [here][websockets stackoverflow] and [here][websockets medium].  
It's not like WebSockets, or event-driven architecture in general, is exclusive to Node.js. But, it is fundamental to the Node.js architecture.

All in all, these are the features that people love Node.js for.
- Being asynchronous makes it fast.
- Being single-threaded makes it light on resources.
- Being event-based makes the asynchronicity and single-threaded-ness possible.

Thus, I believe you would want to use Node.js if you:
- want to build **network-heavy** applications
- want to build something quick that is supposed to be scalable
- want to build a real-time application
- are going to deal with JSON data a lot  
(Many NoSQL databases such as MongoDB and DynamoDB store data in JSON format)

You might not want to go with Node.js if you
- want to build **computation-heavy** applications
- are concerned about robustness and stability
- are concerned about concurrency
    > I/O may not block the server but your code certainly does. If I call `sleep()` for 5 seconds, my server will be unresponsive during that time.  
    > — Alexandra Grant (From [The Way of the Gopher][gopher medium article])     
    
    Basically, if your Node.js based server receives a lot of requests concurrently (i.e. at the same time) requiring [computation-heavy][node computation bottleneck] work, your application is going to suffer.

Now, I'd like to take a moment and mention here, after talking about all the features of Node.js, that Node.js is fairly new compared to other languages.  
Node.js was officially released in 2010 and it has been growing rapidly since. ([Check Node.js timeline here][nodejs-timeline])  
Other major programming systems such as Java, PHP and Python have been around from the 90s.

One thing to note at this point is, you'll find terms like _EcmaScript, EcmaScript-262, ES6, ES2015_ a lot.  
This [medium article][ecmascript-medium] does a great job of explaining what EcmaScript is and how it's related to JavaScript.  
Simply put, EcmaScript is the recipe. JavaScript is the cake.  
It's not the only ~dialect~ cake though. There's also [ActionScript][actionscript] (which was pretty popular when Adobe Flash was a thing) and [JScript][jscript].  

[expressjs website]: https://expressjs.com
[proton native website]: https://proton-native.js.org/#/
[react native website]: https://facebook.github.io/react-native/
[websockets stackoverflow]: https://stackoverflow.com/a/12855533/5968979
[websockets medium]: https://medium.com/@dominik.t/what-are-web-sockets-what-about-rest-apis-b9c15fd72aac
[event-loop video]: https://youtu.be/8aGhZQkoFbQ
[node computation bottleneck]: https://stackoverflow.com/a/16802856/5968979
[gopher medium article]: https://medium.com/digg-data/the-way-of-the-gopher-6693db15ae1f
[javascript-engines]: https://en.wikipedia.org/wiki/JavaScript_engine#JavaScript_engines
[nodejs-timeline]: http://blog.builtinnode.com/post/a-history-of-node-js
[ecmascript-medium]: https://medium.freecodecamp.org/whats-the-difference-between-javascript-and-ecmascript-cba48c73a2b5
[actionscript]: https://en.wikipedia.org/wiki/ActionScript
[jscript]: https://en.wikipedia.org/wiki/JScript