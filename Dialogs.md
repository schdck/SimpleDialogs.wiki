#### :warning: This documentation page is outdated! It refers to version 1.0.3 and will soon be updated to match v2.0.0-rc

### public class BaseDialog : Control

Class that will serve as base (duh) to all the other dialogs.

| Property | Type | Description | Default value |
| --- | --- | --- | --- |
| `ExitDialogCommand` | `ICommand` | Gets or sets the command that will be called when any of the dialog buttons are clicked. The command receives `DialogResult` as parameter. |Command that calls `HideVisibleDialog()`
| `OkButtonContent` | `object` | Gets or sets the `Content` of the Ok/Close button. | `"OK"`
| `ShowOverlay` | `bool` | Gets or sets a value indicating whether an gray overlay should be displayed behind the dialog | `true`
| `TitleForeground` | `Brush` | Gets or sets the `Foreground` of the `Title`. | `Brushes.Black`
| `Title` | `string` | Gets or sets the title of the dialog. | `Not specified`
| `Message` | `string` | Gets or sets the message of the dialog. | `Not specified`
| `DialogWidth` | `double` | Gets or sets the `Width` of the dialog. | `600d`
| `DialogHeight` | `double` | Gets or sets the `Height` of the dialog. | `200d`

### public class AlertDialog : BaseDialog

| Property | Type | Description | Default value |
| --- | --- | --- | --- |
| `AlertLevel` | `AlertLevel` | Gets or sets the `AlertLevel` of the dialog. Valid values are `Information`, `Success`, `Warning`, `Error` and `Critical`. | `Not specified`
| `ButtonsStyle` | `DialogButtonStyle` | Gets or sets the `ButtonsStyle` of the dialog. Valid values are `Ok` and `YesNo` | `Not specified`
| `ShowCopyToClipboardButton` | `bool` | Gets or sets a value indicating whether the CopyToClipboard button should be displayed | `Not specified`
| `NoButtonContent` | `object` | Gets or sets the `Content` of the No button. | `"NO"`
| `YesButtonContent` | `object` | Gets or sets the `Content` of the Yes button. | `"YES"`
| `CopyToClipboardButtonContent` | `object` | Gets or sets the `Content` of the CopyToClipboard button. | `"Copy details to clipboard"`

### public class ProgressDialog : BaseDialog

| Property | Type | Description | Default value |
| --- | --- | --- | --- |
| `TitleWhenFinished` | `string` | Gets or sets the title that should be displayed when `Progress` = 100. | `"Done!"`
| `CancelButtonContentProperty` | `object` | Gets or sets the `Content` of the Cancel button | `"CANCEL"`
| `CanCancel` | `bool` | Gets or sets a value indicating whether the Cancel button `IsEnabled`. <br><h6>:warning: Warning: If `CanCancel`=`false`, the user will only be able to close the dialog if `Progress`=`100` or `CanCancel`'s value is set to `true` (read [peculiar behaviors](https://github.com/schdck/SimpleDialogs/wiki/Dialogs#peculiar-behaviors) below)</h6> | `Not specified`
| `IsUndefined` | `bool` | Gets or sets a value indicating whether the dialog is undefined (impossible to predict progress). | `"NO"`
| `ProgressProperty` | `int` | Gets or sets the progress of the dialog (min. 0, max. 100). | `Not specified`

#### Peculiar behaviors
* When `IsUndefined` = `false`, the `Progress` is displayed together with the `Title`
* When `Progress` = 100, the `Title` is changed to `TitleWhenFinished`
* When `Progress` = 100, the Cancel button turns into an OkButton, which means the result will be DialogResult.Ok and the button is always enabled (independent from `CanCancel`)
