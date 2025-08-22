If I wanted to create a simple todo list in Playground, I might start by dragging a scene onto the canvas.

### 1. Drag a scene into the world

Open **Spotlight**, search for "scene", click and hold on Scene in the list and drag it onto the screen.

Right-click the scene and select **Code** in the menu bar. Your world should look something like this.

<img width="871" height="577" alt="Screenshot 2025-08-22 at 12 47 54 AM" src="https://github.com/user-attachments/assets/ff7e2985-5b75-4235-93e7-31bf2e1f6c8f" />

### 2. Add a title

Inside the scene block tag in your code editor, add a text block `<text-block class="text-2xl">Todo List</text-block>`

<img width="857" height="611" alt="Screenshot 2025-08-22 at 12 48 22 AM" src="https://github.com/user-attachments/assets/c9bdf5e7-d505-46d2-94e5-2fa3d8bde03e" />

### 3. Define your store

Right-click the world and select **Debug** in the menu. Type in `this.world.store.todoList = []`, then right click the debug block and select **Do it!** in the menu. To confirm that value is saved, highlight `this.world.store.todoList` on the first line and right click it, then select **Print it!** in the menu. An empty array should be written onto the last line of the debug block.

<img width="885" height="619" alt="Screenshot 2025-08-22 at 12 51 20 AM" src="https://github.com/user-attachments/assets/7aa08747-e208-4a25-a460-ac7166ec194f" />

### 4. Add a button

To add a button, you can either drag it onto the scene from **Spotlight** or directly type into the code. Since we aren't worried about flex positioning just yet, we can compose our app absolutely, so go ahead and drag your button onto the page and open the code.

<img width="1360" height="605" alt="Screenshot 2025-08-22 at 12 55 48 AM" src="https://github.com/user-attachments/assets/615e3058-4f26-4d83-bc90-f3373a772f4c" />

Change the text in the button to say "Add todo" and make the text class white.

```html
<button-block
  x="3263"
  y="2458"
  class="bg-blue-500 rounded-sm cursor-pointer px-4 py-2 text-sm text-white hover:bg-gray-200"
>Add todo</button-block>
```

<img width="1329" height="575" alt="Screenshot 2025-08-22 at 12 57 25 AM" src="https://github.com/user-attachments/assets/2a777d36-0136-48ab-810e-17f3baf2fc1d" />

Go ahead and close the code editor for the button when you are done to get it out of the way.

### 5. Add a button event

Now we want this button to add a new todo item every time we click it. Let's add a click handler for that.

```javascript
@click="$todoList.push({ title: 'todo', done: false })"
```

The dollar sign shorthand will find the `todoList` variable on the world store and push the new todo item. The scheme for a todo is a title and a boolean value for done.

