#### Public methods:

```java
BottomPickerLayout bottomPickerLayout = new BottomPickerLayout(context);
bottomPickerLayout.setHeight(48);
bottomPickerLayout.setElevation(8);
bottomPickerLayout.setBackgroundColor(0xFFFFFFFF);
bottomPickerLayout.setPositiveButton("Done", new BottomPickerLayout.OnClickListener() {
    @Override
    public void onClick(View v) {
        // Do something
    }
});
bottomPickerLayout.setNegativeButton("Cancel", new BottomPickerLayout.OnClickListener() {
    @Override
    public void onClick(View v) {
        // Do something
    }
});
```