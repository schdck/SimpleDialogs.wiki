:warning: **If you haven't downloaded and installed the package, take a look at [Downloading and installing](https://github.com/schdck/SimpleDialogs/wiki/Downloading-and-installing)**

### Setting the default container

The _default container_ is the control that will hold all your dialogs. 

###### :pushpin: We recommend that you use a `Window`, but any `Panel` or `ContentControl` (or derived) will work.


You should set the default container using a `Binding`, like this:

```XML

<Window xmlns:dialogs="clr-namespace:SimpleDialogs;assembly=SimpleDialogs"
        dialogs:DialogManager.DefaultDialogContainer="{Binding RelativeSource={RelativeSource Self}}"
        [...]>
    <!-- This will set this Window as the DefaultDialogContainer -->
</Window>
```

### Showing a dialog

After setting the default container, you can show a dialog using `DialogManager.ShowDialog(BaseDialog dialog)`.

###### Here's an example:

    DialogManager.ShowDialog(new AlertDialog()
    {
        AlertLevel = AlertLevel.Warning,
        ButtonsStyle = DialogButtonStyle.Ok,
        ExitDialogCommand = DialogCloseCommand,
        ShowCopyToClipboardButton = true,
        Message = "This is a Alert (Warning) Dialog example",
        Title = "My custom warning"
    };

###### Result:
<img width="700" height="400" src="https://i.imgur.com/8G4zNoR.png" />

### Hiding a dialog

To hide the visible dialog you can use `DialogManager.HideVisibleDialog()`.