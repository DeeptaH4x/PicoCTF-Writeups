# 🔐 PicoCTF Web Exploitation — Writeups

![Typing SVG](https://readme-typing-svg.herokuapp.com?color=00FF00\&lines=Web+Exploitation+Notes;CTF+Writeups;Bug+Bounty+Mindset;Learning+Through+Breaking)

---

> 📌 Personal writeups for PicoCTF (Web Exploitation - Easy)
> Focused on understanding patterns, not just solving challenges.

---

## ⚔️ What’s Inside

* Step-by-step solutions (real workflow, not polished theory)
* Practical usage of tools like **Burp Suite**
* Identification of common web vulnerabilities:

  * IDOR
  * Client-side flaws
  * Hidden endpoints
  * Encoding issues
  * HTTP method abuse

---

## 🧩 Challenges Covered

<details>
<summary>🍪 Cookie Monster Secret Recipe</summary>

* Cookie analysis via DevTools
* URL decoding → Base64 decoding
* Learned how encoded cookies can expose sensitive data

</details>

<details>
<summary>🧬 Web Decode</summary>

* Source code inspection
* Found Base64 encoded string
* Decoded to retrieve flag

</details>

<details>
<summary>🤖 Where are the robots?</summary>

* Explored `/robots.txt`
* Discovered hidden directory

</details>

<details>
<summary>🧩 Insp3ct0r</summary>

* Extracted flag from HTML, CSS, JS
* Multi-source data collection

</details>

<details>
<summary>🌐 GET aHEAD</summary>

* Used Burp Suite Repeater
* Switched HTTP method (GET → HEAD)

</details>

<details>
<summary>🍪 Cookies (IDOR)</summary>

* Observed sequential cookie values
* Used Burp Intruder for brute force
* Identified IDOR pattern

</details>

<details>
<summary>🚫 Dont-use-client-side</summary>

* Found flag directly in frontend
* Identified client-side security flaw

</details>

<details>
<summary>🗂️ Scavenger Hunt</summary>

* Located data across:

  * `.htaccess`
  * `.htpasswd`
  * `.DS_Store`
* Combined fragments

</details>

---

## 🧠 Key Takeaways

### ✅ What to Do

* Inspect everything (HTML, cookies, storage)
* Try `/robots.txt`, `/sitemap.xml`
* Decode suspicious data (Base64, URL)
* Test all HTTP methods
* Look for IDOR patterns
* Use Burp Suite (Repeater, Intruder)
* Analyze response differences

### ❌ What Not to Do

* Don’t rely only on SQLi attempts
* Don’t ignore client-side code
* Don’t assume login is required
* Don’t brute force blindly
* Don’t miss small hints

---

## 🛠️ Tools Used

* Burp Suite
* Browser DevTools
* Manual Recon

---

## 🚀 My Contribution

* Structured raw solving steps into **clear, reusable methodology**
* Identified recurring **web exploitation patterns**
* Practiced real-world techniques:

  * Request manipulation
  * IDOR brute forcing
  * Encoding analysis
* Built a **foundation for bug bounty workflows**
* Created a **personal knowledge base** for future exploitation

---

## 📌 Why This Repo

This repository is not just about flags —
it’s about building a mindset:

> 🔍 Observe → Analyze → Exploit → Learn

---

## 🌐 Connect

* GitHub: https://github.com/DeeptaH4x
* LinkedIn: https://linkedin.com/in/deepta-chakravarty/

---

> "The more you observe systems, the more predictable their weaknesses become."
