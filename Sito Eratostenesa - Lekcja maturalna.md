# Sito Eratostenesa w Pythonie — lekcja maturalna

**Sito Eratostenesa** to klasyczny algorytm wyznaczania wszystkich liczb pierwszych mniejszych lub równych zadanej liczbie $n$. Na maturze z informatyki przydaje się wszędzie tam, gdzie trzeba **szybko sprawdzić pierwszość wielu liczb** albo wygenerować zbiór liczb pierwszych (np. do rozkładu na czynniki, szukania par liczb pierwszych czy zadań na dużych plikach tekstowych).

---

## 1. Zasada działania algorytmu

Zamiast sprawdzać każdą liczbę osobno dzielnikami, tworzymy tablicę wartości logicznych `sito` o rozmiarze $n + 1$, gdzie indeks oznacza badaną liczbę, a wartość `True` oznacza: *„na razie traktujemy tę liczbę jako pierwszą”*.

1. **Inicjalizacja:** Zakładamy `True` dla indeksów od `2` do `n` (`0` i `1` ustawiamy na `False`, ponieważ nie są liczbami pierwszymi).
2. **Przesiewanie:** Bierzemy kolejną liczbę $i \ge 2$. Jeśli `sito[i]` jest `True`, to $i$ jest liczbą pierwszą — wykreślamy (`False`) wszystkie jej wielokrotności.
3. **Optymalizacja granicy:** Zewnętrzną pętlę prowadzimy tylko dopóki $i \cdot i \le n$ (czyli $i \le \sqrt{n}$). Każda liczba złożona $\le n$ ma co najmniej jeden dzielnik pierwszy $\le \sqrt{n}$.
4. **Optymalizacja startu wykreślania:** Wielokrotności $i$ mniejsze niż $i^2$ zostały już wcześniej wykreślone przez mniejsze liczby pierwsze (np. dla $i = 5$ liczby $10, 15, 20$ usunęły już $2$ i $3$). Dlatego wykreślanie zaczynamy od $i \cdot i$ i skaczemy co $i$.

---

## 2. Kanoniczny kod w Pythonie

```python
def sito_eratostenesa(n: int) -> list[bool]:
    if n < 0:
        return []
    sito = [True] * (n + 1)
    if n >= 0:
        sito[0] = False
    if n >= 1:
        sito[1] = False

    i = 2
    while i * i <= n:
        if sito[i]:
            for wielokrotnosc in range(i * i, n + 1, i):
                sito[wielokrotnosc] = False
        i += 1

    return sito


# Przykład użycia: wypisanie liczb pierwszych <= 30
n = 30
sito = sito_eratostenesa(n)
pierwsze = [x for x in range(2, n + 1) if sito[x]]
print(pierwsze)
# Wynik: [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

> **Wskazówka maturalna:** Zapis `while i * i <= n:` jest bezpieczniejszy niż `math.isqrt(n)` w pośpiechu na egzaminie i nie wymaga importowania modułu `math`.

---

## 3. Przykłady typowo maturalne

### Przykład A: Ile liczb pierwszych leży w przedziale $[a, b]$?

Gdy dostajesz przedział $[a, b]$ (np. `a = 10`, `b = 50`), budujesz sito do `b` i zliczasz elementy spełniające warunek:

```python
a, b = 10, 50
sito = sito_eratostenesa(b)

liczby_w_przedziale = [x for x in range(max(2, a), b + 1) if sito[x]]
print("Liczby pierwsze:", liczby_w_przedziale)
print("Ile ich jest:", len(liczby_w_przedziale))
```

### Przykład B: Wiele zapytań z pliku (np. 10 000 liczb $\le 100\,000$)

Gdy w pliku wejściowym masz tysiące liczb i dla każdej trzeba sprawdzić, czy jest pierwsza, sprawdzanie dzielnikami dla każdej liczby osobno jest wolniejsze. Sito budujesz **raz** dla maksymalnej możliwej wartości w danych:

```python
dane = [4, 7, 15, 17, 1, 29, 49]
max_wartosc = max(dane)
sito = sito_eratostenesa(max_wartosc)

for liczba in dane:
    czy_pierwsza = liczba >= 2 and sito[liczba]
    print(f"{liczba} -> {'pierwsza' if czy_pierwsza else 'złożona'}")
```

### Przykład C: Liczby bliźniacze w zadanym zakresie

Liczby bliźniacze to dwie liczby pierwsze różniące się o $2$ (np. $3$ i $5$, $5$ i $7$, $11$ i $13$). Mając gotowe sito, wystarczy przejść pętlą:

```python
n = 50
sito = sito_eratostenesa(n)

blizniacze = []
for x in range(2, n - 1):
    if sito[x] and sito[x + 2]:
        blizniacze.append((x, x + 2))

print("Pary bliźniacze:", blizniacze)
```

---

## 4. Złożoność i najczęstsze błędy

* **Złożoność czasowa:** $O(n \log \log n)$ — dla $n = 1\,000\,000$ działa w Pythonie w ułamku sekundy.
* **Złożoność pamięciowa:** $O(n)$ — lista o długości $n + 1$. Dla $n = 10^7$ zajmuje kilkanaście megabajtów; przy $n = 10^9$ w standardowym Pythonie zabraknie pamięci (wtedy stosuje się klasyczne sprawdzanie dzielnikami do $\sqrt{x}$).
* **Błąd z rozmiarem listy:** Tworzenie `[True] * n` zamiast `[True] * (n + 1)` powoduje błąd `IndexError` przy dostępie do indeksu `n`.
* **Zapomnienie o `0` i `1`:** Bez jawnego ustawienia `sito[0] = False` i `sito[1] = False` algorytm uzna jedynkę za liczbę pierwszą.