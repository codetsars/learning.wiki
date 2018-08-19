# React

```javascript
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```

## JSX

* JSX produces React "elements".
* Instead of artificially separating technologies by putting markup and logic in separate files, React separates concerns with loosely coupled units called “components” that contain both. 

```javascript
const element = (
  <h1 className="greeting">
    Hello, world!
  </h1>
);

const element = {
  type: 'h1',
  props: {
    className: 'greeting',
    children: 'Hello, world!'
  }
};
```

## Rendering Elements
## Components and Props

* Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called “props”) and return React elements describing what should appear on the screen.

```javascript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

* This function is a valid React component because it accepts a single “props” (which stands for properties) object argument with data and returns a React element. We call such components “functional” because they are literally JavaScript functions.

* ES6 definition
```javascript
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

### Rendering a Component

* User-defined component

```javascript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

const element = <Welcome name="Sara" />;
ReactDOM.render(
  element,
  document.getElementById('root')
);
```
* Always start component names with a capital letter.

### Composing Components
* Components can refer to other components in their output.

```javascript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

function App() {
  return (
    <div>
      <Welcome name="Sara" />
      <Welcome name="Cahal" />
      <Welcome name="Edite" />
    </div>
  );
}

ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```
* Props are Read-Only
* All React components must act like pure functions with respect to their props.

## State and Lifecycle

* We want to set up a timer whenever the Clock is rendered to the DOM for the first time. This is called “mounting” in React.
* We also want to clear that timer whenever the DOM produced by the Clock is removed. This is called “unmounting” in React.

### Using State Correctly

* Do Not Modify State Directly

```javascript
// Wrong
this.state.comment = 'Hello';
// Correct
this.setState({comment: 'Hello'});
```

* State Updates May Be Asynchronous
* State Updates are Merged
* The Data Flows Down

## Handling Events

* React events are named using camelCase, rather than lowercase.
* With JSX you pass a function as the event handler, rather than a string.

```javascript
<button onclick="activateLasers()">
  Activate Lasers
</button>

<button onClick={activateLasers}>
  Activate Lasers
</button>
```

## Conditional Rendering

* Conditional rendering in React works the same way conditions work in JavaScript.

```javascript
function Greeting(props) {
  const isLoggedIn = props.isLoggedIn;
  if (isLoggedIn) {
    return <UserGreeting />;
  }
  return <GuestGreeting />;
}

ReactDOM.render(
  // Try changing to isLoggedIn={true}:
  <Greeting isLoggedIn={false} />,
  document.getElementById('root')
);
```

* Element variables: You can use variables to store elements. This can help you conditionally render a part of the component while the rest of the output doesn’t change.
* Preventing Component from Rendering: In rare cases you might want a component to hide itself even though it was rendered by another component. To do this return null instead of its render output.

## Lists and Keys

* Given the code below, we use the map() function to take an array of numbers and double their values. We assign the new array returned by map() to the variable doubled and log it:

```javascript
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map((number) => number * 2);
console.log(doubled);
```

### Keys

* Keys help React identify which items have changed, are added, or are removed. Keys should be given to the elements inside the array to give the elements a stable identity:

## Forms



## Container Components
A container does data fetching and then renders its corresponding sub-component. That’s it.