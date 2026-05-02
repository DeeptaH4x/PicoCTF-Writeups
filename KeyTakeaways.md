## 🔥 Key Takeaways (What to Do / What Not to Do)

### ✅ What to Do

* Always **inspect everything**

  * HTML (`Ctrl+U`)
  * DevTools (Storage, Network, Cookies)

* Check **all pages**, not just homepage

  * About, Contact, hidden routes

* Look for **encoded data patterns**

  * Base64 (`==`)
  * URL encoding (`%3D`)

* Try **common endpoints**

  * `/robots.txt`
  * `/sitemap.xml`
  * hidden directories

* Test **all HTTP methods**

  * GET, POST, PUT, DELETE, HEAD, OPTIONS

* Observe **parameter behavior**

  * Sequential values → possible IDOR

* Use **Burp Suite properly**

  * Repeater → modify requests
  * Intruder → brute force

* Analyze **response differences**

  * Length
  * Status code
  * Content

* Check **hidden/system files**

  * `.htaccess`, `.htpasswd`, `.DS_Store`, `.git`

---

### ❌ What Not to Do

* Don’t rely only on **SQL injection attempts**

  * not every challenge is SQLi

* Don’t ignore **client-side code**

  * flags can be directly exposed

* Don’t assume **login is required**

  * sometimes it's a trap (honeypot)

* Don’t stop after **one failure**

  * try alternate approaches (encoding, methods, endpoints)

* Don’t overlook **small hints**

  * even a weird cookie value can be the entry point

* Don’t brute force blindly

  * always understand the pattern first

---

### 🧠 Mindset Shift

* Think like: *“Where would a developer accidentally expose data?”*
* Not like: *“Which payload should I try next?”*

> Observation > Payloads

