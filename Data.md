Sample usage:

```tsx
const data: Data = {
  label: 'displayed text',
  priority: true,
  data: { country: 'USA' },
};
```

### `label` **(required)**

The value of the item shown in the selector. <br />
Type: `string | JSX.Element`

### `priority`

If enabled, the element will move to the top of the list regardless of its current position. <br />
Type: `boolean` <br />
**Default value:** `undefined`

### `data`

Additional data for the item. This is not directly used by the Selector component. <br />
Type: `object` <br />
**Default value:** `undefined`