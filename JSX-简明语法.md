# 简明语法

参考：

[Vue 3 Babel JSX 插件](https://github.com/vuejs/jsx-next/blob/dev/packages/babel-plugin-jsx/README-zh_CN.md)

[Vue3 JSX 使用指南](https://mp.weixin.qq.com/s/SNC5pq89No9036An1Im0uw)

[JSX 简介](https://zh-hans.reactjs.org/docs/introducing-jsx.html)

## 嵌入表达式

使用大括号包裹，支持任何有效的 [JavaScript 表达式](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators#Expressions)，比如：`2 + 2`，`user.firstName`，`formatName(user)`。

```
const name = 'Vue DevUI'
const element = <h1>Hello, { name }</h1>
```

## 条件渲染

jsx本身也是一个条件表达式。

### 使用 if/else

```
const element = (name) => {
  if (name) {
    return <h1>Hello, { name }</h1>
  } else {
    return <h1>Hello, Stranger</h1>
  }
}
```

### 使用三目运算符

```
const element = icon ? <span class="icon"></span> : null;
```

## 列表渲染

```
const data = [{
  id: 1,
  title: '通用'
}, {
  id: 2,
  title: '导航'
}]

const element = data.map(item => {
  return <div>{ item.title }</div>
})
```

## 标签属性

```
const href = 'https://devui.design'

const element = <a href={href}></a>
```

### 类名 class

```
const element = <div className={`devui-accordion-item-title ${ disabled ? 'disabled' : '' }`}></div>
```

还可以使用数组：

```
const element = <div className={['devui-accordion-item-title', disabled && 'disabled' }`]}></div>
```

### 样式 style

```
const width = '100px'

const element = <button style={{ width: width, fontSize: '16px' }}></button>
```

注意：
- class -> className
- tabindex -> tabIndex

# 插槽

如果是具名插槽，则将`default`改成具名插槽的名称，比如`myslot`，则使用`ctx.slots.myslot?.()`。

button.tsx：

```
import { defineComponent } from 'vue'
import './button.scss';

type IButtonType = 'button' | 'submit' | 'reset';

export default defineComponent({
  name: 'd-button', // 组件名
  props: { // 输入/输出
    type: {
      type: String as () => IButtonType,
      default: 'button'
    },
    btnClick: {
      type: Function as unknown as () => ((event: MouseEvent) => void)
    }
  },
  setup(props, ctx) { // 逻辑
    const { type, btnClick } = props;

    return {
      type, btnClick
    }
  },
  render() { // 模板
    const { type, btnClick } = this

    return <button
      type={type}
      onClick={btnClick}
    >{ this.$slots.default?.() }</button>
  }
})
```

如果只写`setup`，则插槽从`ctx`获取，并且不需要再加`$`前缀。

```
import { defineComponent } from 'vue'
import './button.scss';

type IButtonType = 'button' | 'submit' | 'reset';

export default defineComponent({
  name: 'd-button', // 组件名
  props: { // 输入/输出
    type: {
      type: String as () => IButtonType,
      default: 'button'
    },
    btnClick: {
      type: Function as unknown as () => ((event: MouseEvent) => void)
    }
  },
  setup(props, ctx) { // 逻辑
    const { type, btnClick } = props;

    return () => {
      return <button
        type={type}
        onClick={btnClick}
      >{ ctx.slots.default?.() }</button>
    }
  },
})
```
