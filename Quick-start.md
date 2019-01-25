:warning: **If you haven't downloaded and installed the package, take a look at [Downloading and installing](https://github.com/schdck/SimpleDialogs/wiki/Downloading-and-installing)**

### Creating a `DialogContainer`

A `DialogContainer` is a control that will hold your dialogs. 

Add it to your `Window` (or other control) as you would for any other element. Make sure it is visible and on top of the others.

```XML
<Window xmlns:dialogs="clr-namespace:SimpleDialogs.Controls;assembly=SimpleDialogs"
        [OTHER STUFF]>
    <Grid>
        [YOUR OTHER ELEMENTS]

        <dialogs:DialogContainer />
    </Grid>
</Window>
```

### Showing a dialog

After creating a container, you can show a dialog using `DialogManager.ShowDialog(object sender, BaseDialog dialog)`.

###### Here's an example:

    DialogManager.ShowDialog(this, new MessageDialog()
    {
        MessageSeverity = MessageSeverity.Warning,
        Message = "This is a Alert (Warning) Dialog example",
        Title = "My custom warning"
    });

###### Result:
<img width="700" height="300" src="https://github.com/schdck/SimpleDialogs/blob/master/Docs/Screenshots/ExampleDialog.png?raw=true" />

### Hiding a dialog

To hide all visible dialog you can use `DialogManager.CloseAllDialogs()`.

To hide a specific dialog, use `DialogManager.CloseDialog(BaseDialog dialog)`