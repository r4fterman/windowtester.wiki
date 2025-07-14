## Built-in Conditions

The library comes with a list of predefined conditions:

- HasFocusCondition
- HasIndexCondition
- HasMaximumCondition
- HasMinimumCondition
- HasTextCondition
- IsCheckedCondition
- IsEnabledCondition
- IsSelectedCondition
- IsVisibleCondition
- TimeElapsedCondition
- WidgetShowingCondition
- WindowShowingCondition
- WindowDisposedCondition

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