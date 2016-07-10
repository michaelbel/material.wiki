##### Public methods:

In-App Browser ([Screen](http://vk.cc/5mZyqv))
```java
Browser.openUrl(getActivity(), R.string.GithubURL);

Browser.openUrl(MainActivity.this, "https://github.com/");
```

Default Browser ([Screen](http://vk.cc/5mZzqs))
```java
Browser.openBrowserUrl(getActivity(), R.string.GithubURL);

Browser.openBrowserUrl(MainActivity.this, "https://github.com/");
```

Open app in GooglePlay ([Screen](http://vk.cc/5mZzHl))
```java
Browser.openAppInGooglePlay(getActivity());

Browser.openAppInGooglePlay(getActivity(), getPackageName());

Browser.openAppInGooglePlay(getActivity(), "com.android.chrome");
```