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