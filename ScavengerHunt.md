## 🧩 8. Scavenger hunt

### 🔍 Steps

* found parts across multiple sources:

Part 2: `h4ts_4_l0`
Part 3: `t_0f_pl4c`
Part 4: `3s_2_lO0k` → found in Apache files (`/.htaccess`, `/.htpasswd`)
Part 5: `_9588550}` → found in `.DS_Store` (Mac OS metadata file)

### 🧠 Insight

* Hidden/system files can leak data:

  * `.htaccess`
  * `.htpasswd`
  * `.DS_Store`

```text
picoCTF{th4ts_4_l0t_0f_pl4c3s_2_lO0k_9588550}
```



