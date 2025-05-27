All example code is written in TypeScript. <br />

## Importing what you need
Import the Selector component and Data type.

```tsx
import Selector, { Data } from 'react-native-dropdown-selector';
```
<br />

## Initialize your data
Define your Data array. The label field is required for each entry, but priority and data are optional.

```tsx
const data: Data[] = [
  { label: 'Item 1' },
  { label: 'Item 2', data: { additionalParam: 'value' } },
  { label: 'Item 3', priority: true },
];
```
<br />

## Define your `onSelect` function
Create a function that will be called every time an item gets selected. The parameter `data` is the item that was selected.

```tsx
const onDataSelect = (data: Data) => {
  // Do something
};
```
<br />

## Using the selector
Add a Selector component to your view using the previously created array and function.

```tsx
<>
  <Selector.Select data={data} onSelect={onDataSelect} />
  {/* or use the MultiSelect component */}
  <Selector.MultiSelect data={data} onSelect={onMultiDataSelect} />
</>
```
<br />

**That's it! Run your app to see the selector in action.**
