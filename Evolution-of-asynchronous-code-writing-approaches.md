## Synchronous code:
```javascript
function m1(){
    let a = getValueFromFile1();        //1st asynchronous call
    let b = getValueFromFile2();        //2nd asynchronous call
    let sum = a + b;
    printSumToFile3(sum);               //3rd asynchronous call
    console.log('Success.');
}
```
## Asynchronous code
### Using callbacks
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
### Using promises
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
### Using Promises + Generators
```javascript
function* m1(){
    let a = yield getValueFromFile1();        //1st asynchronous call
    let b = yield getValueFromFile2();        //2nd asynchronous call
    let sum = a + b;
    yield printSumToFile3(sum);               //3rd asynchronous call
    console.log('Success.');
}

const it = m1();
it.next().value
.then(a => it.next(a).value)
.then(b => it.next(b).value)
.then(() => it.next().value)
```
### Using async/await
```javascript
async function m1(){
    let a = await getValueFromFile1();        //1st asynchronous call
    let b = await getValueFromFile2();        //2nd asynchronous call
    let sum = a + b;
    await printSumToFile3(sum);               //3rd asynchronous call
    console.log('Success.');
}
```