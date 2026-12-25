# Natas 8 → Natas 9 — Reversing a Sequence of Encodings

## Objective

Recover the secret expected by Natas 8 by reversing the transformations applied to it in the supplied PHP source code.

**Challenge URL:** `http://natas8.natas.labs.overthewire.org/`

## Observation

Natas 8 presents a form that asks for a secret. The source code contains an encoded value and the function used to transform the original secret:

```php
$encodedSecret = "3d3d516343746d4d6d6c315669563362";

function encodeSecret($secret) {
    return bin2hex(strrev(base64_encode($secret)));
}
```

The function applies three operations to the input. Reading from the inside out, it Base64-encodes the secret, reverses the resulting string, and converts the bytes to hexadecimal. Since the code shows the exact sequence, the task is to undo those operations in the opposite order.

## Approach

1. Open Natas 8 in **Burp Suite's built-in browser** and authenticate with the credential obtained from Natas 7.
2. Select **View sourcecode** and inspect the PHP code. Note the value of `$encodedSecret` and the `encodeSecret()` function.
3. Write down the order of the original operations:

   ```text
   Original secret
       → base64_encode()
       → strrev()
       → bin2hex()
   ```

4. Reverse the operations in the opposite order:

   ```text
   Hexadecimal value
       → hex2bin()
       → strrev()
       → base64_decode()
       → original secret
   ```

5. Use **CyberChef** to carry out the transformations. The recipe is:

   - **From Hex** — convert the hexadecimal string back into its original bytes.
   - **Reverse** — reverse the recovered string.
   - **From Base64** — decode the Base64 value to recover the secret.

6. The recovered value is the secret requested by the Natas 8 form. Submit it to the application. When the comparison succeeds, Natas 8 returns the credential for `natas9`.

I used CyberChef to perform and inspect each transformation. The same sequence can be reproduced with PHP functions or command-line tools; the important part is to reverse the original operations in the correct order.

## Why This Worked

The application did not use a one-way password hash or a secure encryption scheme. It applied reversible encoding operations to the secret, and the source code disclosed the exact method.

Each operation has a direct inverse:

| Original operation | Reverse operation | What it does |
|---|---|---|
| `bin2hex()` | `hex2bin()` | Converts a hexadecimal representation back into bytes |
| `strrev()` | `strrev()` | Reverses the string again |
| `base64_encode()` | `base64_decode()` | Decodes the Base64 representation |

The order matters. The last operation applied during encoding must be the first one reversed during decoding. After all three steps, the original secret is recovered and can be submitted to the form.

## A Point That Can Trip Up Testers

The name `hex2bin()` can be misleading when first encountered. It does **not** convert hexadecimal into a string of binary digits (`0` and `1`). It converts each pair of hexadecimal characters into the byte represented by that pair. The PHP manual explicitly warns about this distinction. In CyberChef, **From Hex** performs the corresponding conversion.

Another common mistake is reversing the hexadecimal string before converting it. That changes the order of the encoded characters, not the byte string that the PHP function originally reversed. First convert from hex, then reverse, and finally decode Base64.

It also helps to read nested function calls from the inside out. In `bin2hex(strrev(base64_encode($secret)))`, `base64_encode()` runs first and `bin2hex()` runs last. The recovery process must therefore start with `hex2bin()` and work inward.

## Security Takeaway

Encoding is not encryption. Base64 and hexadecimal are representation formats, and reversing a string is a simple transformation. None of these operations protects a secret when the transformation is visible and reversible. Secrets should not be protected by obscuring them with encoding; an application should use an appropriate password-hashing method or a well-designed cryptographic mechanism for the job.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PHP manual — `bin2hex()`](https://www.php.net/manual/en/function.bin2hex.php)
- [PHP manual — `hex2bin()`](https://www.php.net/manual/en/function.hex2bin.php)
- [PHP manual — `strrev()`](https://www.php.net/manual/en/function.strrev.php)
- [PHP manual — `base64_encode()`](https://www.php.net/manual/en/function.base64-encode.php)
- [PHP manual — `base64_decode()`](https://www.php.net/manual/en/function.base64-decode.php)
- [CyberChef](https://gchq.github.io/CyberChef/)
