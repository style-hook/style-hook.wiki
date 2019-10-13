I create this library, because I think the css in js with hook is more powerful.

## why CSS in JS ?
Writting CSS in JS is easy to set any css properties, event Pseudo-element properties (like :hover).

It is more react! Because in react, all is js.

We don't create extra css grammars. With js grammars, we can write the dynamic css but need't extra learnning.

## why hook ?
In fact, I use styled-components before write this library.

styled-components is very powerful and I very love it. But when I use it, I found some problems. They are not bugs, but very tedious:
1. need many modifies to change a component to a styled component
if I write my component like this
```jsx
function MyComponent() {
  return (
    <div>
      <div>...</div>
      <div>...</div>
      <div>...</div>
    </div>
  )
}
```
But one day I want to add style to this component.
I need to add many base code, and then change the name MyComponent to StyledMyComponent where use it.
```jsx
function MyComponent(props) {
  return (
    <div className={props}>
      <div>...</div>
      <div>...</div>
      <div>...</div>
    </div>
  )
}
const StyledMyComponent = styled(MyComponent) `
  // ... some styles
`
```
2. need to rename twice when want to rename the styled component
Follow the example above, I want rename MyComponent to HisComponent,
it need to modify two place, one is MyComponent, the other is StyledMyComponent

3. must write a callback to write styled-component style props
I think `color: ${props.color};` is more anschauunger and mini than `color: ${props => props.color};`

4. need write more type in typescript
when you use typescript in problem3, you should write many typing codes split from the origin component props.

one day, I use react hook, and I found use style in hook, the tedious will disappear, but styled-components don't export the hooks api.

this library is very similarity to styled-components, you can think it's styled-component hook version.
