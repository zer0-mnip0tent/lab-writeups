# Natas 12 → Natas 13 — Uploading a PHP File

## Objective

Retrieve the password for `natas13` by looking at how the Natas 12 page handles uploaded files.

**Challenge URL:** `http://natas12.natas.labs.overthewire.org/`

## Observation

Natas 12 provides a form for uploading a file. The page appears to be meant for image uploads, and the form contains a hidden field named `filename` that initially ends in `.jpg`.

The source code shows that the server uses this hidden field when it decides what name and extension to give the uploaded file. It also limits the upload to 1,000 bytes. The file itself is sent in a separate field named `uploadedfile`.

That difference matters: the name shown in the upload form is not the only thing deciding how the file is saved. The hidden `filename` field can also be changed in the request.

## Approach

1. Open Natas 12 in **Burp Suite's built-in browser** and sign in using the credential from Natas 11.
2. Open **View sourcecode** and inspect the upload form. Notice the hidden `filename` field and the separate `uploadedfile` field.
3. Prepare a small PHP file that reads the Natas 13 password file:

   ```text
   /etc/natas_webpass/natas13
   ```

   Keep the file below the 1,000-byte upload limit.
4. Select the PHP file in the upload form and submit it. Intercept the upload request in Burp.
5. In the request, change the hidden `filename` value so that it ends in `.php` instead of `.jpg`. Leave the uploaded file content in the `uploadedfile` part.
6. Forward the modified request. The page responds with a link to the uploaded file. The server gives it a random name, but keeps the `.php` extension supplied through the hidden field.
7. Open the returned upload link in Burp's built-in browser. The server treats the file as PHP and runs it, displaying the contents of the Natas 13 password file.

The password and the uploaded file's exact contents are not reproduced here.

## Why This Worked

The server trusted the hidden `filename` field when choosing the extension for the uploaded file. Although the page displayed `.jpg` by default, that value came from the browser and could be changed before the request reached the server.

The upload code checked that the file was small enough and moved it into the upload folder, but it did not check that the uploaded content was really an image. By changing the hidden filename to end in `.php`, the uploaded file was saved with a PHP extension and could be opened as a page by the server.

## A Point That Can Trip Up Testers

There are two different filename values to keep in mind: the local file selected for upload, and the hidden `filename` field sent with the request. Changing only the local file's name does not change the extension the server uses if the hidden field still ends in `.jpg`.

Also, the upload has a 1,000-byte limit. A file that is larger than that will be rejected even if the filename is changed correctly.

## Security Takeaway

A server should not trust a filename or extension supplied by the browser. File uploads should be checked on the server, stored somewhere that cannot run uploaded scripts, and given a safe server-generated name. A hidden form field is still user input and can be changed before the request is sent.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PHP manual — `move_uploaded_file()`](https://www.php.net/manual/en/function.move-uploaded-file.php)
- [PHP manual — `filesize()`](https://www.php.net/manual/en/function.filesize.php)
- [PortSwigger — Burp Proxy](https://portswigger.net/burp/documentation/desktop/tools/proxy)
