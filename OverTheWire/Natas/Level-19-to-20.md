# Natas 19 → Natas 20 — Understanding the Session Cookie

## Objective

Get the credentials for `natas20` by finding the admin session used by Natas 19.

**Challenge URL:** `http://natas19.natas.labs.overthewire.org/`

## Observation

This level looks very similar to the previous one, but the session ID no longer appears as a simple number.

I logged in with an ordinary username (`120`) and checked the `PHPSESSID` cookie in the request. The value was:

```text
3136382d313230
```

I copied it into CyberChef and used **From Hex**. It decoded to:

```text
168-120
```

This showed that the cookie was made from two parts:

- A number that changes.
- The username I entered.

I removed the old session cookie and logged in again with the same username. This time the cookie decoded to:

```text
239-120
```

So the number changed, but the username stayed the same.

The previous level had shown that the number was chosen from a small range: `1` to `640`. The new part is that the complete value is converted to hexadecimal before being placed in the cookie.

## Approach

1. Open Natas 19 in **Burp Suite's built-in browser** and sign in using the credential from Natas 18.
2. Log in with an ordinary username, then inspect the `PHPSESSID` cookie in Burp's HTTP history.
3. Copy the cookie value into **CyberChef** and use **From Hex** to see what it contains. I tested this with the username `120` and saw `168-120`.
4. Clear the old `PHPSESSID` cookie before logging in again. This brings the login form back and lets the page create a fresh session. With the same username, I then saw `239-120`.
5. The pattern showed that the admin session should have the same format, but with `admin` after the number. I used **Burp Intruder** to test the possible numbers.
6. Send a request to Intruder and mark only the value of the `PHPSESSID` cookie as the payload position.
7. Under **Payloads**, choose **Numbers** and set:
   - From: `1`
   - To: `640`
   - Step: `1`
8. Under **Payload Processing**, add these two rules in this order:
   - **Add suffix:** `-admin`
   - **Encode:** `ASCII hex`
9. Start the attack. Burp builds each possible value, adds `-admin`, converts it to hexadecimal, and places it in the cookie.
10. In **Grep-Match**, use `password` to help find the response that contains the next-level credentials. This was more useful in my run than broad words such as `admin`, `group`, `username` or `user`.
11. Open the matching response and check that the page identifies the session as an admin session.

The password itself is not included here.

## Why This Worked

The cookie only looked complicated because it was written in hexadecimal. It was not encrypted.

After decoding it, the value was still just a number followed by a username. The number came from a small range, so Burp Intruder could try each possibility.

The important part was testing the possible values for `admin`, not trying different admin passwords.

## A Point That Can Trip Up Testers

If the login form disappears, the browser is probably still using the previous `PHPSESSID` cookie. Clear that cookie and reload the page before trying another login.

Also, the two Intruder processing rules need to be in the right order: add `-admin` first, then convert the result to ASCII hex. For the response filter, `password` worked better for me than general words such as `admin` or `user`.

## Security Takeaway

A session cookie should be difficult to guess. Converting a small, predictable value into hexadecimal does not make it safer. The server should use long, random session IDs that cannot realistically be guessed.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PortSwigger — Burp Intruder](https://portswigger.net/burp/documentation/desktop/tools/intruder)
- [CyberChef](https://gchq.github.io/CyberChef/)
