# DevTools CSS Investigation
## Selected Element
For this report I selected the `.primary-button` element, because it has non-trivial styling that is produced by multiple CSS rules including 
- base element rule (button)
- component rule (.primary-button)
- pseudo-classes (:hover, :active, :focus)
- CSS variables defined in :root
- bundled CSS generated during build

## CSS Property Analysis
### Background color
Computed value (DevTools Computed panel):

```
rgb(159, 6, 44)
```

Styles panel rule:

```
.primary-button {
  background-color: var(--primary-color);
}
```
Hover override rule:

```
.primary-button:hover {
  background-color: var(--primary-hover);
}
```

Generated CSS location:

```
dist/assets/index-Ctxq7fPQ.css
```

Original authored source:

```
src/styles/button.css
```

The value itself originates from a CSS variable defined in:

```
src/styles/main.css
```

```
:root {
  --primary-color: #9f062c;
}
```

The browser resolves the variable and shows the final computed color.

---

### 2. Transform

Computed value (hover state):

```
translateY(-2px)
```

Styles panel rule:

```
.primary-button:hover {
  transform: translateY(-2px);
}
```

Generated CSS location:

```
dist/assets/index-Ctxq7fPQ.css
```

Original source:

```
src/styles/button.css
```

This property only becomes active when the `:hover` state is triggered.

---

### 3. box-shadow

Computed value (hover state):

```
0 10px 20px rgba(0,0,0,0.25)
```

Styles panel rule:

```
.primary-button:hover {
  box-shadow: 0 10px 20px rgba(0,0,0,0.25);
}
```

Base rule:

```
.primary-button {
  box-shadow: 0 6px 15px rgba(0,0,0,0.2);
}
```

Generated CSS location:

```
dist/assets/index-Ctxq7fPQ.css
```

Original source:

```
src/styles/button.css
```

This demonstrates how pseudo-class rules override base styles through the CSS cascade.

---

### 4. border-radius

Computed value:

```
30px
```

Styles panel rule:

```
.primary-button {
  border-radius: var(--card-radius);
}
```

Generated CSS location:

```
dist/assets/index-Ctxq7fPQ.css
```

Original source:

```
src/styles/button.css
```

The value originates from a variable defined in:

```
src/styles/main.css
```

```
:root {
  --card-radius: 30px;
}
```

---

### 5. cursor

Computed value:

```
pointer
```

Styles panel rule:

```
button {
  cursor: pointer;
}
```

Generated CSS location:

```
dist/assets/index-Ctxq7fPQ.css
```

Original source:

```
src/styles/button.css
```

Unlike other properties, this rule originates from a generic element selector rather than the component-specific class.

---

## Cases Where Mapping Becomes Ambiguous

### 1. CSS Bundling

During the build process the bundler combines multiple CSS source files:

- `main.css`
- `layout.css`
- `button.css`

into a single generated stylesheet:

```
dist/assets/index-Ctxq7fPQ.css
```

Because of this, the browser only sees the generated file and relies on source maps to map styles back to the original files.

---

### 2. CSS Variable Resolution

Some properties use CSS variables such as:

```
background-color: var(--primary-color)
```

The computed value displayed in DevTools is the resolved value:

```
rgb(159, 6, 44)
```

Tracing the value back requires locating the variable definition in the `:root` selector.

---

### 3. Pseudo-class States

Some properties depend on interaction states such as `:hover`, `:active`, or `:focus`.

DevTools shows multiple possible rules, but the final computed value depends on the current UI state of the element, which makes the mapping conditional.

---
## Conclusion

This investigation demonstrates how the final computed CSS styles shown in Chrome DevTools are produced through interactions between multiple CSS mechanisms, including the cascade, pseudo-class overrides, and CSS variables.
