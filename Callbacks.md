I remember the first time I came across JavaScript's asynchronicity.  
I was making a very simple form that takes some parameters from the user, does some database queries, and displays the result.  
I had never worked with JavaScript before; except for writing basic field validations in HTML forms.  
And being my sweet summer-child self, I was so ignorant of the existence of asynchronicity that it took me 3 days of self-doubt to finally realize that I was not insane. That it was the characteristic of JavaScript to not wait for the results of blocking operations like database calls.  
And that there was nothing wrong with my code. *Except that there was.*

So, I googled it and found this great [StackOverflow answer][stack-overflow-asynchronous].  
However, the answer is too long and my ignorant self only wanted a quick-fix.  
So, I scrolled down and saw something about `async/await` and it looked neat. So, I applied it to my *semi-synchronous-semi-callback-based* code.  
Obviously, that didn't work and I ended up using `setTimeout()` instead.  
From that day on, I started dreading JavaScript.  
And yet, the daredevil me went ahead and got myself a job in a company with Node.js based tech-stack.  
Only after joining did I actually learn how to write asynchronous code. Thanks to my team!  
Until then, I just kept abusing `setTimeout()` to get synchronous behavior; even in my interview coding test.

The problem with that approach is, however, that you can't predict how long an asynchronous operation will take.
What if I use a timeout of 100ms and that usually works fine.  
But, sometimes if my internet is really slow, some network request could take over 500ms.  
In that case, my code will only wait for 100ms and then move ahead with execution without fetching the result of network operation. My *synchronicity hack* fails.  

The more serious problem is, however, is if I've set a timeout of 100ms. But, most of the times the function call completes in 20ms.  
Then, the remaining 80ms will be spent in doing nothing - wasted in idling.  
This is worse than a synchronous program as the synchronous program will block the execution for 20ms. But as soon as the blocking function returns, the program will proceed with its execution.  
That's a complete 180° from the very purpose of asynchronicity that Node.js is built for.

Surely, there has to be a better way, right?

### Welcome callbacks
The idea behind callbacks is that the result of an asynchronous function is not immediately available in the next line to the method call.  
So instead, we bundle the next lines of code in a separate function (that we call the callback function by convention) and pass it as an argument to the async function. (That's right! You can pass entire functions as arguments to other functions in JavaScript. They're called [higher-order functions][higher-order-functions].)  
The asynchronous function is then supposed to call the callback function once the result is ready.  
Synchronous example:
```javascript
let count = getCountFromDatabase();
console.log(count)
```
Callback based equivalent:
```javascript
function printCount(count){                //This will be our callback function
    console.log(count)
}

getCountFromDatabase(printCount);          //We will pass our callback as an argument
                                           //to the asynchronous function
---
function getCountFromDatabase(callback){   //The asynchronous function is supposed to take
                                           //the callback function from the input
    //database calls
    callback(count)                        //and call it once the result is obtained
}
```

Instead of defining a separate function, people often create an [anonymous function][anonymous-function] and pass it directly to the asynchronous function while calling it.
```javascript
getCountFromDatabase(function(count){      //This is the same printCount() function
    console.log(count);                    //except that is not defined separately
})                                         //It is defined anonymously and passed
                                           //directly to the asynchronous function
```

However, some might recommend avoiding usage of anonymous functions for callbacks as it quickly leads to [callback hell][callback-hell-SO].

[stack-overflow-asynchronous]: https://stackoverflow.com/a/14220323/5968979
[callback-hell-SO]: https://stackoverflow.com/a/25098230/5968979
[higher-order-functions]: https://hackernoon.com/effective-functional-javascript-first-class-and-higher-order-functions-713fde8df50a
[anonymous-function]: http://helephant.com/2008/08/23/javascript-anonymous-functions/