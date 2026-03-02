# Změna barvy textu v terminálu (ANSI kódy)

V Pythonu lze změnit barvu textu pomocí tzv. ANSI escape kódů.

Základní tvar:

```python
print("\033[KÓDmVlastní text\033[0m")
```

- `\033[` → začátek barevného kódu  
- `KÓD` → číslo barvy  
- `m` → aplikace barvy  
- `\033[0m` → návrat na výchozí barvu  

---

## Základní barvy

| Barva    | Kód | Příklad použití |
|-----------|------|------------------|
| Červená   | 31 | `print("\033[31mText\033[0m")` |
| Zelená    | 32 | `print("\033[32mText\033[0m")` |
| Žlutá     | 33 | `print("\033[33mText\033[0m")` |
| Modrá     | 34 | `print("\033[34mText\033[0m")` |
| Fialová   | 35 | `print("\033[35mText\033[0m")` |
| Tyrkysová | 36 | `print("\033[36mText\033[0m")` |

---

## Konkrétní příklady

```python
print("\033[31mChyba!\033[0m")
print("\033[32mSprávně!\033[0m")
print("\033[33mPozor!\033[0m")
print("\033[34mInformace\033[0m")
print("\033[35mSpeciální zpráva\033[0m")
print("\033[36mDalší text\033[0m")
```

---

⚠ Poznámka:  
ANSI kódy fungují v Linuxu, macOS a většině moderních terminálů (např. VS Code).  
Ve starších Windows konzolích může být potřeba použít knihovnu `colorama`.