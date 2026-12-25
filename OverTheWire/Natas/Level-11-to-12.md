# Natas 11 → Natas 12 — Changing the Cookie

## Objective

Retrieve the password for `natas12` by understanding how Natas 11 stores information in the browser's `data` cookie.

**Challenge URL:** `http://natas11.natas.labs.overthewire.org/`

## Observation

The page has a simple background-colour setting. The source code shows that it also keeps two values in a cookie:

```php
$defaultdata = array(
    "showpassword" => "no",
    "bgcolor" => "#ffffff"
);
```

The important part is that the cookie contains these settings after they have been turned into JSON, processed with XOR, and then Base64-encoded.

The source also shows that the page displays the next password when `showpassword` is set to `yes`. This made the `data` cookie the part worth looking at.

## Approach

1. Open Natas 11 in **Burp Suite's built-in browser** and sign in using the credential from Natas 10.
2. Open **View sourcecode** and check how the page creates and reads the `data` cookie.
3. Use Burp's HTTP history to inspect the `data` cookie sent by the browser.
4. The source code gives the original settings as:

   ```json
   {"showpassword":"no","bgcolor":"#ffffff"}
   ```

5. Use **CyberChef** to work backwards from the cookie. First URL-decode it, then Base64-decode it. Compare the result with the default settings from the source code using XOR. Since the same short key is used repeatedly, this reveals the key used by the page.
6. Change only `showpassword` from `no` to `yes`, while keeping the background colour the same.
7. Use the same key to process the updated JSON, then Base64-encode and URL-encode the result.
8. Replace the value of the `data` cookie with the new value in Burp and reload the page. The page then displays the credential for `natas12`.

The password and the full cookie value are not included in this write-up.

## Why This Worked

The page trusted the settings stored in the browser's cookie. The cookie was not protected in a way that prevented someone from changing it. The source code showed how the cookie was made, and the original settings were already known, so the same process could be worked backwards to find the key.

XOR is reversible: using the same key again can undo the operation. After finding the key, the `showpassword` value could be changed to `yes` and the cookie rebuilt in the format the page expected.

## A Point That Can Trip Up Testers

The cookie is processed in more than one step, so the order matters. Undo the steps in reverse order: URL-decode first if needed, then Base64-decode, and then work with the XOR operation. When creating the new cookie, apply the steps in the opposite direction.

It is also important to keep the JSON text exactly in the format used by the page. Changing spacing or the other setting unnecessarily can make the result different from the value the application expects.

## Security Takeaway

A cookie is controlled by the browser, so its contents should not be trusted to decide whether someone can see protected information. Encoding a cookie with Base64 or a simple XOR key does not make it safe. Important access decisions should be checked on the server, and any client-side data that must be trusted should be protected with a proper integrity check.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [CyberChef](https://gchq.github.io/CyberChef/)
- [PHP manual — `base64_decode()`](https://www.php.net/manual/en/function.base64-decode.php)
- [PHP manual — `base64_encode()`](https://www.php.net/manual/en/function.base64-encode.php)
- [PHP manual — `json_encode()`](https://www.php.net/manual/en/function.json-encode.php)
