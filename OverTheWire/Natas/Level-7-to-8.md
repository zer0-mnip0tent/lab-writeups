# Natas 7 → Natas 8 — Reading a Local File Through an Unrestricted Include

## Objective

Retrieve the credential for `natas8` by examining how Natas 7 loads the page selected by the `page` parameter.

**Challenge URL:** `http://natas7.natas.labs.overthewire.org/`

## Observation

The page contains two links: **Home** and **About**. Following either link changes the URL to use a `page` parameter:

```text
index.php?page=home
index.php?page=about
```

The page source also contains a comment that identifies the location of the next level's password:

```text
/etc/natas_webpass/natas8
```

Together, these details are useful. The `page` parameter selects content, and the source comment gives the server-side path of the file that the challenge asks us to retrieve.

## Approach

1. Open Natas 7 in **Burp Suite's built-in browser** and authenticate with the credential obtained from Natas 6.
2. Follow the **Home** or **About** link and observe how the URL changes. Both links pass a value through the `page` query parameter.
3. Inspect the delivered page source and find the comment that identifies `/etc/natas_webpass/natas8` as the location of the next password.
4. Consider how the application uses the `page` value. The PHP page includes the file selected by this parameter, so the value is treated as a server-side file path rather than merely a page name.
5. Replace the normal value of `page` with the absolute path disclosed in the source:

   ```text
   http://natas7.natas.labs.overthewire.org/index.php?page=/etc/natas_webpass/natas8
   ```

6. Load the modified URL. The included file's contents are displayed in the response, revealing the credential for `natas8`.

I used Burp Suite's built-in browser to inspect the page, source and resulting URL. Burp is not required for this level; the same steps can be followed in another browser or with an HTTP client such as `curl`.

## Why This Worked

The application uses user-controlled input from `page` as the path supplied to PHP's `include()` statement. Because the value is not restricted to a safe list of page names, a request can make the application include a local file outside the normal web content.

The target was already disclosed in the HTML comment, so a relative path traversal sequence was not needed. Supplying the absolute filesystem path directly was enough. PHP's `include()` accepts absolute paths; when an absolute path is supplied, PHP does not need to search its configured `include_path`. See the [PHP manual for `include`](https://www.php.net/manual/en/function.include.php).

## A Point That Can Trip Up Testers

It is easy to mix up a **URL path** with a **server filesystem path**. Requesting something such as `/usr/share/php/index.php` in the browser asks the web server for a resource under its web-accessible URL space. It does not directly request `/usr/share/php/index.php` from the server's filesystem.

The warning encountered during investigation also mentioned PHP's configured include path:

```text
.:/usr/share/php
```

That value is not the password-file location and is not a directory that needs to be added to the URL. It is PHP's search path for include requests that do not specify an absolute or explicitly relative path. In this level, the useful clue is the `page` parameter and the absolute path disclosed in the source. Trying arbitrary `../` sequences is unnecessary once the exact absolute path is known.

## Security Takeaway

A request parameter should not be passed directly to `include()` or another file-loading function. The application should map a small set of allowed page identifiers, such as `home` and `about`, to fixed server-side files. Sensitive files should also be kept outside locations that the web application can read unnecessarily, with filesystem permissions limited to what the application actually needs.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PHP manual — `include`](https://www.php.net/manual/en/function.include.php)
- [PHP manual — `include_path`](https://www.php.net/manual/en/ini.core.php#ini.include-path)
