## can I add a global style
yes, you can use the [`useGlobalStyle`](https://github.com/style-hook/style-hook/wiki/api#useglobalstyle) api,
and it's very useful when you want different bg in the spa.
```

## can I write my code like cssModule?
you can use [`useModuleStyle`](https://github.com/style-hook/style-hook/wiki/api#usemodulestyle) api
```

## can I set css properties from props
yes, the template is dynamic, so you can insert any dynamic style codes.
the code will be lazy compiled when it change and then cache the result, so it's very fast.
``` tsx
function Hello(props) {
  const s = useStyle `
    font-size: ${props.big ? 20 : 15}px;
    color: ${props.color || 'black'};
    ::after {
      content: "${props.text}";
    }
  `
  return <div className={s}>hello world</div>
}
```

## how to add the extra styles elegantly, I don't want to use the `condition ? code : '' `
you can use `&&`, we will filter the falsy value like as null, false, undefined
```js
export default function(props) {
  const s = useStyle `
    ${!!props.transparent && css `
      opacity: 0;
    `}
  `
  return <div className={s}>you can't see me, when the `props.transparent` is `true`</div>
}
```
when `props.transparent` is true, the style will have `opacity: 0`

## how to write media query
```jsx
import {useStyle} from 'style-hook'
export default function(props) {
  const className = useStyle `
    @media screen and (max-width: 576px) {
      color: red;
    }
  `
  return <div className={className}>will be red in the phone</div>
}
```

## what's rpx?
rpx is a unit for webapp.

2rpx = 1px in iphone6, it like your UI size (750 * 1334).

if you use rpx instand of px to write your webapp and it look OK in iphone6,
then it well look the same in any phone screen except the height.

[reference](https://developers.weixin.qq.com/miniprogram/en/dev/framework/view/wxss.html#Dimension%20Unit)
