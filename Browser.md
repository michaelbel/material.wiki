##### Public methods:

In-App Browser
```java
Browser.openUrl(getActivity(), R.string.GithubURL);

Browser.openUrl(MainActivity.this, "https://github.com/");
```

Default Browser
```java
Browser.openBrowserUrl(getActivity(), R.string.GithubURL);

Browser.openBrowserUrl(MainActivity.this, "https://github.com/");
```

Open app in GooglePlay
```java
Browser.openAppInGooglePlay(getActivity());

Browser.openAppInGooglePlay(getActivity(), getPackageName());

Browser.openAppInGooglePlay(getActivity(), "com.android.chrome");
```