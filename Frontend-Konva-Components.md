We uses [`react-konva`][react-konva] to draw our map. It's a good library. However there are some limitations you should know before you use it.

* React Konva will not reflow things for you.
* React Konva Text will not give you the right text width when the font size is small.

So we created some components to help us handle those issues. We put them in `src/components/Layout`.

[react-konva]: https://github.com/konvajs/react-konva

## Layout Components

### `Text`

### `Nothing`

### `TextList`

### `Selectable`

### `Caret`

## Map Components

The whole picture mode(like a mini-map) used to be a separated map in `src/components/WholeMap`. But now it has merged into the map components. So only `Box`, `Card` and `CardList` components are in the whole map directory. Other map components are in `src/components/Map`.

### Box

### Card

### WholeMap Box

### WholeMap Card

### WholeMap CardList (the card hovering popup)

### Edge

### EdgeDescription (the edge hovering popup)

### Creator

### Tag

### TagList