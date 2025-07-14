## Design

With JUnit4 (or JUnit3) approach to run Swing UI checks is the following:

- Extend your JUnit class from UITestCaseSwing.class to draw your UI and run your test
- Use locators to find components on your UI
- Use conditions to check the current state on your UI
- Use the IUIContext (available throught UITestCaseSwing.class) to interact with your UI (e.g. mouse click, keyboard stroke)


## Write a Unit test class

The following example illustrates the basic unit test class design:

```java
public class DialogSampleTest extends UITestCaseSwing {

  /**
   * Create an Instance
   */
  public DialogSampleTest() {
    super(my.fancy.DialogSample.class);
  }

  @Test
  public void testDialogSample() throws Exception {
    IUIContext ui = getUI();
    ui.wait(new WindowShowingCondition("Simple Dialog"), 1_000);

    ui.click(new JButtonLocator("A question button."));
    ui.wait(new WindowShowingCondition("Question"), 1_000);

    ui.click(new JButtonLocator("Yes"));
  }
}
```

1. Constructor

In the constructor call the super and provide the class to be tested.
Windowtester will take care to make your UI visible.

This provided class is normally:

- A window
- A frame
- A dialog
- A panel

But it can be basically any Swing UI class which can be drawn right away.

2. IUIContext

Call method getUI().
The retrieved object will provide you the access to operate on the UI (e.g. move the mouse, enter keyboard strokes) as well as run condition check on your current UI.

3. Conditions

The predefined WindowShowingCondition is used in the example checking that a Window with a specific title is open.
The condition will succeed if the such a window is found, or fail otherwise.

Use ui.wait(<condition>, <timeout>) to give Windowtester time to check the desired condition.
It might take some time until a screen becomes visible.
The condition will succeed if the UI is in the required state. If will fail if the UI is not in the required state OR if the timeout is reached. 

*Timeout*
It is recommended to set a timeout.
If no timeout is set, Windowtester will wait the default timeout for the condition to comply which is 30sec.
This can unnecessary delay the execution of your UI tests.



