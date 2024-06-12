Sample usage:
```tsx
<Select
  data={data}
  onSelect={console.log}
  defaultValue={data[0]}
  listHeight={300}
  placeholderText='Hello!'
  boxStyle={{
    backgroundColor: '#48c',
  }}
  boxTextStyle={{
    fontFamily: 'times new roman',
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
/>
```
<br />

## `data` (required)
**Type:** `Data[]` <br /><br />
Holds the items used for the Selector.
<br /><br />

## `defaultValue`

**Type:** `Data` <br />
**Default value:** `undefined` <br /><br />
Choose an item to be selected before the user interacts with the Selector.
<br /><br />

## `listHeight`

**Type:** `number` <br />
**Default value:** `200` <br /><br />
The height of the dropdown list.
<br /><br />

## `placeholderText`

**Type:** `string | JSX.Element` <br />
**Default value:** `'Click me'` <br /><br />
Replace the default Selector text when an item hasn't been selected.
<br /><br />

## `boxStyle`

**Type:** `ViewStyle` <br />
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
  borderColor: 'black',
  borderWidth: 0.5,
  margin: 5,
  backgroundColor: 'white', // '#444' for dark mode
  overflow: 'hidden',
  flexWrap: 'wrap',
}
```
Custom styles for the main Selector box.
<br /><br />

## `boxTextStyle`

**Type:** `ViewStyle` <br />
**Default value:** 
```tsx
{
  fontSize: 16,
  overflow: 'hidden',
  color: '#444', // '#ddd' for dark mode
  marginVertical: 4,
}
```
Custom styles for the text inside the main Selector box.
<br /><br />

## `listStyle`

**Type:** `ViewStyle` <br />
**Default value:** 
```tsx
{
  backgroundColor: 'white', // '#444' for dark mode
  borderColor: 'black',
  borderWidth: 0.5,
  overflow: 'hidden',
}
```
Custom styles for the Selector dropdown list.
<br /><br />

## `listTextStyle`

**Type:** `ViewStyle` <br />
**Default value:** 
```tsx
{
  fontSize: 16,
  paddingLeft: 8,
  color: '#444', // '#ddd' for dark mode
}
```
Custom styles for the text inside the Selector dropdown list.
<br /><br />

## `selectedItemStyle`

**Type:** `ViewStyle` <br />
**Default value:** 
```tsx
{
  backgroundColor: 'lightblue',
  fontWeight: 'bold',
}
```
Custom styles for the active item inside the Selector dropdown list.
<br /><br />

## `dropdownArrowColor`

**Type:** `ColorValue` <br />
**Default value:** `black` or `white` for dark mode <br /><br />
Custom color for the dropdown arrow inside the main Selector box.