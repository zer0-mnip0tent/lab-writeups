# Natas 9 → Natas 10 — OS Command Injection

## Objective

Retrieve the credential for `natas10` by examining how the Natas 9 search form handles user-supplied input.

**Challenge URL:** `http://natas9.natas.labs.overthewire.org/`

## Observation

Natas 9 presents a search field labelled **Find words containing**. A submitted term is searched in `dictionary.txt`, and matching words are displayed on the page.

The supplied PHP source code shows how the search is performed:

```php
$key = "";

if(array_key_exists("needle", $_REQUEST)) {
    $key = $_REQUEST["needle"];
}

if($key != "") {
    passthru("grep -i $key dictionary.txt");
}
```

The important detail is that `$key` comes directly from the request and is inserted into a shell command without being quoted or escaped. The application is not simply passing the search term to `grep` as an isolated value; it is building a command-line string that the system executes.

## Approach

1. Open Natas 9 in **Burp Suite's built-in browser** and authenticate with the credential obtained from Natas 8.
2. Use the search field with an ordinary term to observe that the page returns matching words from its dictionary.
3. Open **View sourcecode** and inspect the PHP responsible for processing the `needle` parameter.
4. Identify the command being constructed:

   ```text
   grep -i [needle] dictionary.txt
   ```

5. Since the supplied value is inserted directly into the command, use a shell command separator to make the shell execute a second command. The input used to retrieve the next credential was:

   ```text
   ; cat /etc/natas_webpass/natas10 #
   ```

6. Submit the input through the search form. The page displays the output of the file-reading command, revealing the credential for `natas10`.
7. Use that credential to authenticate to Natas 10.

The credential itself is intentionally not reproduced in this write-up.

## Command Notes

| Command or syntax | Purpose |
|---|---|
| `passthru()` | PHP function that executes an external command and sends its output to the page. |
| `grep` | Searches for lines matching a supplied pattern. |
| `-i` | Makes `grep` ignore case differences when matching. |
| `dictionary.txt` | The file the original search feature was intended to search. |
| `;` | Shell command separator. It ends the preceding command and starts another command. |
| `cat` | Prints the contents of a file. |
| `/etc/natas_webpass/natas10` | The file containing the credential for the next Natas level. |
| `#` | Starts a shell comment, causing the remaining text on that command line to be ignored. |

The semicolon is the key part of the injection. It makes the shell treat the `cat` command as a separate command rather than as part of the `grep` search pattern. The comment marker is useful because the PHP code appends `dictionary.txt` after the supplied input; the comment prevents that fixed suffix from interfering with the injected command.

## Why This Worked

The vulnerability is an instance of **OS command injection**. The application combines trusted command text with an untrusted request parameter and passes the resulting string to `passthru()`.

Because the input is not safely separated from the command syntax, shell metacharacters retain their meaning. The semicolon terminates the intended `grep` command and allows another command to run. `cat` then reads the next level's password file, while `passthru()` makes the command's output visible in the web response.

The issue is not that `grep` itself is unsafe. The problem is that user-controlled data is inserted into a shell command as executable command-line text.

## A Point That Can Trip Up Testers

A search term and a shell command are interpreted at different layers. Without a command separator, text entered into the field is treated as input to `grep`. The semicolon changes the shell's interpretation by ending that command and beginning another one.

It is also easy to overlook the fixed `dictionary.txt` text that PHP appends after the user input. If the injected command does not account for that trailing text, it can be interpreted as an extra argument or command. In this case, the trailing `#` comments out the remainder of the constructed command. When entering the payload manually in a URL or an encoded HTTP request, remember that spaces and special characters may need URL encoding; submitting it through the form lets the browser handle the form encoding.

## Security Takeaway

Never build shell commands by directly concatenating user input. Prefer language or library functions that avoid invoking a shell. When command execution is unavoidable, keep the executable and its arguments separate and validate input against a strict allow-list. Escaping functions such as PHP's `escapeshellarg()` can reduce risk for individual arguments, but they are not a substitute for avoiding unnecessary shell execution.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PHP manual — `passthru()`](https://www.php.net/manual/en/function.passthru.php)
- [GNU grep manual](https://www.gnu.org/software/grep/manual/grep.html)
