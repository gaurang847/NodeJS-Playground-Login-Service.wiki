In the last post, I mentioned that async/await is a wrapper around promises. Well, more like, async/await is a wrapper around promises **+ generators**.

What are generators?  
Generators were introduced in ES6.  
They are functions that return _generator objects_.  
A generator object is an _iterator_.  
An iterator is anything that implements the _iterator protocol_.

The [iterator protocol][iterator-protocol] says that an object can be called an iterator if it has the `next()` method that is supposed to do a very specific job; get the next value of iteration/sequence. If you're familiar with `Scanner` in Java, it's an Iterator (Although it breaks [Java design priniciples][java-scanner])  
So, a generator object is basically an object that has this next() method  
And generator functions are just functions that return generator objects. If you've ever used [`xrange()`][xrange-range-python] in Python 2, that's literally a generator.  

Read the [Mozilla docs][mozilla-generators] for more information on generators and iterators.  
Also, [this][medium-generators] in-detail post on generators on Medium.

A simple example would be a Fibonacci sequence generator:
```javascript
function* fibonacciGenerator(){
    yield 0;                           //first time next() is called
                                       //it'll return with value=0
    yield 1;                           //second time it'll return with value=1

    let penultimate = 0, ultimate = 1;
    let next = penultimate + ultimate;
    while (true){
        yield next;                    //on subsequent calls
        penultimate = ultimate;
        ultimate = next;
        next = penultimate + ultimate; //it'll return sum of previous 
                                       //2 terms as value
    }
}
---
const fibGen = fibonacciGenerator();
console.log(fibGen.next().value);    //0
console.log(fibGen.next().value);    //1
console.log(fibGen.next().value);    //1
console.log(fibGen.next().value);    //2
```

Notice how
- the same method `fibGen.next()` is called multiple times, without any arguments, and yet it always gives you the next value in the sequence.
- It remembers the state from previous execution.
- It computes the next value on the fly when required. It does not have all the values predefined, say, in an array. Thus, it saves memory.
- On coming across the `yield` keyword, the execution of `fibonacciGenerator` ___pauses___ and the control is transferred back to the program that called `fibonacciGenerator`.
- When the `next()` method is called in the main program, the execution of `fibonacciGenerator` ___resumes___ from where it had been paused

If the same thing would be written again using normal functions, it would look like:
```javascript
function fibonacciGenerator(){
    let penultimate = 0, ultimate = 1;
    let index = 0, value, done = false;

    return {
        next: function(){
            if(index <= 1)
                value = index;
            else{
                value = penultimate + ultimate;
                penultimate = ultimate;
                ultimate = value;
            }
            index++;
            return {value, done};
        }
    }
}

let fibGen = fibonacciGenerator();
console.log(fibGen.next().value);
console.log(fibGen.next().value);
console.log(fibGen.next().value);
console.log(fibGen.next().value);
```

Now, I believe this is a lot more convoluted and unconventional to write. Especially to JS noobs who're unfamiliar with [JavaScript closures][closures].  
But roughly yes, generators are just closures with the `next()` function under the hood.  

## So, how is this connected to async/await?
[This][async-generators-medium] medium post does a great job of explaining just that.  
Read about the basic usage of async/await in the [MDN docs][mdn-await].  

[iterator-protocol]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols
[java-scanner]: https://stackoverflow.com/questions/31153006/why-does-scanner-implement-iteratorstring
[xrange-range-python]: https://www.geeksforgeeks.org/range-vs-xrange-python/
[closures]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
[mozilla-generators]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators
[medium-generators]: https://medium.com/dailyjs/a-simple-guide-to-understanding-javascript-es6-generators-d1c350551950
[mdn-await]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await
[async-generators-medium]: https://medium.com/front-end-hacking/modern-javascript-and-asynchronous-programming-generators-yield-vs-async-await-550275cbe433