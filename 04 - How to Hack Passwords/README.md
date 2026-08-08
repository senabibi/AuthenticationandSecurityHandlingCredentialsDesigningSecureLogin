# 04 - How to Hack Passwords

In the previous section, we encrypted our passwords using a simple hashing function (**MD5**). While this is better than plaintext because the database doesn't directly expose passwords, it is still highly vulnerable. In this guide, we discuss how hackers crack hashed passwords and why simple hashing is no longer enough.

---

## 1. How Passwords Are Hacked

When hackers compromise a database containing password hashes, they don't get the original passwords. Instead, they get lists of hashes:
- `user@example.com` $\rightarrow$ `5f4dcc3b5aa765d61d8327deb882cf99` (MD5 hash of "password")

To find the plaintext password, hackers use several methods:

### A. Dictionary Attacks
Hackers run thousands of common words, names, and typical passwords (like `123456`, `qwerty`, `password`) through the MD5 hashing function and compare the output to the stolen database hashes. If a match is found, they immediately know the user's password.

### B. Brute-Force Attacks
Brute forcing involves systematically testing every single combination of letters, numbers, and symbols until they find the one that produces the matching hash. With modern high-speed GPUs, attackers can calculate billions of simple MD5 hashes per second.
- A 6-character lowercase password can be brute-forced in a fraction of a second.
- A longer password takes longer, but is still highly vulnerable if the hashing algorithm is too fast.

### C. Rainbow Tables
A **Rainbow Table** is a precomputed table of plaintext passwords and their corresponding hashes. Instead of calculating hashes on the fly during an attack, hackers look up a stolen hash in their precomputed tables.
For fast algorithms like MD5, SHA-1, and SHA-256, massive rainbow tables are freely available online. An attacker can paste an MD5 hash into a lookup website and retrieve the plaintext password in milliseconds.

---

## 2. Why Fast Hashing is Vulnerable

Algorithms like MD5, SHA-1, and SHA-256 were designed to be **fast and efficient** for verifying file integrity and network packets. However, this speed is their downfall when used for password storage:
- Because calculating MD5 is extremely cheap computationally, a hacker can test billions of guesses per second on budget GPU hardware.

---

## 3. The Solution: Salting and Key Stretching

To prevent these attacks, modern security uses two concepts:

### Salting
A **Salt** is a unique, random string added to the password before hashing:
$$\text{Salted Password} = \text{Password} + \text{Salt}$$
- Because every user has a unique salt, two users with the same password (e.g., `123456`) will have completely different hashes.
- Precomputed Rainbow Tables are rendered useless because the hacker would have to precompute a table for every possible random salt.

### Key Stretching (Slowing Down the Hash)
Instead of using fast hashing, we use slow hashing algorithms (like **Bcrypt**, **Argon2**, or **PBKDF2**). These algorithms include a "work factor" (cost) that makes the hashing process take a fraction of a second (e.g., 100ms) rather than nanoseconds.
- For a normal user logging in once, 100ms is imperceptible.
- For a hacker attempting a brute-force attack on a stolen database, testing 100 million passwords would take years instead of minutes.

---

*In the next step (`05 - for Improved Encryption`), we will replace our insecure MD5 hashing implementation with **Bcrypt**, implementing strong salting and key stretching.*
