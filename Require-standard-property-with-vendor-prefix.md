When using vendor-prefixed properties such as `-moz-border-radius`, make sure to also include the standard property. The standard property should preferably come after the vendor-prefixed one, such as:

```css
.foo {
    -moz-border-radius: 5px;
    border-radius: 5px;
}
```

Rule ID: `vendor-prefix`