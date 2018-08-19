# Redux
#programming/redux

- Webpack config (common dependencies)
- Redux

* Used to manage the state of our data
* Attempts to make state mutations predictable
* Three principles:
    1. Single source of truth - The state of your whole application is stored in an object tree with a single store.
    2. State is read-only - The only way to change the state is to emit an action, an object describing what happened.
    3. Changes are made with pure functions - To specify how the state tree is transformed by actions you write pure reducers
* State is changed with actions
* Reducers tie state and actions together

* Example state:
```javascript
// State
{
  todos: [{
    text: 'Eat food',
    completed: true
  }, {
    text: 'Exercise',
    completed: false
  }],
  visibilityFilter: 'SHOW_COMPLETED'
}

// Action
{ type: 'ADD_TODO', text: 'Go to swimming pool' }
{ type: 'TOGGLE_TODO', index: 1 }
{ type: 'SET_VISIBILITY_FILTER', filter: 'SHOW_ALL' }

// Reducer
// The purpose of the reducer is to act on a list of actions and return a changed state (sub-state) if the action passed into the function matches it's list of actionable actions
function visibilityFilter(state = 'SHOW_ALL', action) {
  if (action.type === 'SET_VISIBILITY_FILTER') {
    return action.filter
  } else {
    return state
  }
}
​
function todos(state = [], action) {
  switch (action.type) {
    case 'ADD_TODO':
      return state.concat([{ text: action.text, completed: false }])
    case 'TOGGLE_TODO':
      return state.map(
        (todo, index) =>
          action.index === index
            ? { text: todo.text, completed: !todo.completed }
            : todo
      )
    default:
      return state
  }
}

// Root reducer.
// When an action is sent to this function each sub-reducer will be called with that action and the return values from the sub-reducers will form the new state
function todoApp(state = {}, action) {
  return {
    todos: todos(state.todos, action),
    visibilityFilter: visibilityFilter(state.visibilityFilter, action)
  }
}
```

* The structure of an action is user defined.  Flux Standard Action defines recommendations on how actions could be constructed.
* Action creators are functions that create actions. Example:
```javascript
function addTodo(text) {
  return {
    type: ADD_TODO,
    text
  }
}
```
* To dispatch those actions we specifically init the dispatch: `dispatch(addTodo(text))` or create a bound action creator: `const boundAddTodo = text => dispatch(addTodo(text))`
* Pure functions - return value depends soley on the input of the argument.  All work done within the function is only concerned with the input into the function.  Have no observable side effects (e.g., a database call). Don't modify the values passed into them.
* Impure functions - the opposite of pure functions.
* If the reducer recieves a state of 'undefined' then it should return what it considers to be the initial state of the application.

* Redux provides a combined reducer that takes the places of a root reducer
```javascript
const { combineReducers } = Redux;
const todoApp = combinedReducers({
  todos,
  visibilityFilter
});

const combineReducers = (reducers) => {
  return (state = {}, action) => {
    return Object.keys(reducers).reduce(
      (nextState, key) => {
        nextState[key] = reducers[key](
          state[key],
          action
        );
        return nextState;
      },
      {}
    );
  };
};
```