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
```
 function bubbleSort(array) {
      var length = array.length;
        for (var i = length-1; i >= 0; i--) {
          for(var j = 1; j <= i; j++) {
            if(array[j-1] > array[j]) {
              var temp = array[j-1];
              array[j-1] = array[j];
              array[j] = temp;
            }
          }
        }
        return array;
      }
   bubbleSort([8,11,2,1,45]);   
```
- min/max of numbers array using sort
```
function sort(array) {
    array.sort(function(a, b){return a-b});
    console.log(array);
    }

sort([1, 30, 8, 21]);
```
- swap two numbers
```
function swap(a,b) {
  var temp=a;
  a=b;
  b=temp;
  console.log(a,b);
}
swap(1,20);
```
- swap two numbers without using third variable
```
function swap(a,b) {
  a = a + b
  b = a - b
  a = a - b
  console.log(a,b);
}
swap(1,25);
```
- string to integer conversion
```
function toInt(a) {
  a.parseInt;
  console.log(a);
}
toInt("80");

```
- string reversal
```
function reverse(str) {
  var revstr=str.split("").reverse().join("");
  console.log(revstr)
}
reverse('hello');


function reverse1(str) {
var reversed="";
for (var i=str.length-1; i>=0; i--){
 reversed=reversed+str[i];
}
console.log(reversed);
}
reverse1("hello");
```
- string reversal in place
```
function reverse2(str) {
var reversed=[];
for (var i=str.length-1; i>=0; i--){
 reversed.push(str[i]);
}
console.log(reversed);
}
reverse2("hello");
```

- check if string is a palindrome
```
function palyndrome(word) {

  var isPalyndrome=word.split("").reverse().join("");
  if(isPalyndrome==word) {
    console.log("jeste palindrom");
  }
  else{console.log("nije")}

}
palyndrome("rotomotor");
```
- check if string is an anagram
```
function anagram(a,b) {
  c=a.split("").sort().join("");
  d=b.split("").sort().join("");
  
  if (c == d) {
    console.log("jeste");
  }
  else
  {console.log("nije");}
}
anagram("aca","caa");
```
- binary search
```
function decimal(bin) {
let decimal = parseInt(bin, 2); 
console.log(decimal);
}
decimal(1011001);


function binar(dec) {
let binaryNum = dec.toString(2);; 
console.log(binaryNum);
}
binar(5);
```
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
```
function algo(a,b) {
  var c=a%b;
  if (a%b>0) {
    a=b;
    b=c;
    algo(a,b);
  }
 else if (a%b===0) {
    console.log(b);
  }
}
algo(54,45);
```
- Fibonacci numbers
```
function Fibonacci(number) {
        if (number <= 1) {
          return number;
        }
      return Fibonacci(number-2) + Fibonacci(number-1);
      }
    Fibonacci(10)  
```
- Sta je to algorithm complexity?

Danas se reč algoritam često vezuje za pojam računarstva, mada uopšteno algoritam možemo smatrati kao uputstvo kako rešiti neki zadatak ili problem. Algoritmi se mogu porediti po svojoj efikasnosti, brzini ili kompleksnosti. Da bi se od više mogućih algoritama odredio najbolji obično je potrebno oceniti dve veličine:
Vremenska složenost - količina potrošenog vremena procesora
Prostorna složenost - količina zauzete memorije






