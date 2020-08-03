**Groups** enable you to control groups of shortcuts as one.

When you create a shortcut with `When()`, you get back a controller for that shortcut that allows you to do things like `toggle()`, `trigger()` or `delete()` that shortcut.

With **groups**, you can create controllers that control multiple shortcuts at once:

```javascript
const group = When.newGroup([
  When('a').IsPressed().Execute(console.log),
  When('b').IsPressed().Execute(console.log),
  When('c').IsPressed().Execute(console.log),
]);

// turns all the shortcuts in the group off
group.toggle();
```

These group controllers have all the same features as shortcut controllers, and are simply an easier way of executing these controller methods on multiple shortcuts at a time.

You can still access each shortcut's controllers if you save a reference to them before creating the group, but this is rarely a wise thing to do:

```javascript
const shortcutA = When('a').IsPressed().Execute(console.log);
const shortcutB = When('b').IsPressed().Execute(console.log);
const shortcutC = When('c').IsPressed().Execute(console.log);

const group = When.newGroup([
  shortcutA,
  shortcutB,
  shortcutC,
]);
```