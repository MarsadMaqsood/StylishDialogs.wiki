# Table of Contents
1. [Dialog Type](#dialogType)
2. [Title Text](#titleText)
3. [Content Text](#contentText)
4. [Cancelled On Touch Outside](#dismiss)
5. [Dialog Cancellation](#cancellation)
6. [Custom View](#customView)
7. [Listeners](#listeners)
8. [Buttons](#buttons)
9. [Customization](#customization)
10. [Dialog Gravity](#gravity)


- Dialog Type <a name="dialogType"></a>
```java
StylishAlertDialog.NORMAL
StylishAlertDialog.ERROR
StylishAlertDialog.SUCCESS
StylishAlertDialog.WARNING
StylishAlertDialog.PROGRESS
StylishAlertDialog.CUSTOM_IMAGE

StylishAlertDialog(Context context, StylishAlertDialog stylishAlertDialog);

//Initialize dialog
StylishAlertDialog dialog = new StylishAlertDialog(this, StylishAlertDialog.NORMAL);
```

- Title Text <a name="titleText"></a>

```
dialog.setTitleText(String text)
```

- Content Text <a name="contentText"></a>
```java
dialog.setContentText(String text)
```

- Prevent dialog from dismissing when clicked outside the dialog <a name="dismiss"></a>
```java
dialog.setCancelledOnTouchOutside(false)

```


- Prevent dialog from cancelling <a name="cancellation"></a>
```java
dialog.setCancellable(false)

```


- Set custom view <a name="customView"></a>
```java
dialog.setCustomView(View view, boolean withContent)
//set withContent to true if you want to show content text with custom view

//For example
View view = LayoutInflater.from(this).inflate(R.layout.custom_view,null, false);
dialog.setCustomView(view, true);
//dialog.setCustomView(editText, true);
```
- More convenient interface to bind listeners (like in AlertDialog) <a name="listeners"></a>
```java
dialog.setOnShowListener(new DialogInterface.OnShowListener() {
    @Override
    public void onShow(DialogInterface dialog) {
    
    }
});

dialog.setOnDismissListener(new DialogInterface.OnDismissListener() {
        @Override
        public void onDismiss(DialogInterface dialogInterface) {
            //dialog dismissed
            //dialog dismissed with animation

        }
});
    
dialog.setCancelClickListener(new StylishAlertDialog.OnStylishClickListener() {
        @Override
        public void onClick(StylishAlertDialog stylishDialog) {
            //dialog canceled
            
        }
});
    
dialog.setConfirmClickListener(new StylishAlertDialog.OnStylishClickListener() {
        @Override
        public void onClick(StylishAlertDialog stylishDialog) {
        
        }
});

dialog.setCancelButton("Cancel", new StylishAlertDialog.OnStylishClickListener() {
        @Override
        public void onClick(StylishAlertDialog stylishDialog) {

        }
});
    
dialog.setConfirmButton("Confirm", new StylishAlertDialog.OnStylishClickListener() {
        @Override
        public void onClick(StylishAlertDialog stylishDialog) {

        }
});

dialog.setNeutralButton("Neutral", new StylishAlertDialog.OnStylishClickListener() {
        @Override
        public void onClick(StylishAlertDialog stylishDialog) {

        }
});
    
```
- Third neutral button with own listener, colors, methods and etc  <a name="buttons"></a>
- Disable buttons
```java
dialog.getButton(StylishAlertDialog.BUTTON_CONFIRM).setEnabled(false); 
dialog.getButton(StylishAlertDialog.BUTTON_CANCEL).setEnabled(false);
```
- Hide buttons after changing the alert type
```java
dialog.getButton(StylishAlertDialog.BUTTON_CONFIRM).setVisibility(View.GONE);
dialog.getButton(StylishAlertDialog.BUTTON_CANCEL).setVisibility(View.GONE);
```
- Set the buttons stroke width
```java
dialog.setStrokeWidth(12f);
```
- Dark style of dialogs <a name="customization"></a>
- Ability to make dialogs without buttons
- Support of HTML tags
- Set text size
```java
dialog.setContentTextSize(int value);
```

- Change button color
```java
dialog.getButton(StylishAlertDialog.BUTTON_CONFIRM).setBackgroundTintList(ColorStateList.valueOf(Color.GREEN));

dialog.getButton(StylishAlertDialog.BUTTON_CANCEL).setBackgroundTintList(ColorStateList.valueOf(Color.YELLOW));
```

- Set background color of buttons
```java
dialog.setConfirmButtonBackgroundColor(Integer color);
dialog.setCancelButtonBackgroundColor(Integer color);
dialog.setNeutralButtonBackgroundColor(Integer color);
```
        
- Set button text color
```java
dialog.setConfirmButtonTextColor(Integer color);
dialog.setCancelButtonTextColor(Integer color);
dialog.setNeutralButtonTextColor(Integer color);
```

- Set Dialog Gravity <a name="gravity"></a>
```java
dialog.getWindow().setGravity(Gravity.CENTER);
```