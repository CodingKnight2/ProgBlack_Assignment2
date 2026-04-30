
---
## What is react? 
![React logo](https://reactnative.dev/img/header_logo.svg)

React is a javascript library that allows you to create components of a webpage that are reusable and can be interactable. It is used widely in web development since it allows user interfaces to be much more modular and interactable.  
It is an industry standard for web-app development and one of the most widely used in its field.
### Alternatives to react 
#### Vue.js
vue is considered somewhat easier to learn than react since its reportedly 'cleaner' and is said to have very good documentation but is less widely used in the job markets. It can also be faster making it ideal for small-medium sized apps whereas react is generally used for larger scale projects
#### Angular
Angular is a full framework rather than a UI library and that uses typescript by default is much stricter than react making it ideal for very large projects since a well defined structure makes for very maintable and understandable code.
#### Svelte
Svelte has much more mixed reactions when it is compared to react in terms of viability. It seems to be more personal preference although some users report that svelte is less complex and closer to the classic JS/CS/HTML method and as such easier to learn or transition to
<details>

<summary>Here are the discussions I looked at for these alternatives (reddit posts and blogs)</summary>

[vue 1](https://www.reddit.com/r/reactjs/comments/10u17c7/what_does_react_do_better_than_vue_innately/)  
[vue 2](https://alokai.com/blog/vue-vs-react)  
[angular](https://www.reddit.com/r/angular/comments/1m89c8j/react_vs_angular_what_are_the_key_differences_and/)  
[angular 2](https://www.coursera.org/articles/angular-vs-react)  
[svelte](https://www.reddit.com/r/reactjs/comments/10u17c7/what_does_react_do_better_than_vue_innately/)  
[all alternatives](https://www.reddit.com/r/javascript/comments/104zeum/askjs_react_vs_angular_vs_vue_vs_svelte/)  
</details>

---
## Requirements
- This guide will require **knowledge of javascript** since it is a javascript library so at least basic javascript knowledge will be required to understand this guide
- React also interacts with webpages using an extension of javascript called jsx (javascript XML) which carries a very **similar syntax to HTML** so understanding of that will be recommended. 
- It is not necessary but is recommended you have at least a basic understanding of **css** as well since it adds a lot of **styling** opportunities to your jsx (HTML style) code
<details>
<summary>resources to learn these requirements</summary>

If you want more in-depth knowledge into each of the languages longer videos are available online. There are also many alternate tutorials available for free online. 
Also note: There will be overlap between all the tutorials given how interconnected they are when making web applications.

|Language | Video tutorial | written tutorial/docs |
|---|---|---|
| javascript | https://www.youtube.com/watch?v=W6NZfCO5SIk https://www.youtube.com/watch?v=m55PTVUrlnA| https://www.w3schools.com/js/ |
| HTML | https://www.youtube.com/watch?v=qz0aGYrrlhU | https://www.w3schools.com/html/ |
| CSS | https://www.youtube.com/watch?v=wRNinF7YQqQ | https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics |

Here also are some projects to try out!
https://www.100jsprojects.com/projects

</details>




---
## Learning react!
React can be an incredibly versatile library for frontend development but can also be daunting for newcomers. This is a basic guide to break down the main parts however further reading is needed to properly learn it.

The main tools that it consists of are **components, hooks** and **xml**. 

I would highly recommend watching or doing tutorials to learn exactly how the hooks and components interact as it can be quite confusing.

<details>
<summary>A few resources to help you out</summary>

- [This guide](https://react.dev/learn/thinking-in-react) gives a good look into the basics with code snippets to help you understand
- [This video](https://www.youtube.com/watch?v=OA5JAmTcTz4) Is a great 20 mins introduction into react
<a href="http://www.youtube.com/watch?feature=player_embedded&v=OA5JAmTcTz4
" target="_blank"><img src="http://img.youtube.com/vi/OA5JAmTcTz4/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

- [This video](https://www.youtube.com/watch?v=CgkZ7MvWUAA) is quite long but well worth it to see a lot of core concepts in use and helps you avoid a lot of common pitfalls  
<a href="http://www.youtube.com/watch?feature=player_embedded&v=CgkZ7MvWUAA
" target="_blank"><img src="http://img.youtube.com/vi/CgkZ7MvWUAA/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>
- If you are really stuck then [stack overflow](https://stackoverflow.com/questions) may already have your question asked by someone else and there is also the [subreddit](https://www.reddit.com/r/reactjs/) where you can post questions 
- Keep in mind the [react docs](https://react.dev/) are also available for checking APIs and methods
- [This video](https://www.youtube.com/watch?v=QhSXNY8sy_0) explains the typically architecture you are likely to see within a react project, organising you code!<a href="http://www.youtube.com/watch?feature=player_embedded&v=QhSXNY8sy_0
" target="_blank"><img src="http://img.youtube.com/vi/QhSXNY8sy_0/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>


</details>


### Components
Typically when using react, the webpage is broken into components, smaller parts of the page that can be reused later on easier and are organised. In most projects you will find a `.../src/components/` folder with many `.tsx` and `.test.tsx` files and a main `index.tsx` page building up the parts of a web-app. 

### Hooks
*What is a hook?*
A hook is a special function that lets you use state features and other react capabilities within components without class syntax

A few of the most common hooks in my experience are:
<ul>
    <li>useEffect </li>
    <li>useState </li>
    <li>useCallback </li>
    <li>useRef </li>
    <li>useMemo </li>
</ul>
However all the hooks serve a unique purpose and it is recommended to become familiar with most.  

You can also **define your own hooks** in javascript 
Another important concept to learn is props vs states

[Need help with hooks?](https://www.youtube.com/watch?v=xfKYYRE6-TQ&t=2s) This video has all the react hooks in detail for future reference with some have up to 10 mins dedicated to them

### XML
 Without react you would have a html file with javascript referenced but instead react interacts with the DOM through snippets in javascript XML which shares a similar syntax to html with lots of ```< >``` enclosing components and elements however the javascript can easily be referenced again using ```{ }```.  
[Still confused on javascript xml?](https://www.w3schools.com/xml/xml_whatis.asp)

---
## Is it worth learning?
While it is a very useful library and dominant in the workforce, it is not unique and has many competitors like angular, svelte and vue therefore before you start learning I recommend you find a project that interests you and learn the relevant front-end library after deciding on the project or job. If you are unsure which library to choose react is a library thats certain to be useful for a large number of front end projects.