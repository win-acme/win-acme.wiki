### Overview
While running the IIS plugin you receive an error message that tells you
```
... A specified logon session does not exist. It may already have been terminated ...
```

### What it means
It means that the connection to IIS has been lost, or the program tried to do something that IIS doesn't agree with (e.g. creating a binding for a non-existent certificate).

### Workaround
Run the app again, it's normally a temporary issue. IF this happens repeatedly please report it as a bug.
