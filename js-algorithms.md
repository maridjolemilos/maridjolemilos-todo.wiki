- min/max of two numbers
```
function min(a, b){
  if(a<b){         //za max samo promeniti < u >
    console.log(a)
  } else {
    console.log(b)
  }
}

min(2,1) 
```
- is positive/negative number
```
function isPositive(n){
  if(n>0){   
    return 'positive'
  } return 'negative'
}

isPositive(-1)
```
- sum of numbers array
```
function sum(arr){
  var s = 0;
  for (var i = 0; i<arr.length; i++){
    s += arr[i]
  }
  return s
}

sum([1,2,3,4,5])
```
- min/max of numbers array
```
function minOfArray(arr){
  var s = arr[0]
  for (var i = 0; i<arr.length; i++){
    if (s > arr[i]){
      s = arr[i]
    }
  }
  return s
}

minOfArray([3,2,5,8])
```
- bubble sort
- min/max of numbers array using sort
- swap two numbers
- swap two numbers without using third variable
- string to integer conversion
- string reversal
- string reversal in place
- check if string is a palindrome
- check if string is an anagram
- binary search
- word counter (count number of words in a file)
- fizz-buzz
```
function fizzBuzz(){
  var num = 0;
  for(var i = 0; i<=100; i++){
    if(i%3 === 0){
      num = 'Fizz'
    } else if (i%5 === 0){
        num = 'Buzz'
      } else {
        num = i;
      }
      console.log(num)
    }
}

fizzBuzz()
```
- custom implementation of linked list
- custom implementation of stack
- linked list vs array
- Euclidean algorithm
- Fibonacci numbers
- Sta je to algorithm complexity?





