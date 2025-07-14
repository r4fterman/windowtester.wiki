The IUIContext object will provide you access to interact with the UI under test.

## Mouse interaction

### Left-Button Click

To do a *left mouse button* click:

```java
ui.click(<number-of-clicks>, <locator>);
```

Adjust to click count to switch between single-click and double-click. Or increase further to simulate a multi-click scenario.

### Right-Button Click

To do a *right mouse button* click:

```java
ui.contextClick(<locator>, <item-in-popup-menu>);
```

Calling the context will open up a context menu.
So you need to specify which entry from the context menu should be called.

### Drag-n-Drop

```java
ui.dragTo(<locator>);
```

### Move mouse pointer

To move the mouse to a specific location call:

```java
ui.moveMouse(<locator>);
```

It will move the pointer over the given locator so that the next interaction can directly follow-up on the Swing component behind the locator. 

### Enter Text with Keyboard

To enter the text "Lore ipsum" on a Swing text component you can use `ui.enterText("Lore ipsum")`.
It will enter the text on the UI component that currently has the focus:

```java
  SwingWidgetLocator textField = new SwingWidgetLocator("My.Fancy.TextField", 0);
  ui.assertThat(textField.hasText(""));
  ui.click(usernameField);
  ui.enterText("Lore ipsum");

  ui.assertThat(texfield, new HasTextCondition("Lore ipsum"));
```

### Apply keystroke

You can apply any keystroke by calling:

```java
ui.keyClick(<keystroke>);
```