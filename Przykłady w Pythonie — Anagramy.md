# Przykłady w Pythonie — Anagramy

Kompleksowy przegląd technik sprawdzania, wyszukiwania i grupowania anagramów w języku Python.

## 1. Wprowadzenie

Anagram to wyraz lub fraza powstała przez przestawienie liter innego napisu, przy zachowaniu dokładnie tego samego zestawu znaków oraz ich liczby (np. *karta* oraz *traka*).

W zastosowaniach praktycznych kluczowym krokiem przed weryfikacją anagramów jest **normalizacja tekstu**:

* **Ujednolicenie wielkości liter:** Zamiana wszystkich znaków na małe litery (`lower()`).
* **Usunięcie białych znaków i interpunkcji:** Ignorowanie spacji, myślników czy kropek za pomocą metody `isalnum()`, co pozwala porównywać całe frazy (np. *"Listen"* i *"Silent"*).

## 2. Przykład 1: Sprawdzanie anagramów przez sortowanie (`sorted`)

Najprostszą metodą sprawdzenia, czy dwa ciągi są anagramami, jest ich posortowanie. Jeśli dwa napisy po posortowaniu liter są identyczne, oznaczają ten sam anagram.

Złożoność obliczeniowa wynosi $O(n \log n)$ ze względu na wbudowany algorytm sortowania Timsort. Jest to metoda bardzo zwięzła i w zupełności wystarczająca dla typowych, krótkich łańcuchów znaków.

```python
def czy_anagram_sort(slowo1: str, slowo2: str) -> bool:
    s1 = "".join(znak.lower() for znak in slowo1 if znak.isalnum())
    s2 = "".join(znak.lower() for znak in slowo2 if znak.isalnum())
    return sorted(s1) == sorted(s2)

print(czy_anagram_sort("karta", "traka"))          # True
print(czy_anagram_sort("Nowy Jork", "oryginalny")) # False
print(czy_anagram_sort("Listen", "Silent"))        # True
```

## 3. Przykład 2: Zliczanie znaków za pomocą `collections.Counter`

Gdy priorytetem jest wydajność, sortowanie można zastąpić zliczaniem częstotliwości występowania poszczególnych znaków. Klasa `Counter` z modułu standardowego `collections` tworzy mapę częstości liter w czasie liniowym $O(n)$.

Rozwiązanie to jest optymalne przy przetwarzaniu długich tekstów i dużych wolumenów danych.

```python
from collections import Counter

def czy_anagram_counter(slowo1: str, slowo2: str) -> bool:
    s1 = [znak.lower() for znak in slowo1 if znak.isalnum()]
    s2 = [znak.lower() for znak in slowo2 if znak.isalnum()]
    return Counter(s1) == Counter(s2)

print(czy_anagram_counter("arbuz", "burza"))   # True
print(czy_anagram_counter("python", "typhon")) # True
```

## 4. Przykład 3: Ręczne zliczanie znaków w słowniku

Klasyczny wariant algorytmiczny, często spotykany na rozmowach technicznych. Implementacja opiera się na bezpośrednim użyciu tablicy haszującej (słownika w Pythonie) bez importowania zewnętrznych modułów.

Algorytm najpierw sprawdza długości ciągów, a następnie zlicza litery pierwszego słowa i dekrementuje liczniki znakami drugiego słowa.

```python
def czy_anagram_slownik(slowo1: str, slowo2: str) -> bool:
    s1 = [z.lower() for z in slowo1 if z.isalnum()]
    s2 = [z.lower() for z in slowo2 if z.isalnum()]
    if len(s1) != len(s2):
        return False

    licznik: dict[str, int] = {}
    for znak in s1:
        licznik[znak] = licznik.get(znak, 0) + 1

    for znak in s2:
        if znak not in licznik or licznik[znak] == 0:
            return False
        licznik[znak] -= 1

    return True

print(czy_anagram_slownik("aktor", "karto")) # True
```

## 5. Przykład 4: Grupowanie anagramów z listy słów

W codziennej praktyce programistycznej częstym zadaniem jest organizacja zbioru słów w grupy wzajemnych anagramów. Najefektywniejszym podejściem jest użycie posortowanego słowa jako unikalnego klucza w słowniku `defaultdict(list)`.

```python
from collections import defaultdict

def grupuj_anagramy(slowa: list[str]) -> list[list[str]]:
    grupy: dict[str, list[str]] = defaultdict(list)
    for slowo in slowa:
        klucz = "".join(sorted(slowo.lower()))
        grupy[klucz].append(slowo)
    return list(grupy.values())

lista = ["kot", "tok", "kto", "pies", "spie", "dom"]
print(grupuj_anagramy(lista))
# [['kot', 'tok', 'kto'], ['pies', 'spie'], ['dom']]
```

## 6. Przykład 5: Wyszukiwanie wszystkich anagramów w zbiorze

Skrypt filtrujący kolekcję słów pod kątem występowania anagramów zadanego wyrazu wzorcowego. Dodatkowo wyklucza z wyników słowo tożsame z samym wzorcem.

```python
from collections import Counter

def znajdz_anagramy(wzorzec: str, kandydaci: list[str]) -> list[str]:
    wzorzec_norm = wzorzec.lower().strip()
    wzorzec_licznik = Counter(wzorzec_norm)
    wynik = []
    for slowo in kandydaci:
        s_norm = slowo.lower().strip()
        if s_norm != wzorzec_norm and Counter(s_norm) == wzorzec_licznik:
            wynik.append(slowo)
    return wynik

baza = ["karta", "traka", "tarka", "krata", "karetka"]
print(znajdz_anagramy("karta", baza))
# ['traka', 'tarka', 'krata']
```

## 7. Porównanie metod

| Metoda | Złożoność czasowa | Złożoność pamięciowa | Zastosowanie |
| :--- | :--- | :--- | :--- |
| **Sortowanie (`sorted`)** | $O(n \log n)$ | $O(n)$ | Szybka implementacja, krótkie łańcuchy znaków |
| **Zliczanie (`Counter`)** | $O(n)$ | $O(k)$ | Najbardziej pythoniczne, optymalne dla długich tekstów |
| **Ręczny słownik (`dict`)** | $O(n)$ | $O(k)$ | Rozmowy rekrutacyjne, brak zależności modułowych |
| **Grupowanie (`defaultdict`)** | $O(m \cdot n \log n)$ | $O(m \cdot n)$ | Kategoryzacja baz słów i słowników |