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

Holds the items used for the Selector. <br />
**Type:** `Data[]`
<br /><br />

## `defaultValue`

Choose an item to be selected before the user interacts with the Selector. <br />
**Type:** `Data` (single select) or `Data[]` (multi select) <br />
**Default value:** `undefined`
<br /><br />

## `listHeight`

The height of the dropdown list. <br />
**Type:** `number` <br />
**Default value:** `200`
<br /><br />

## `placeholderText`

Replace the default Selector text when an item hasn't been selected. <br />
**Type:** `string | JSX.Element` <br />
**Default value:** `'Click me'`
<br /><br />

## `boxStyle`

Custom styles for the main Selector box. <br />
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
<br />

## `boxTextStyle`

Custom styles for the text inside the main Selector box. <br />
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
<br />

## `listStyle`

Custom styles for the Selector dropdown list. <br />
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
<br />

## `listTextStyle`

Custom styles for the text inside the Selector dropdown list. <br />
**Type:** `ViewStyle` <br />
**Default value:** 
```tsx
{
  fontSize: 16,
  paddingLeft: 8,
  color: '#444', // '#ddd' for dark mode
}
```
<br />

## `selectedItemStyle`

Custom styles for the active item inside the Selector dropdown list. <br />
**Type:** `ViewStyle` <br />
**Default value:** 
```tsx
{
  backgroundColor: 'lightblue',
  fontWeight: 'bold',
}
```
<br />

## `dropdownArrowColor`

Custom color for the dropdown arrow inside the main Selector box. <br />
**Type:** `ColorValue` <br />
**Default value:** `black` or `white` for dark mode