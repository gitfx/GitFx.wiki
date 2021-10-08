## **Note: This feature is suspended at present. **

If we'd like to be serious to take visiting such a GitHub raw file as a 'service', it's no problem for most situations as you request a normal HTTP service. But GitHub returns a `text/html` for any raw files it serves, that might lead to some bugs though I can't give an example yet.

So we provide a header rewrite service, which returns an `application/json` header for the `json` format files(those generated file suffixed with `.json`), and a `text/plain` header for the rest(those string or any text-based format files).

### Header rewrite usage

Fox example, here's a raw url of the file:

```
https://raw.githubusercontent.com/gitx-io/GitFx/master/test/result/python.json
```

its corresponding header-rewritten url should be:

```
https://gitx.io/j/gitx-io/GitFx/master/test/result/python.json
```

just use `gitx.io/j/` to replace the `raw.githubusercontent.com/` segment.
