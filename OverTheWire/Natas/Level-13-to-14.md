# Natas 13 → Natas 14 — Uploading a File That Passes the Image Check

## Objective

Get the password for `natas14` by using the file-upload form on Natas 13.

**Challenge URL:** `http://natas13.natas.labs.overthewire.org/`

## Observation

Natas 13 looks much like the previous upload level, but it now says that only image files are accepted.

The source code shows the new check:

```php
exif_imagetype($_FILES['uploadedfile']['tmp_name'])
```

This checks the first bytes of the uploaded file to see whether they match an image type. Simply changing a file's name to end in `.jpg` or `.png` is not enough.

The other important detail from the previous level is still there: the hidden `filename` form field controls the extension used for the saved file.

## Approach

1. Open Natas 13 in **Burp Suite's built-in browser** and sign in with the credential from Natas 12.
2. Open **View sourcecode** and compare the upload code with the previous level. The new part is the `exif_imagetype()` check.
3. Prepare a small PHP file that reads the Natas 14 password file:

   ```php
   <?php
   echo file_get_contents('/etc/natas_webpass/natas14');
   ?>
   ```

4. Add the PNG file signature to the very beginning of that file. The eight bytes used for PNG are:

   ```text
   89 50 4e 47 0d 0a 1a 0a
   ```

   I used Kali's terminal rather than a normal text editor to add these bytes:

   ```bash
   { printf '\x89PNG\r\n\x1a\n'; cat payload.php; } > upload.php
   ```

   Here, `printf` writes the image signature, `cat` adds the PHP file after it, and `>` saves the combined result as `upload.php`.

5. Check the beginning of the new file with `xxd`:

   ```bash
   xxd -g 1 upload.php | head
   ```

   This displays the file byte by byte, making it easier to confirm that the PNG signature is at the start.

6. Upload `upload.php` through the Natas 13 form. Intercept the upload in Burp and change the hidden `filename` field so that the saved filename ends in `.php`. Keep the uploaded file itself as the file containing the PNG signature followed by the PHP code.
7. Forward the request. The page returns the path where the file was saved. Open that uploaded `.php` path in the browser to run the PHP code and display the Natas 14 password.

The password is not reproduced in this write-up.

## Why This Worked

The image check only looked at the beginning of the file. Adding the correct PNG signature made the check recognise the upload as an image.

The PHP code remained after those first bytes. Because the saved filename ended in `.php`, the server treated the uploaded file as PHP when it was opened. The PHP code then read and displayed the next level's password.

The upload check and the file extension were handled separately. Passing the image check did not make the file safe to execute.

## A Point That Can Trip Up Testers

The PNG signature is binary data, so editing it in a normal text editor can change the bytes or the line endings. That can make the signature incorrect even when it looks right on screen. Using `printf` to write the bytes and `xxd -g 1` to check them avoids that problem.

Also, the original upload's filename and the hidden `filename` form field are not the same thing. The hidden field is the one this page uses when choosing the extension for the saved file, so that is the value to check in Burp.

## Security Takeaway

An upload should not be trusted just because its first bytes look like an image or its name has an image extension. A safer application should validate uploads carefully, store them outside the executable web directory, and never allow uploaded content to run as server-side code.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PHP manual — `exif_imagetype()`](https://www.php.net/manual/en/function.exif-imagetype.php)
- [PHP manual — `file_get_contents()`](https://www.php.net/manual/en/function.file-get-contents.php)
- [GNU `xxd` documentation](https://manpages.debian.org/xxd)
