# useStyle
the easy way to write style
```jsx
import React from 'react'
import { useStyle } from 'style-hook'
export default function () {
  const s = useStyle `
    .red { color: red }
    .blue { color: blue }
  `
  return (
    <div className={s}>
      <div className="red">red</div>
      <div className="blue">blue</div>
    </div>
  )
}
```

# useModuleStyle
another way to write style if you worry the child className is contaminated by global style.

This way is recommend to write a ui library.
```jsx
import React from 'react'
import { useModuleStyle } from 'style-hook'
export default function () {
  const s = useModuleStyle `
    .red { color: red }
    .blue { color: blue }
  `
  return (
    <div>
      <div className={s.red}>red</div>
      <div className={s.blue}>blue</div>
    </div>
  )
}
```
also, you can hack useStyle to be a module style
```jsx
import React from 'react'
import { useStyle } from 'style-hook'
export default function () {
  const s = {
    red: useStyle `color: red`,
    blue: useStyle `color: blue`,
  }
  return (
    <div>
      <div className={s.red}>red</div>
      <div className={s.blue}>blue</div>
    </div>
  )
}
```

# useGlobalStyle
it's very useful when you want different bg in the spa.
```jsx
import React from 'react'
import { useGlobalStyle } from 'style-hook'
export default function () {
  useGlobalStyle `
    body { background: #f8f8f8 }
  `
  return <div>when I mount, the bg of page will be gray.</div>
}
```

# createModuleStyle
a way to write static css.
```jsx
import React from 'react'
import { createModuleStyle } from 'style-hook'
export default function () {
  return (
    <div>
      <div className={styles.red}>red</div>
      <div className={styles.blue}>blue</div>
    </div>
  )
}
const styles = createModuleStyle `
  .a { color: red; }
  .b { color: blue; }
`
```

# css
a api to filter empty value (null undefined false) and reuse css code
```js
css `${null && 'color: red'}` // it's '' not 'null'
css `${true && 'color: red'}` // 'color: red'

const flexCenter = css `
  display: flex;
  justify-content: center;
  align-items: center;
`
function Component1 {
  useStyle `
    color: red;
    ${flexCenter}
  `
}
function Component2 {
  useStyle `
    color: blue;
    ${flexCenter}
  `
}
```

in addition, it have Highlight and IntelliSense with [vscode extension](https://marketplace.visualstudio.com/items?itemName=coppy.style-hook) and can be detection by [babel-plugin-style-hook](https://github.com/style-hook/babel-plugin-style-hook) between use it and without it.

