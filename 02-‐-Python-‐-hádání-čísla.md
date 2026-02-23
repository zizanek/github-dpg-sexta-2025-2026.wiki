### Hádání čísla

```python
import random

while True:
    tajne = random.randint(1, 10)
    tip = int(input("Tipni číslo (1–10): "))

    if tip == tajne:
        print("Správně!")
    else:
        print("Špatně! Tajné číslo bylo:", tajne)

    znovu = input("Chceš hrát znovu? (a/n): ")

    if znovu.lower() != "a":
        print("Konec hry.")
        break
```