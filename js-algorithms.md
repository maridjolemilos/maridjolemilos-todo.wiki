Fizz Buzz
```function fizzBuzz(){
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

fizzBuzz()```