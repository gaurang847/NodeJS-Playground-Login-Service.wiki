# What is Node.js?
I often get asked by my friends what Node.js is. And I often tell them the same thing.  
JavaScript is limited to the browser. So, some people took the engine that powered JavaScript in Google Chrome and put it out on the table.  
So that now, you can make JavaScript work outside of your browser. You can plug in various packages, modules and middleware and use it to build web-apps ([Express.js][1]), desktop-apps ([Proton Native][2]), and mobile-apps ([React Native][3]).  
Since the outside environment is much larger and so very different from that of a browser, we consider *JavaScript-on-the-table* as a separate entity in itself and call it `Node.js`  

If I still have their attention by this time, I also tell them that just like JavaScript, Node.js is also ***asynchronous***. That is, the program execution won't wait for your asynchronous method (a method that deals with I/O operations, network requests, database queries, etc) to return a result. So, if you write:
```javascript
//code before method call
let a = async_method();
//code after method call
```
The code after the method call will run without awaiting the result of `async_method` and variable `a` will have the value `undefined`.  

If I STILL have their attention, I also mention that Node.js is ***single-threaded***. Unlike in an Apache server, where a thread is created on a per user basis, a single thread is responsible for handling all the requests in Node.js.  
The plus side is that since there's only one thread running, it is significantly less intensive on the server RAM. But, the obvious downside is that a single unhandled error can kill the thread and bring the entire site down.  
(Imagine a big service like Netflix having its servers down for an hour all over the world because some random guy at Walmart put the wrong password while trying to log in. Now, you know the reason for my paranoia? )

Also, Node.js is ***event-based***. More on that later.  
But these are the features that people love Node.js for.
- Being asynchronous makes it fast.
- Being single-threaded makes it light on resources.
- Being event-based makes the asynchronicity and single-threaded-ness possible.

And thus, I believe if you want to build something quick that is supposed to be scalable, you should definitely consider a Node.js based stack for your project. However, if robustness and stability is your concern, you might want to be careful.

[1]: https://expressjs.com
[2]: https://proton-native.js.org/#/
[3]: https://facebook.github.io/react-native/