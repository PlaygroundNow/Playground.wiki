# Guide to Playground concepts

## **_World_**

A world is an html document. Each world has a single root block called the World Block (https://github.com/PlaygroundNow/Playground/blob/main/blocks/world-block.js).

```html
<world-block scroll-x="1475" scroll-y="1369" data-store="{}">
  <flex-block static class="p-1 flex-col">
      <text-block class="text-xl pb-4">Poem Database</text-block>
  </flex-block>
</world-block>
```

Inside that block can be any html node, though typically it will be blocks like:
- Button Block (https://github.com/PlaygroundNow/Playground/blob/main/blocks/button-block.js)
- Input Block (https://github.com/PlaygroundNow/Playground/blob/main/blocks/input-block.js)
- Many more!

## **_Block_**

A block is a web component that extends the Block class (https://github.com/PlaygroundNow/Playground/blob/main/scripts/block.js). This class is where most of the Block framework is written.
- Props, transforming html attributes into a writable object
- Store, updating the data-store attribute as it's written to
- Tailwind, enabling Tailwind CSS classes
- Events, adding @[event_name] attributes and $[event_name] callbacks to respond to DOM events
- Reactive store, update attribute and evaluate scripts when dependent store values change
- Canvas events, handling `CMD` move events and scrolling.
- Right click menu
- Realtime collaboration, notify all users of attribute changes

## **_Store_**

A store is attached to every block and is visible as serialized JSON on its `data-store` attribute. The store is reactive, which means updates to the store will cause any dependent block to update its props or re-render when changed. The store can be set from a debug block:

```javascript
this.world.store.todoList = [];
```

or using the dollar sign shorthand in a debug block or evaluated prop

```javascript
$todoList = [];
```

The dollar sign shorthand will search up the tree for any parent that has a store value that matches. For example:

```html
<world-block scroll-x="1475" scroll-y="1369" data-store="{"poems":[]}">
  <flex-block static class="p-1 flex-col" data-store="{"poems":["This is a poem"]}">
      <text-block class="text-xl pb-4">Poem Database</text-block>
      <text-block :slot="$poems[0]"></text-block>
  </flex-block>
</world-block>
```

The text block with an evaluated slot will search up the tree until it finds the `poems` variable in the flex block store. It will not use the empty `poems` variable in the world store. This shorthand notation makes it easier to move code in and out of different contexts. As long as the store variable is provided in some parent the dependent blocks can operate as intended.

## **_Props_**

Props are just attributes imbued with script evaluation. All props work as attributes, like the common attributes for `class` and `value`. However the @ and : notation is used to evaluate props. By using `:value="$name"` I can inject a store variable into the `value` prop, both `:value` and `value` will be visible on the block element after evaluation. By using `@click="$name = 'Joe'"`, I assign a script to run on the click event of the block.

## Right-click tools

### Menu bar

The top of the menu bar will display the selected Block and its ID as a coordinate. Like, World Block (Ax0).

### Playwright

A visual node tree of blocks in the world.

### Library

NPM to node.js is Library to Playground. A place to share kits of blocks and scripts.

### Code

Open a code editor on a block instance. It might looks something like this:

```html
<button-block
  x="2188"
  y="1530"
  class="bg-yellow-500 rounded-sm cursor-pointer px-4 py-2 text-lg text-white hover:bg-gray-200"
  @click="location.href = '/world/playwright'"
  >Playwright World 🎭</button-block
>
```

Blocks are edited in realtime when typing in the code editor.

### Script

Edit the Class of a block. When saving using `CMD+S`, the script is re-evaluated live and the file is saved on the server.

### Debug

Open a code editor that defaults to the text `this.world.store`, this is intended to run Do it! or Print it! code which is evaluated in the world context.

### Duplicate

Duplicate a block and drag it somewhere on the canvas.

### Remove

Remove a block from the canvas.


