## Základní principy v Pythonu

## Komentáře

```python
# Toto je komentář
print("Ahoj")  # Toto je také komentář
```

### Výpis na obrazovku (výstup)

```python
print("Ahoj světe")
```

### Vstup a výstup
```python
jmeno = input("Jak se jmenuješ? ")
print("Ahoj", jmeno)
```

### Podmínka
```python
tajne = 7
tip = int(input("Tipni číslo: "))

if tip == tajne:
    print("Správně!")
else:
    print("Špatně!")
```

### Jak vymažeme výstupní obrazovku 
```python
import os

if os.name == "nt":
    os.system("cls")
else:
    os.system("clear")
```

### Podmínka včetně vymazání obrazovky

```python
import os

if os.name == "nt":
    os.system("cls")
else:
    os.system("clear")    

tajne = 7
tip = int(input("Tipni číslo: "))

if tip == tajne:
    print("Správně!")
else:
    print("Špatně!")
```



```python
xxx
```

```python
xxx
```

```python
xxx
```

```python
xxx
```



 