# Natas 18 → Natas 19 — Finding an Admin Session

## Objective

Get the credentials for `natas19` by finding a session that the Natas 18 page already treats as an administrator session.

**Challenge URL:** `http://natas18.natas.labs.overthewire.org/`

## Observation

The source code makes it clear that entering `admin` as the username will not work through the normal login form. The part that would approve the admin login has been disabled, and the function always returns `0`.

The more useful part is how the session ID is made:

```php
$maxid = 640;

function createID($user) {
    global $maxid;
    return rand(1, $maxid);
}
```

The server chooses a number between `1` and `640` for a new session. When a browser sends a numeric `PHPSESSID`, the page tries to load the session connected to that number.

The page also checks the saved session for an `admin` value of `1`. So the goal is not to guess the password or make the login form approve `admin`. It is to find the session ID that already has the admin flag set.

## Approach

1. Open Natas 18 in **Burp Suite's built-in browser** and sign in using the credential from Natas 17.
2. Open **View sourcecode** and check `isValidAdminLogin()`, `createID()` and `my_session_start()`.
3. Notice that the normal admin check is disabled, while the possible session ID range is small: `1` through `640`.
4. Send the page request to **Burp Intruder**. In the `Cookie` header, mark only the value of `PHPSESSID` as the payload position.
5. Set the payload type to **Numbers** and use:

   - From: `1`
   - To: `640`
   - Step: `1`

6. Start the Intruder attack. Burp tries each number as the `PHPSESSID` value while keeping the rest of the request the same.
7. In Intruder's **Grep-Match** settings, use the word `password` to help identify the response that contains the next-level credentials. This was the match that worked reliably in my run; more general words such as `admin`, `group`, `username` or `user` were not useful for separating the successful response.
8. Open the matching response and confirm that the page says you are an admin and displays the credentials for `natas19`.

The winning session number is not included in this write-up because the useful lesson is the search method, and the value reported by other challenge runs is not guaranteed to be the same in every run.

## Why This Worked

The website uses a very small range of possible session IDs. It also accepts a numeric session ID from the browser and tries to load the session connected to it.

The normal login form cannot create an admin session, but the page still trusts the admin flag stored in an existing session. Burp Intruder lets the same request be sent repeatedly with a different session ID each time. When it reaches the session that already has `admin = 1`, the response changes and includes the next-level credentials.

## A Point That Can Trip Up Testers

It is easy to focus on the username and password fields because the page looks like a login form. In this level, the important value is the `PHPSESSID` cookie. The source code also gives the exact range, so there is no need to guess a much larger range.

When checking Intruder results, choose a word that appears in the successful credentials response but does not appear in every ordinary response. In my run, `password` worked better than broad matches such as `admin`, `group`, `username` or `user`. Also make sure that only the cookie value is marked as the payload position; the rest of the request should stay unchanged.

## Security Takeaway

A session ID is like a key to the session stored on the server. If session IDs are easy to guess and the server trusts them without checking that they belong to the right user, someone may be able to take over another session. Session IDs should be long, random and hard to predict.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PortSwigger — Burp Intruder](https://portswigger.net/burp/documentation/desktop/tools/intruder)
- [PHP manual — `session_id()`](https://www.php.net/manual/en/function.session-id.php)
