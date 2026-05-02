## 🧩 1. Cookie Monster Secret Recipe

### 🔍 Steps

1. launch
2. click on link
3. inspect
4. ctrl+u the html
5. cookies are there in "storage". will find empty.
6. perform sql injection in username password field (`' OR 1=1--`) but it didn't work and gave access denied.
7. inspect again => storage => cookie => will get long msg... copy the encrypted text
8. go to burpsuite => decoder => paste the text

   * saw `%3D%3D` → means URL encoding
   * first URL decode
   * then Base64 decode (`==` indicates Base64)
9. flag found

### 🧠 Insight

* Cookies can store encoded sensitive data
* Multiple encoding layers are common
