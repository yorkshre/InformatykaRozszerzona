# 11. Wyszukiwanie wzorca w tekście

Problem wyszukiwania wzorca w tekście jest niezwykle istotny w zastosowaniach informatyki (np. edytory tekstu, wyszukiwarki internetowe, systemy antyplagiatowe). Oczekujemy wtedy, że wyniki będą nie tylko poprawne, lecz także pojawią się szybko.

## Cele lekcji
* Wyszukasz wzorzec w tekście z wykorzystaniem algorytmu naiwnego.
* Dowiesz się, na czym polega metoda haszowania.
* Poznasz podstawy arytmetyki modularnej.
* Zastosujesz funkcję haszującą do wyszukiwania wzorca w tekście.
* Poznasz algorytm Karpa–Rabina, służący do znajdowania wzorca w tekście.

---

## Problem wyszukiwania wzorca w tekście

Dane są dwa napisy: jeden nazwiemy **tekstem**, a drugi **wzorcem**. Celem jest określenie, w którym miejscu w tekście znajduje się wzorzec, o ile w ogóle w nim występuje. Przyjmujemy, że długość wzorca jest nie większa niż długość tekstu.

### Specyfikacja problemu
* **Dane:** `t`, `w` – niepuste napisy złożone z małych liter alfabetu łacińskiego, długość tekstu `t` jest większa lub równa długości wzorca `w`.
* **Wynik:** `p` – liczba całkowita określająca pozycję (indeks) pierwszego wystąpienia wzorca `w` w tekście `t` – lub `-1`, gdy wzorzec nie występuje w tekście.

> **Dobra rada:** Biblioteki większości języków programowania oferują gotową funkcję do poszukiwania wzorca w tekście (np. w C++ jest to metoda `find` dla klasy `string`, a w Pythonie metoda `.find()` lub operator `in`).

---

## 11.1. Algorytm naiwny

**Algorytm naiwny wyszukiwania wzorca w tekście** polega na porównywaniu znak po znaku wzorca z kolejnymi fragmentami tekstu.

### Zasada działania
1. Ustawiamy wzorzec pod tekstem tak, aby pierwszy znak wzorca znajdował się pod pierwszym znakiem tekstu (`p = 0`).
2. Porównujemy kolejne pary znaków obu napisów.
3. Jeśli wszystkie znaki wzorca odpowiadają znakom fragmentu tekstu – znaleźliśmy położenie wzorca (`p`).
4. Jeśli znajdziemy pierwszą parę różniących się znaków – przesuwamy wzorzec o jeden znak w prawo względem tekstu (`p = p + 1`) i ponownie rozpoczynamy porównywanie.
5. Algorytm kończy działanie po znalezieniu pozycji wzorca lub wysunięciu wzorca poza tekst (gdy `p > długość(t) - długość(w)`).

### Przykład działania (wzorzec `ar` w tekście `rabarbar`)
* `p = 0`: porównujemy `ar` z `ra` -> `a != r` (przesuwamy w prawo)
* `p = 1`: porównujemy `ar` z `ab` -> `a == a`, ale `r != b` (przesuwamy w prawo)
* `p = 2`: porównujemy `ar` z `ba` -> `a != b` (przesuwamy w prawo)
* `p = 3`: porównujemy `ar` z `ar` -> `a == a` oraz `r == r` -> **Znaleziono! Wynik: `3`**.

### Pseudokod
```text
funkcja Znajdz(w, t)
    p <- 0
    dopóki p <= długość t - długość w wykonuj
        i <- 0
        dopóki i < długość w oraz w[i] = t[p+i] wykonuj
            i <- i + 1
        jeśli i = długość w to zwróć p i zakończ
        w przeciwnym przypadku p <- p + 1
    zwróć -1 i zakończ
```

### Kod źródłowy w C++ (z podręcznika)
```cpp
int Znajdz(string w, string t)
{
    int dw = w.size();
    int dt = t.size();
    int i, p = 0;
    while (p <= dt - dw)
    {
        i = 0;
        while (i < dw && w[i] == t[p+i]) i++;
        if (i == dw) return p;
        else p++;
    }
    return -1;
}
```

### Implementacja w Pythonie (odpowiednik i rozwiązania)

```python
def znajdz_naiwny(w: str, t: str) -> int:
    """
    Implementacja algorytmu naiwnego krok po kroku (odpowiednik kodu z podręcznika).
    Zwraca indeks pierwszego wystąpienia wzorca w tekście lub -1.
    """
    dw = len(w)
    dt = len(t)
    p = 0
    
    while p <= dt - dw:
        i = 0
        while i < dw and w[i] == t[p + i]:
            i += 1
        if i == dw:
            return p
        else:
            p += 1
            
    return -1

# Wersja bardziej "pythonowa" z użyciem wycinków (slices)
def znajdz_naiwny_pythonic(w: str, t: str) -> int:
    dw, dt = len(w), len(t)
    for p in range(dt - dw + 1):
        if t[p : p + dw] == w:
            return p
    return -1

# Rozwiązanie Ćwiczenia 1 z podręcznika:
def cwiczenie_1():
    tekst = input("Tekst: ")
    wzorzec = input("Szukany wzorzec: ")
    
    pozycja = znajdz_naiwny(wzorzec, tekst)
    
    if pozycja != -1:
        print(f"Pozycja wzorca w tekście: {pozycja}")
    else:
        print("Wzorzec nie występuje w tekście")

# Przykładowe wywołanie z danych z podręcznika (Rys. 11.2):
print(znajdz_naiwny("ar", "rabarbar"))   # Wynik: 3
print(znajdz_naiwny("rak", "rabarbar"))  # Wynik: -1

# Wbudowana metoda w Pythonie:
print("rabarbar".find("ar"))  # Wynik: 3
```

> **Dobra rada (wyszukiwanie wszystkich wystąpień):** Jeśli chcesz znaleźć *wszystkie* wystąpienia wzorca w tekście, po znalezieniu jednego nie przerywaj działania funkcji (`return p`), lecz zapisz wynik (np. do listy) i kontynuuj przesuwanie wzorca, dopóki `p <= dt - dw`.

### Złożoność obliczeniowa
Złożoność obliczeniowa algorytmu naiwnego wynosi $O(n \cdot m)$, gdzie $n$ oznacza długość tekstu, a $m$ – długość poszukiwanego wzorca.

---

## 11.2. Metoda haszowania

Zamiast porównywać znaki przy każdym przesunięciu (co jest wolne), możemy porównywać wzorzec z fragmentem tekstu tylko wtedy, gdy istnieje duże prawdopodobieństwo ich zgodności. Wykorzystujemy do tego **haszowanie**.

### Idea haszowania (przykład listy kontaktów)
* **Przeszukiwanie liniowe** (nieuporządkowane dane): złożoność $O(n)$.
* **Przeszukiwanie binarne** (uporządkowane dane): złożoność $O(\log n)$.
* **Haszowanie**: przekształca klucz (np. nazwisko) w czasie niezależnym od wielkości bazy danych – $O(1)$ – na wartość liczbową (indeks tablicy), umożliwiając bezpośredni dostęp do danych.

### Podstawowe pojęcia
* **Funkcja haszująca (funkcja skrótu)** (ang. *hash function*) – funkcja przekształcająca dowolnie duże dane wejściowe na pewną wartość o stałym rozmiarze, umożliwiającą dostęp do danych w czasie $O(1)$.
* **Klucz** (ang. *key*) – argument funkcji haszującej (np. napis/nazwisko).
* **Hasz** (ang. *hash*) – wartość zwracana przez funkcję haszującą (np. kod ASCII pierwszej litery).
* **Kolizja** (ang. *collision*) – sytuacja, w której funkcja haszująca dla dwóch różnych kluczy zwraca tę samą wartość (np. dla nazwisk *Baranowski* i *Bąk* pierwsza litera to `B`, więc dla obu hasz wyniesie `66`). Nawet przy kolizji przeszukiwanie zawęża się do znacznie mniejszego podzbioru danych.

### Przykład prostej funkcji haszującej w Pythonie

```python
def prosta_funkcja_haszujaca(nazwisko: str) -> int:
    """
    Przekształca nazwisko na kod ASCII jego pierwszej litery (przykład z podręcznika).
    """
    if not nazwisko:
        return -1
    # Funkcja ord() w Pythonie zwraca kod ASCII (Unicode) znaku
    return ord(nazwisko[0].upper())

# Przykład użycia:
klucz = "BARANOWSKI"
hasz = prosta_funkcja_haszujaca(klucz)
print(f"Klucz: {klucz} -> Hasz (kod ASCII): {hasz}") # Wynik: 66

# Demonstracja kolizji:
klucz_2 = "BĄK"
print(f"Klucz: {klucz_2} -> Hasz (kod ASCII): {prosta_funkcja_haszujaca(klucz_2)}") # Również 66 (kolizja!)
```

### A to ciekawe: Jak algorytmy pomagają wykrywać plagiaty?
Plagiat polega na przypisaniu sobie autorstwa fragmentu lub całości cudzego utworu bez podania źródła. Systemy antyplagiatowe (np. sprawdzające prace magisterskie) wykorzystują szybkie algorytmy wyszukiwania wzorca (oparte m.in. na haszowaniu), aby błyskawicznie porównać badany tekst z milionami dokumentów w bazie i wskazać zapożyczone fragmenty.