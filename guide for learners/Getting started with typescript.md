## What is typescript?
Typescript is a programming language that builds off javascript but has more well defined datatypes and structures available.
These offer a range of benefits including:
- making code cleaner and more readable
- preventing type errors e.g concatanation with strings vs addition with numbers
- allows type errors to be caught before runtime


## Before you start
As typescript builds off javascript an understanding of javascript or at least the basic syntax will be highly beneficial in understanding the use-case and syntax within typescript. If you want to learn this beforehand here are a few helpful resources:
-[w3schools javascript tutorial](https://www.w3schools.com/js/) 
-for a more visual tutorial there are videos available on youtube such as [this](https://www.youtube.com/watch?v=uh4gG7LbDPQ)

### problem with js
javascript **not strict** with its type declarations. This can cause many errors such as:
```
console.log("10" + 3) // outputs 103 as a string
console.log("10" - 3) // outputs 7 as a number
```
Another example is when you want limited number of possible inputs for a structure e.g:
```
const status = "admin"
...
if (status === "Admin") {
    ... // This will never run since Admin !== admin which is a bug thats hard to find 
}
```

## Introduction to typescipt
Here is a quick video to learn how typescript is used and a brief section reinforcing why it can be helpful instead of javascript
[video](https://www.youtube.com/watch?v=pmrGgYB8VLU)
This covers how interface and type are used which can be helpful for securing your code and ensuring correct typing.

## is it worth learning?
Definitely! Especially if you already know javascript or want to get into web or app development. The amount of structure that types and interfaces can bring to your code cannot be understated and it is used widely for those properties. It has a fairly low barrier to entry but also extremely high capabilities so I'd recommnend it for any app/web development.