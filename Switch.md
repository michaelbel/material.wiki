## Overview

**XML attributes:**
```xml
xmlns:switch="http://schemas.android.com/apk/res-auto"

<org.app.material.widget.Switch
        android:id="@+id/mSwitch"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        switch:supportRTL="false"
        switch:animDuration="220"/>
```

**Java methods:**
```java
Switch mSwitch = new Switch(context);
mSwitch.withRTL(true);
mSwitch.withAnimationDuration(200);
addView(mSwitch);
```