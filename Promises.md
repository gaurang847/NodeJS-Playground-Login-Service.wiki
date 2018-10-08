## Callbacks — The issues
Using callbacks, any code that is dependent on the asynchronous method needs to be passed as a callback function.  
So, if you're converting a synchronous program to an asynchronous one line by line, every time you come across an asynchronous method call, you'll have to split the code and put everything that comes after the async method call in a callback.  
Thus, an asynchronous method call will always be a breaking point to your functions.  
For example, synchronous code:
```javascript
function m1(){
    let a = getValueFromFile1();        //1st asynchronous call
    let b = getValueFromFile2();        //2nd asynchronous call
    let sum = a + b;
    printSumToFile3(sum);               //3rd asynchronous call
    console.log('Success.');
}
```
Asynchronous equivalent (With callback hell):
```javascript
function m1(){
    let a, b;
    getValueFromFile1(function(value){
        a = value;
        getValueFromFile2(function(value){
            b = value;
            let sum = a + b;
            printSumToFile3(sum, function(){
                console.log('Success');
            })
        })
    })
}
```
For someone like me, accustomed to writing synchronous code, this was pretty unintuitive. It still is.  
Also, the nested callbacks look ugly and introduce [callback hell][callbackhell-com].  
You CAN write the callbacks as separate functions as mentioned on the callbackhell website. But, it makes the code even more unintuitive to write.
```javascript
function m1(){
    getValueFromFile1(m2);              //1st break point
}
function m2(a){
    getValueFromFile2(a, m3);           //2nd break point
}
function m3(a, b){
    let sum = a + b;
    printSumToFile3(sum, m4);           //3rd break point
}
function m4(){console.log('Success')}
```
You'll also have to ensure that appropriate context is passed from the calling function to the callback in this approach. In the approach with callback hell, the context was directly available to the callback function due to the formation of a [closure][closure].  
As the execution goes through a sequence of functions, certain variables and constants will be required to be made available throughout the nested chain of callbacks.  
For example, the value of `a` has to be passed through `getValueFromFile2()` to `m3()` along with `b` so that the `sum` can be calculated.  
So, whenever you're writing asynchronous code, you need to
1. break the code into callbacks whenever asynchronous calls are made
2. ensure that appropriate context (parameters) is passed to the callback and handled by it

Take up any simple project in Node.js and try writing it entirely using callbacks. You'll know that if it's so difficult to read, it's even more difficult to write.

**NOTE:** It's a convention that the first argument in a callback will be an [error object][callback-error-convention-SO] and the last argument will be another callback.  
Read about why the error-first callback standardization was required [here][err-first-standardization].  
Read about the callback-last convention [here][callback-last-SO].

## Welcome Promises
> The Promise object represents the eventual completion (or failure) of an asynchronous operation and its resulting value.  
— MDN web docs

I'm not gonna go into the details of what promises are and how they work since there's a lot of material available on that. Check out the [MDN docs][mdn-docs] for the basic information.  
I simply look at promises as a wrapper around callbacks. A very very sweet syntactic sugar.  
Using promises lets you
1. avoid the dreaded hell of indefinitely nested callbacks (callback hell)
2. transform the hideous and vile pyramid structure of nested callbacks into a linear chain of `.then`-ables
3. write code that is more similar to synchronous code; that is intuitive, readable and more familiar.

The above example with promises will look like:
```javascript
function m1(){
    let a, b;

    return getValueFromFile1();
    .then(function(value){
        a = value;
        return getValueFromFile2();
    })
    .then(function(value){
        b = value;
        let sum = a + b;
        return printSumToFile3(sum);
    })
    .then(function(){
        console.log('Success');
    })
}
```
It is assumed here that the functions `getValueFromFile1()`, `getValueFromFile2()` and `printSumToFile3()` all **return promises**.

If you haven't spent enough time with callbacks, you simply can't fathom and appreciate the awesomeness that promises are. So, I'd suggest spending some time with callbacks, get ~comfortable~ familiar enough with them and then move on to promises. (I don't see how anybody can ever get comfortable with callbacks)  
And keep in mind promise-noobs that the main feature of promises is that it avoids callback-hell. So, do not make the mistake of getting yourself into a [promise-hell][promise-hell]. That'd be ridiculous.  
If you want to learn more about promises, you might wanna read this [medium article][promise-medium].  
If you are interested in understanding how promises might be working under the hood and how it provides a wrapper around callbacks, you might wanna read [this][promise-wicked-detail] and [this][promisejs-org].  
Also, [this Github Gist][point-of-promises] on the point of having promises - a must-read.

[mdn-docs]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
[promise-medium]: https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-promise-27fc71e77261
[promise-wicked-detail]: http://www.mattgreer.org/articles/promises-in-wicked-detail/
[promisejs-org]: https://www.promisejs.org
[promise-hell]: https://medium.com/@pyrolistical/how-to-get-out-of-promise-hell-8c20e0ab0513
[callbackhell-com]: http://callbackhell.com
[callback-error-convention-SO]: https://stackoverflow.com/a/40512067/5968979
[err-first-standardization]: http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/
[callback-last-SO]: https://stackoverflow.com/a/41394746/5968979
[point-of-promises]: https://gist.github.com/domenic/3889970
[closure]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures