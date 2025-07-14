## Custom Conditions

If you are missing a particular condition you can implement it on your own.

To do this create your own class and implemente the interface `IUICondition`, like this:

```java
public class CustomCondition implements IUICondition {

  private SwingWidgetLocator locator;

  public CustomCondition(SwingWidgetLocator) {
    this.locator = locator;
  } 

  boolean testUI(IUIContext ui) {
    // Implement the condition logic here
  }

}
```

From the ui parameter you can gain information about the UI you are operating on.
Use constructor injection to pass in any addtional object required to complete the condition check.

## Built-in Conditions

The library comes with a list of predefined conditions:

- HasFocusCondition
- HasMaximumCondition
- HasMinimumCondition
- HasTextCondition
- IsEnabledCondition
- IsSelectedCondition
- IsVisibleCondition
- TimeElapsedCondition
- WindowShowingCondition
- WindowDisposedCondition

### HasFocusCondition

Checks on the required HasFocus locator whether a widget has keyboard focus or not.
This condition can be applied on all Swing components supporting Keyboard focus, like JTextField or JTextArea.

### HasMaximumCondition

Checks on the required locator whether a widget has the specified maximum value.
This condition can be applied on all Swing components supporting a maximum value, like JSpinner.

### HasMinimumCondition

Checks on the required locator whether a widget has the specified minimum value.
This condition can be applied on all Swing components supporting a minimum value, like JSpinner.

### HasTextCondition

Checks on the required locator whether a widget has the specified text.
This condition can be applied on all Swing components accepting text input, like JTextField or JTextArea.

### IsEnabledCondition

Checks on the required locator whether a widget is enabled.
This condition can be applied on all Swing components supporting enabled state, like JTextField or JCheckBox.

### IsSelectedCondition

Checks on the required locator whether a widget is selected.
This condition can be applied on all Swing components supporting selected state, like JCheckBox or JRadioButton.

### IsVisibleCondition

Checks on the required locator whether a widget is visible.
This condition can be applied on all Swing components supporting visible state, like JTextField or JCheckBox.

### TimeElapsedCondition

Checks arbitary if a unit of time has elapsed.
For example:

```java
ui.wait(new TimeElapsedCondition(TimeUnit.SECONDS, 1));
```
specifies a wait of 1 second.

NOTE: As a general rule, time periods should be replaced with conditions that test more specific properties of the application under test.

### WindowShowingCondition

Checks whether a Swing Window with a specific title is showing.
This condition can be applied on all Swing components extending from Window, like JFrame or JDialog.

### WindowDisposedCondition

Checks whether a Swing Window with a specific title has been disposed.
This condition can be applied on all Swing components extending from Window, like JFrame or JDialog.
