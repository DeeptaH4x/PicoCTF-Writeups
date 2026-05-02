## 🧩 2. Web Decode

### 🔍 Steps

1. launch
2. click on link
3. inspect
4. ctrl+u the html
5. nothing found in Home page → go to About page and repeat
6. encrypted text found:

   ```
   cGljb0NURnt3ZWJfc3VjYzNzc2Z1bGx5X2QzYzBkZWRfZjZmNmI3OGF9
   ```
7. go to burpsuite => decoder => Base64 decode
8. flag found

### 🧠 Insight

* Always check all pages, not just homepage
* Base64 encoding is commonly used for hiding data

