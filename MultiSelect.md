## Sample Usage
```tsx
<MultiSelect

  //required
  data={data}
  onSelect={console.log}

  //optional
  defaultValue={data}
  listHeight={300}
  placeholderText='Hello!'
  boxStyle={{
    backgroundColor: '#48c',
  }}
  boxTextStyle={{
    fontFamily: 'times new roman',
  }}
  boxTextHighlightStyle={{
    backgroundColor: 'darkgreen',
  }}
  listStyle={{
    backgroundColor: '#abc',
  }}
  listTextStyle={{
    color: 'brown',
    fontFamily: 'times new roman',
  }}
  selectedItemStyle={{
    backgroundColor: 'green',
  }}
  dropdownArrowColor='darkgreen'
  clearButtonStyle={{
    backgroundColor: 'darkgreen',
  }}
  clearButtonIconColor='#abc'

/>
```
<br />

## Required Props
These props are required to be utilized for the selector to function.
<br /><br />

### `data`
**Type:** <code>[Data](https://github.com/rhventures/react-native-dropdown-selector/wiki/Data)[]</code> <br /><br />
The items the user will be able to select from.
<br /><br />

### `onSelect`

**Type:** <code>Function (data: [Data](https://github.com/rhventures/react-native-dropdown-selector/wiki/Data)[]) => void</code> <br /><br />
The function that is called when the user selects an item from the Selector.
<br /><br />

## Optional Props
These props are not required, but may add functionality that can be helpful.
<br /><br />

### `onRemove`
**Type:** <code>Function (data: [Data](https://github.com/rhventures/react-native-dropdown-selector/wiki/Data)[]) => void</code> <br /><br />
**Default value:** `undefined` <br /><br />
The function that is called when the user deselects an item from the Selector.
<br /><br />

### `defaultValue`

**Type:** <code>[Data](https://github.com/rhventures/react-native-dropdown-selector/wiki/Data)[]</code> <br />
**Default value:** `undefined` <br /><br />
A group of items that are selected before the user interacts with the Selector.
<br /><br />

### `disabled`

**Type:** `boolean` <br />
**Default value:** `false` <br /><br />
A boolean representing if the user is unable to interact with the Selector.
<br /><br />

### `listHeight`

**Type:** `number` <br />
**Default value:** `200` <br /><br />
The height of the dropdown list.
<br /><br />

### `placeholderText`

**Type:** <code>string | [React.JSX.Element](https://reactnative.dev/docs/intro-react#jsx)</code> <br />
**Default value:** `'Click me'` <br /><br />
The Selector text displayed when no items have been selected.
<br /><br />

### `searchable`

**Type:** `boolean` <br />
**Default value:** `false` <br /><br />
A boolean representing if there should be a search bar for the Selector.
<br /><br />

### `boxStyle`

**Type:** [`ViewStyle`](https://reactnative.dev/docs/view-style-props) <br />
**Default value:** 
```tsx
{
  display: 'flex',
  flexDirection: 'row',
  justifyContent: 'flex-start',
  alignItems: 'center',
  alignContent: 'space-between',
  paddingVertical: 4,
  paddingLeft: 8,
  paddingRight: 24,
  borderWidth: 0.5,
  margin: 5,
  overflow: 'hidden',
  flexWrap: 'wrap',
}
```
Custom styles for the main Selector box.
<br /><br />

### `boxTextStyle`

**Type:** [`TextStyle`](https://reactnative.dev/docs/text-style-props) <br />
**Default value:** 
```tsx
{
  fontSize: 16,
  overflow: 'hidden',
  marginVertical: 4,
}
```
Custom styles for the text inside the main Selector box.
<br /><br />

### `boxTextHighlightStyle`

**Type:** [`ViewStyle`](https://reactnative.dev/docs/view-style-props) <br />
**Default value:** 
```tsx
{
  paddingHorizontal: 8,
  paddingVertical: 2,
  borderRadius: 12,
  marginRight: 6,
  marginVertical: 2,
}
```
Custom styles for the text highlight inside the main Selector box.
<br /><br />

### `listStyle`

**Type:** [`ViewStyle`](https://reactnative.dev/docs/view-style-props) <br />
**Default value:** 
```tsx
{
  position: 'absolute',
  borderWidth: 0.5,
  overflow: 'hidden',
}
```
Custom styles for the Selector dropdown list.
<br /><br />

### `listTextStyle`

**Type:** [`TextStyle`](https://reactnative.dev/docs/text-style-props) <br />
**Default value:** 
```tsx
{
  fontSize: 16,
  paddingLeft: 8,
}
```
Custom styles for the text inside the Selector dropdown list.
<br /><br />

### `selectedItemStyle`

**Type:** [`TextStyle`](https://reactnative.dev/docs/text-style-props) <br />
**Default value:** 
```tsx
{
  fontWeight: 'bold',
}
```
Custom styles for the active item inside the Selector dropdown list.
<br /><br />

### `dropdownArrowColor`

**Type:** [`ColorValue`](https://reactnative.dev/docs/colors) <br />
**Default value:** `black` or `white` for dark mode <br /><br />
Custom color for the dropdown arrow inside the main Selector box.
<br /><br />

### `clearButtonStyle`

**Type:** [`ViewStyle`](https://reactnative.dev/docs/view-style-props) <br />
**Default value:** 
```tsx
{
  width: 40,
  height: 40,
  position: 'absolute',
  borderWidth: 0.5,
  borderRadius: 8,
  right: 5,
}
```
Custom color for the clear button.
<br /><br />

### `clearButtonIconColor`

**Type:** [`ColorValue`](https://reactnative.dev/docs/colors) <br />
**Default value:** `black` or `white` for dark mode <br /><br />
Custom color for the icon inside the clear button.
<br /><br />

### `searchBoxStyle`

**Type:** [`TextStyle`](https://reactnative.dev/docs/text-style-props) & [`ViewStyle`](https://reactnative.dev/docs/view-style-props) <br />
**Default value:**
```tsx
{
  paddingHorizontal: 8,
  height: 40,
  borderWidth: 1,
  margin: 8,
}
```
Cystom styles for the Selector search box.
<br /><br />

### `theme`

**Type:** `'light'` | `'dark'` | `'system'` <br />
**Default value:** `'system'` <br /><br />
The theme of the application.