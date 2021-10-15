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
