# Getting started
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
This covers how interface and type are used which can be helpful for securing your code and ensuring correct typing

### Types
Simply put using the `type` keword allows for a new customisable datatype to be created. A perfect example of this would be when we want a limited number of possible options for a variable to take. Takeing our previous erroneous example if we had made a type, status
```
type status = 'Admin'|'Member' // variables of the status type will only take 'Admin' or 'Member'
let UserStatus: status = 'Admin' // if 'admin' were typed here an error would be shown
...
if (status === "Admin") {
    ... // Now runs correctly as status MUST take 'Admin' or 'Member' 
}

```
###
### Compilation into js
