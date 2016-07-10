##### Public methods:

In-App Browser

Open external links within the app

```java
Browser.openUrl(getActivity(), R.string.GithubURL);

Browser.openUrl(MainActivity.this, "https://github.com/");
```

Default Browser

Open external links in current browser (Goolge Chrome)

```java
Browser.openBrowserUrl(getActivity(), R.string.GithubURL);

Browser.openBrowserUrl(MainActivity.this, "https://github.com/");
```