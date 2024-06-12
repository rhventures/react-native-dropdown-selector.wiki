### Sample Usage

```tsx
const data: Data = {
  label: 'displayed text',
  priority: true,
  data: { country: 'USA' },
};
```
<br />

## Required

### `label`
**Type:** `string | React.JSX.Element` <br /><br />
The value of the item shown in the selector. <br /><br />

## Optional

### `priority`
**Type:** `boolean` <br />
**Default value:** `undefined` <br /><br />
If enabled, the element will move to the top of the list regardless of its current position. <br /><br />

### `data`
**Type:** `object` <br />
**Default value:** `undefined` <br /><br />
Additional data for the item. This is not directly used by the Selector component.