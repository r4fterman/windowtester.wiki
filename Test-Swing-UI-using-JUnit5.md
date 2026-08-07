## Design

With JUnit5 the design approach changes. To allow Windowtester to check your Swing UI the following information must be provided:

- The object that represent the UI under test
-- Windowtester will take it to display this UI reducing your code

Windowtester will provide you access to the UIContext, which allows you:

- To apply checks on your UI
- To interact with your UI

## Write a Unit test class

The following example illustrates the basic unit test class design:

```java
@ExtendWith(WindowtesterExtension.class)
class DialogTest {

  @UIUnderTest(title="My test pane", width=800, height=600)
  private JDialog dialog = new SimpleDialog();

  @Test
  void testMain(@SwingUIContext IUIContext ui) throws Exception {
    ui.wait(new WindowShowingCondition("Simple Dialog"), 1_000);

    ui.click(new JButtonLocator("A question button."));
    ui.wait(new WindowShowingCondition("Question"), 1_000);

    ui.click(new JButtonLocator("Yes"));
  }
}
```

### @ExtendsWith(WindowtesterExtension.class)

Set the overall extension so Windowtester can provide you maximum support on your test class.
The extension will support 2 annotations:

- @UIUnderTest
- @SwingUIContext

### @UIUnderTest

This annotation marks the UI under test, the UI object that represents the visible object to run your tests on.
This annotation is optional.

If used, instantiate the object and Windowtester will take care to make your UI visible.
If not used you have to render your UI by yourself, e.g. in the @BeforeEach method.

This object is normally:

- A window
- A frame
- A dialog
- A panel

But it can be basically any Swing UI class which can be drawn right away.

#### Optionally it can take come with some parameters

| Parameter | Default | Descripton | Global Configuration |
|-----------|---------|------------|----------------------|
| title  | <empty> | Set the window title | windowtester.title |
| width  | 400 | Set the window width  | windowtester.width |
| height | 300 | Set the window height | windowtester.height |


The global configuration switch are available from v6.1.3 onwards and can be used to set the dimension for all tests at once.
Any indivdual value placed at @UIUnderTest will overwrite the global configuration.

### @SwingUIContext

This context can be injected as method parameter on every @Test method.
It provides you the access to operate on the UI (e.g. move the mouse, enter keyboard strokes) as well as run condition checks on your current UI.


