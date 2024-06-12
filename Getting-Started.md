All example code is written in TypeScript. <br />
Begin by importing the Selector component and Data type.

```tsx
import Selector, { Data } from 'react-native-dropdown-selector';
```

Define your Data array. The label field is required for each entry, but priority and data are optional.

```tsx
const data: Data[] = [
  { label: 'Item 1' },
  { label: 'Item 2', data: { additionalParam: 'value' } },
  { label: 'Item 3', priority: true },
];
```

Define your onSelect function. Your function will only take in a Data object.

```tsx
const onDataSelect = (data: Data) => {
  // Do something
};
```

Add a Selector component to your view.

```tsx
<>
  <Selector.Select data={data} onSelect={onDataSelect} />
  {/* or use the MultiSelect component */}
  <Selector.MultiSelect data={data} onSelect={onMultiDataSelect} />
</>
```

That's it! Run your app to see the selector in action.
