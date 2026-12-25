# Natas 16 → Natas 17 — Getting the Password Through the Search Box

## Objective

Find the password for `natas17` by using the search box on Natas 16.

**Challenge URL:** `http://natas16.natas.labs.overthewire.org/`

## Observation

Natas 16 looks similar to the earlier levels. It has a search box that looks for words in `dictionary.txt`.

The PHP source shows that the page still runs `grep`, but now it blocks several characters before running the search:

```php
if(preg_match('/[;|&`\'"]/',$key)) {
    print "Input contains an illegal character!";
} else {
    passthru("grep -i \"$key\" dictionary.txt");
}
```

The blocked characters include the usual command separators and quote characters. However, the value is still placed inside a command that the server runs. The `$()` command-substitution feature was still available, so the search could be made to run another command as part of its search text.

## Approach

1. Open Natas 16 in **Burp Suite's built-in browser** and sign in with the credential from Natas 15.
2. Open **View sourcecode** and check the new filter. It blocks characters such as `;`, `|`, `&`, backticks and quotes.
3. Notice that the page still sends the search text to `grep` through `passthru()`. The filter does not block `$()`.
4. I tested command substitution. A direct attempt to read the password file with `cat` did not display the password. The reason is that the text returned by the inner command becomes part of the search term used by the outer `grep` command.
5. To make that useful, I used a second `grep` command to check a guessed beginning of the password, followed by the dictionary word `zigzag` as a marker. The test was built around this idea:

   ```text
   $(grep ^K /etc/natas_webpass/natas17)zigzag
   ```

   The `K` here was the candidate I tested for the first character. It is shown only to explain the test; the full password is not included.

6. I used **Burp Intruder** to try candidate characters and check the response. The important clue was whether the word `zigzag` appeared:
   - If the guessed beginning did not match, the inner `grep` returned nothing. The page then searched for `zigzag`, so the marker appeared.
   - If the guessed beginning matched, the inner `grep` returned the password. The outer search then looked for the password followed by `zigzag`, which did not match a dictionary word. The marker disappeared.
7. By repeating the check with a longer beginning each time, the password could be worked out one character at a time. I used the result to sign in to Natas 17.

The password is not reproduced in this write-up.

## The Small Commands Used

| Part | What it does |
|---|---|
| `grep` | Searches text for a match. |
| `-i` | Makes the page's original search ignore uppercase and lowercase differences. |
| `^K` | Checks whether a line starts with the candidate letter `K`. The `^` means “starts with”. |
| `$(...)` | Runs the command inside the brackets and puts its result into the surrounding command. |
| `zigzag` | A word used as a marker because it appears in the dictionary being searched. |
| `passthru()` | Runs the command and displays its output on the page. |

## Why This Worked

The page blocks some characters, but it does not stop the shell from handling `$()`.

The trick is that two searches happen. The first, inside `$()`, checks whether the password starts with the guessed text. The normal search then looks for the result of that first check followed by `zigzag` in the dictionary.

That creates a simple sign to look for. When the guess is wrong, `zigzag` is left on its own and appears in the result. When the guess is right, the password is added in front of it, so the marker is no longer found. Repeating this with a longer guess reveals the password gradually.

## A Point That Can Trip Up Testers

It is easy to expect `$(cat /etc/natas_webpass/natas17)` to print the file directly. It does not work that way here: the output is placed inside the search text, and the page only displays lines that match the dictionary search.

It is also easy to read the marker backwards. **Seeing `zigzag` means that the guess did not match; not seeing it means that the guess matched.** Burp Intruder can take a while because it sends many separate guesses, and the check has to be repeated as the guessed beginning gets longer.

## Security Takeaway

The page still places user input inside a command that the server runs. Blocking a short list of characters is not enough to make this safe. The application should avoid building shell commands from search input and use a safer way to search the dictionary.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [GNU grep manual](https://www.gnu.org/software/grep/manual/grep.html)
- [Bash manual — Command Substitution](https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html)
