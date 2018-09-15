> *"If Google’s V8 Engine is the heart of your Node.js application, then callbacks are its veins."*  
  — Fred K. Schott ([The Node.js Way - Understanding Error-First Callbacks][callbacks-veins])

Asynchronicity with single-threaded-ness. That's part of Node.js's schtick that made it so popular so quickly.  
And callbacks are fundamental blocks that make its asynchronicity possible.  
Promises are a wrapper around callbacks. And async/await is a wrapper around promises. But in the end, all asynchronous code in Node.js directly or indirectly works with the help of callbacks.

Initially, I used to think that that's the end of it. That [it's callbacks all the way down][callbacks-all-the-way-down].  
I thought callbacks are like fairy dust that magically converts asynchronous code to synchronous code.  
I didn't clearly understand at that time how the synchronous and asynchronous implementations of the same method are fundamentally different.
```javascript
//implementation 1
function(){
    const url = 'http://www.example.com';
    const downloadDirectory = './myDir';
    let img = downloadImage(url);
    saveImage(img, downloadDirectory);
}

//implementation 2
function(){
    const url = 'http://www.example.com';
    downloadImage(url, function(img){
        const downloadDirectory = './myDir';
        saveImage(img, downloadDirectory);
    })
}
```
I had a vague idea that asynchronicity meant that results of certain operations won't be available immediately.  
And I simply believed cascading the code into callbacks made the asynchronous code synchronous again.
I thought that the time between the asynchronous call being made and the result being fetched is supposed to be handled by me. And since I'm passing a callback that executes once the result is available, I'm practically making my code to wait for the result. And so, that's the same as synchronous code.

[callbacks-veins]: http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/
[callbacks-all-the-way-down]: https://en.wikipedia.org/wiki/Turtles_all_the_way_down