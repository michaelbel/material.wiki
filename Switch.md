XML attributes:
```xml
xmlns:switch="http://schemas.android.com/apk/res-auto"

<org.app.material.widget.Switch
        android:id="@+id/mSwitch"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        switch:supportRTL="false"
        switch:animDuration="220"
        switch:thumbColorNormal="#F1F1F1"
        switch:trackColorNormal="#B0AFAF"
        switch:thumbColorActivated="#009688"
        switch:trackColorActivated="#77C2BB"/>
```

Java methods:
```java
Switch mSwitch = new Switch(context);
mSwitch.withRTL(true);
mSwitch.withAnimationDuration(200);
mSwitch.withThumbColorNormal(0xFFF1F1F1);
mSwitch.withTrackColorNormal(0xFFB0AFAF);
mSwitch.withThumbColorActivated(0xFF009688);
mSwitch.withTrackColorActivated(0xFF77C2BB);
addView(mSwitch);
```