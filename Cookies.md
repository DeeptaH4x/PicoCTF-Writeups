## 🧩 6. Cookies

### 🔍 Steps

1. launch
2. click on link
3. inspect => storage => cookies

   * noticed parameter: `name = -1`
4. search `snickerdoodle` → cookie changes to `name = 0`
5. manually change to `name = 1` → refresh → new cookie
6. identified IDOR brute force pattern
7. open Burp → intercept request
8. send to Intruder (`Ctrl + I`)

   * attack type: Sniper
   * payload: Numbers (range brute force)
9. filter responses → look for unique length
10. open → flag found

### 🧠 Insight

* Classic IDOR with predictable parameters
* Response size analysis is useful for detection


