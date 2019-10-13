welcome to style-hook wiki!

- [get started](#get-started)
  * [install](#install)
  * [a simple example](#a-simple-example)

# get started
## install
use npm
```bash
npm i -S style-hook
```
or use yarn
```bash
yarn add style-hook
```

## a simple example### # # 
say hello world to style-hook
``` jsx
import React from 'react'
import { useStyle } from 'style-hook'
export default function() {
  const s = useStyle `
    font-size: 30px;
    margin: 20px;
    color: red;
  `
  return <div className={s}>hello world</div>
}
```