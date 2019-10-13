we don't create extra css grammars except nested

the style code 
```scss
.wrapper {
  :hover {
    color: blue;
  }
  .a {
    font-size: 25px;
  }
  .b {
    font-size: 15px;
  }
  &.self {
    margin: 10px;
  }
  .parent & {
    padding: 10px;
  }
  @media screen and (max-width: 576px) {
    color: red;
  }
}
```
will be compile to 
```css
.wrapper:hover { color: blue; }
.wrapper .a { font-size: 25px; }
.wrapper .b { font-size: 15px; }
.wrapper.self { margin: 10px; }
.parent .wrapper { padding: 10px; }
@media screen and (max-width: 576px) {
  .wrapper { color: red; }
}
```
