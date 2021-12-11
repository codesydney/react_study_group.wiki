# React Study Group Key Takeaways
## October - December 2021

### Section 1 - A Taste of React
* React is component-based. Components are the building blocks of React. Each component renders itself.
* Two ways to write components (Class or Function). Colt said Class is more powerful to use as Function cannot handle State and Lifecycle methods. Functions are for simpler components but Colt also said using Functions with Hooks can be as powerful as using Class but that is for a more advanced topic. I guess Colt wants us to get exposed to using Class first so we will be ready to maintain legacy apps in the future. :smile:
* Colt's simple app below shows how it all connects.

![image](https://user-images.githubusercontent.com/7553347/136850976-9f6e7bf5-3208-4bf5-bcf4-340ed94ab2c5.png)

### Section 2 - Introducing JSX
* JSX is more of like a syntactic sugar. As colt says, just an 'illusion' of an HTML.
* As we know now, JSX is being transpiled by Babel. Screenshot on the left shows JSX translation to React.createElement.
* Standard React structure is there will be one component per file and the 'App' component glues them together. See below.

![image](https://user-images.githubusercontent.com/7553347/136851100-5402eb84-e633-45e9-8264-2e91bf85bdc2.png)
![image](https://user-images.githubusercontent.com/7553347/136851111-c804ba84-ee14-4784-a9ca-7b1e2f80ea08.png)

### Section 3 - Props and More
* Properties (i.e. Props) is used to dynamically pass attributes to the component.
* Colt mentioned that using map is pretty common to traverse through array values `{hobbies.map(h => <li>{h}</li>)}`
* Props are immutable
* `defaultProps` is used as default value placeholder
* Some keywords to note `className` and `htmlFor`
* A number of concepts shown in the last sample code below (e.g. the use of CSS inline and outside, use of constants, etc)

![image](https://user-images.githubusercontent.com/7553347/136851233-a4f7a26d-43d5-44ee-9b22-97ee9cab0d37.png)

### Section 4 - Introducing Create React App
* CRA (Create React App) creates a skeleton / scaffold. Pretty much everything under the hood is prepared for you
* You can either use npx and npm to run CRA
* CRA is built on top of "Webpack", JS utility that does a lot of heavy lifting for you in the background
* Colt talked about conventions (including typical naming conventions)
* Section 4 is scheduled to be concluded on Sunday. I might attempt to build a small React app first as the next section is scheduled for Monday anyway. :blush:

### Section 5 - Pokedex Project
* I think this project showcases React's "Russian Doll" approach in assembling components. See image below.
* Perfect initial project for beginners (minus the use of some advance JS methods/functions :sweat_smile:).
* I like how the props are passed on from parent component to child component. Good examples of usage of props as well.

![image](https://user-images.githubusercontent.com/7553347/136953887-d2db7d8b-3f8c-4739-81e6-a3c152fa8576.png)

### Section 6 - Introducing State
* State is an instance attribute on a component
* State is always a POJO (Plain Old JavaScript Object). It keeps track of key-value pairs
* State keeps track of two things (UI logic and business logic)
* State always has a constructor function
* setState is just “requesting” React to change the state (i.e. asynchonous) as React controls the change of state and every change of state re-renders the component
* State is POJO/Mutable/stores changing component data while Props is POJO/Immutable/stores component configuration
* State as Props - Downward Data Flow – Parent components are more stateful that child components
* In the constructor, we use bind to set the context. Colt recommends to do the binding inside the constructor like what is shown in the code snippet below as there are other ways to do the binding

![image](https://user-images.githubusercontent.com/7553347/137477518-895018be-1704-4a39-ae6b-ae78ed8c11a6.png)

### Section 7 - React State Dice Exercise
As the section title implies, it is more of a short exercise to practice state handling. I guess my key takeaway here is Colt's thought process in solving the problem. His approach is very methodical and incremental. I find that it is always easier to tackle a coding problem when you break them down into separate smaller scope of work. Below is what I noticed from his problem solving steps.
1. Colt started from just making sure some basic displays (eg. h1 header) work from the bottom-most component (e.g. Die.js in this case).
2. Colt then check if props are transferring the face of the die from the calling component to the called component.
4. Colt then prepared a RollDice.js parent component to manage state and pass faces of the die to Die.js.
5. He then set the initial state values of the two die faces.
6. He then added logic (inside RollDice.js) to dynamically change faces.
5. Colt placed a button which will change the state which then triggers re-rendering of components. Stateful parents passing down its state as props is a very common pattern in React.
7. Colt then added click roll() function inside RollDice.js.
9. CSS and animation added. 
<br/>
I guess the message here is to try to break down your problem into smaller incremental and manageable units of work. It will put more control for you to solve the problem one step at a time not to mention that you can always start from the last successful completed mini milestone instead of starting from the very beginning in case something went wrong at a later part.

![rolldice](https://user-images.githubusercontent.com/7553347/137604626-16e70ea6-098a-4122-b8de-0d420d4d4b23.gif)

### Section 8 - React State Patterns
* setState() is asynchronous - risky to assume previous call is finished when you call it.
* If a call to setState() depends on current state, use "callback form"
* "callback form" - passing the current state as a parameter and return an object representing the new state
* Abstracting state update using "functional setState" - describe your state updates as separate functions
* Immutable state updates - make a new copy of the data structure in question using map and use pure functions such as .map, .filter and .reduce and the ...spread operator
* The safest way to update state is to make a copy of it and then call this.setState with the new copy
* Designing state, rules of thumb
> 	- "minimize your state - put as little data in state as possible" <br/>
> 	- "if x changes, it is a state else it is is a prop" <br/>
>       - "if x is already captured by some other valye y in state or props, derive it from there instead"  <br/>
>       - "State should live on the parent" <br/>
* Colt's approach of designing components starts with identifying Props, State and Events which I guess can be challenging at times especially for bigger applications.


### Section 9 - State Exercises
* Colt has done a couple of exercises regarding state, Coin Flipper which I showed above and Color Boxes. In those exercises, Colt has exhibited the same code pattern as follows:
* Using defaultProps
* Using constructor (with method binding)
* Using functional setState (including helper functions) with "callback form" in setState()
* Using "handler" which apparently one of Colt's favourite pattern. event handlers just call another method
* Passing State as Props

### Section 10 - The World of React Events
* Event handlers are attached to HTML elements in React
* React supported events can be found here -> https://reactjs.org/docs/events.html#supported-events
* Without the binding method, you will lose the 'this' context when you pass a function as a handler
* Colt prefers binding within the constructor. This way, you only bind once and it is more performant
* Some use the experimental arrow function/callback (i.e. 'public class fields syntax)
* Passing functions to child components as a prop
* Naming convention: action/handleAction (e.g. toggle/handleToggle)
* "key" prop helps React to keep track of changes. Typically, application key is used. It is also noted not to use arrary index as key unless your data will not change. Some handy ready-made keys can be used instead like shortid or uuid.

### Section 11 - Hangman Exercise
* This exercise is a good refresher of the use of props, state, events. I must say that the 'this' keyword is everywhere in the code. I wonder if more modern way of coding React will eliminate the use of the 'this' keyword. :sweat_smile:
* The React Developer Tool Chrome plugin is quite helpful and it already group the display by props, state, etc.
* I must say his JS syntax is a bit advanced for me but at least I can still understand what he is trying to do. :sweat_smile: Still need to brush up my JS skills.
![image](https://user-images.githubusercontent.com/7553347/139658719-c7f131aa-f1ea-49c3-b9e4-0a7e66807958.png)

### Section 12 - Lights Out Game
* Just another practice work involving props, state, events.
* I think significant part of the lesson is really around developing the logic of the game but the React side of things remains the same as what we learned previously.
![lightsout](https://user-images.githubusercontent.com/7553347/139842541-a1353a9d-8e41-4b89-9bc0-8fe3f102121d.gif)

### Section 13 - Forms in React
* Controlled Components - Capturing form field contents on the fly (while fields are populated). In typical form implementation, only when clicking the 'submit' button that data on the fields are captured. 
* Using 'computed property names' can help reduce duplications of onChange handles. 
* Colt has also shown the technique of passing data up to a parent component.

### Section 14 - Forms Exercise
* As the section name implies, it is pretty much an exercise using the concepts learned from the previous section. You can see the use of recently learned concepts like controlled components, computed property names and passing data up to a parent component.
* Below is the actual code from Colt for NewFormBox.js

```
import React, { Component } from "react";
import uuid from "uuid/v4";

class NewBoxForm extends Component {
  constructor(props) {
    super(props);
    this.state = { height: "", width: "", color: "" };
    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }
  handleChange(evt) {
    this.setState({
      [evt.target.name]: evt.target.value
    });
  }
  handleSubmit(evt) {
    evt.preventDefault();
    const newBox = { ...this.state, id: uuid() };
    this.props.createBox(newBox);
    this.setState({
      height: "",
      width: "",
      color: ""
    });
  }
  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <div>
          <label htmlFor='height'>Height</label>
          <input
            type='text'
            name='height'
            value={this.state.height}
            onChange={this.handleChange}
            id='height'
          />
        </div>
        <div>
          <label htmlFor='width'>Width</label>
          <input
            type='text'
            name='width'
            value={this.state.width}
            onChange={this.handleChange}
            id='width'
          />
        </div>
        <div>
          <label htmlFor='color'>Color</label>
          <input
            type='text'
            name='color'
            value={this.state.color}
            onChange={this.handleChange}
            id='color'
          />
        </div>
        <button>Add New Box!</button>
      </form>
    );
  }
}
export default NewBoxForm;
```

### [Detour] Taken from Pluralsight Course c/o Samer Buna
* Hello Guys, I made a quick detour from Colt's lesson today and used one of Pluralsight's course at work instead. Just to get a heads up of what to expect when using the modern way of doing React.
Below lesson is quite interesting. The author compared normal HTML rendering vs React's rendering. He mentioned that even though it involves more work to render in React using JS objects, it is a lot more efficient in rendering elements. Notice in the screenshot below how the HTML rendering refreshes the entire div compared to React which just refreshes the timestamp (i.e. pre) element. React computes the difference between the previous virtual DOM and just renders the affected element in the actual DOM which I believe is highly efficient and a cornerstone in developing single page applications.
![VDOM](https://user-images.githubusercontent.com/7553347/141658745-4de5cf71-5d56-49fa-b063-c5ef66ba3bd4.gif)

* I must say the new method seems to be way much easier to absorb. :blush: It is also ended up as much more readable. See below.
![fx](https://user-images.githubusercontent.com/7553347/141658774-c17a5e19-0296-4e89-825e-ce6a47ad9b28.gif)

* Morning guys, Another quick break from Colt's lessons. Got the below common JS constructs used in React from the other lesson.
`
1. Const <br/>
const numbers = [2, 4, 6];<br/>

2. Arrow function <br/>
const Y = () => {}<br/>
const square1 = (a) => {<br/>
  return a * a<br/>
};<br/>
[1,2,3,4].map(a => a * a)<br/>

3. Object literals<br/>
const obj = {<br/>
   p1: 10,<br/>
   p2: 20,<br/>
   f1() {},<br/>
   f2(): () => {},<br/>
   [mystery]: 42<br/>
};<br/>

4. Destructuring and Rest/Spread<br/>
const circleArea = ({radius})  => <br/>
   (PI * radius * radius).toFixed(2);<br/>
const [first, ...restOfItems] = [10, 20, 30, 40]<br/>
const [counter, setCounter] = useState(0);  <br/>

5. Template strings - using backtick characters<br/>
const html = `<br/>
    <div><br/>
	${Math.random()}<br/>
    </div><br/>
`;<br/>

6. Promise and Async/Await<br/>
const fetchData = async () => {<br/>
  const resp = await fetch (https://api.github.com');<br/>
  const data = await rep json();<br/>
  console.log (data)<br/>
};<br/>
`<br/>

### Section 17 - React Lifecycle Methods
Morning guys, It appears these lifecycle methods are powerful tools to have more control of your React project. The below diagram has the respective link to the official documentation of each method. I can just imagine its usefulness when your application becomes too complex. I think you can build a React app without explicitly using them but it appears you will have more granular control of the app if you use them. :blush:
https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/
![image](https://user-images.githubusercontent.com/7553347/143117727-965b6713-c184-4f7e-a0bf-2339b34f589e.png)

### Section 32 - Introducing React Hooks
I must say it is a lot cleaner than using Classes/Constructors/This.
![image](https://user-images.githubusercontent.com/7553347/145653084-c23c3c1d-13ae-45dc-b95f-dae9f0fab32b.png)
It appears the real benefit of using hooks is code reusability (i.e. stateful logic can be shared between components) as shown in the example below where toggling a state is written in a separate component and can be imported and used in any component of the app.
![image](https://user-images.githubusercontent.com/7553347/145653094-99e87c29-3e27-4404-a71a-71ec1eef9452.png)
Another example of custom hook which can be quite handy when dealing with forms as forms normally follow the usual steps below when handling form fields.
1. Initial set state 
2. Handle change
3. Pass in the handle change
4. Assign the value
5. Reset the value
![image](https://user-images.githubusercontent.com/7553347/145674980-ea768e76-c75e-4297-bb63-fa1bc42cc6f5.png)
![image](https://user-images.githubusercontent.com/7553347/145674981-63765dc0-d500-4522-93e1-6392b82f751b.png)
<br/>
React lifecycle methods only works in class-based components so we use useEffect (combined componentDidMount, componentDidUpdate and componentWillUnmount) when using hooks, useEffect runs after every render.
![image](https://user-images.githubusercontent.com/7553347/145675021-bba1158e-6187-41a2-9073-2dea6e4eb8b6.png)