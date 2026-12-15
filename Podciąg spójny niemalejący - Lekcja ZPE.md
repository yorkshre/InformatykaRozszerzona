# Programowanie dynamiczne — znajdowanie spójnego podciągu niemalejącego

Opracowanie na podstawie materiału ZPE (*PYI_R_W14_M35: Programowanie dynamiczne — znajdowanie spójnego podciągu*).

---

## 1. Podstawowe pojęcia

### Ciąg
**Ciąg** to uporządkowany zbiór elementów (w informatyce reprezentowany zazwyczaj jako tablica lub lista):
$$A = [a_1, a_2, a_3, \dots, a_n]$$

### Podciąg spójny (ang. *subarray*)
**Podciąg spójny** to fragment ciągu zawierający **kolejne, sąsiadujące ze sobą** elementy:
$$[a_i, a_{i+1}, \dots, a_j] \quad \text{dla } 1 \le i \le j \le n$$

* **Przykład:** Dla ciągu $[3, 1, 4, 1, 5]$ podciągami spójnymi są m.in. $[3]$, $[1, 4]$ oraz $[4, 1, 5]$. Nie jest nim natomiast $[3, 4, 5]$, ponieważ jego elementy nie sąsiadują ze sobą w oryginalnym ciągu.

### Podciąg spójny niemalejący
**Podciąg niemalejący** to taki podciąg spójny, w którym każdy kolejny element jest większy lub równy poprzedniemu:
$$a_k \le a_{k+1}$$

* **Przykład:** Dla ciągu $[2, 2, 3, 1, 4, 4, 5]$ najdłuższym spójnym podciągiem niemalejącym jest $[1, 4, 4, 5]$ (długość $4$).

*(Warto też odróżnić to zadanie od problemu **spójnego podciągu o największej sumie** — np. dla $[-2, 3, -1, 4, -5, 2]$ najlepszy fragment to $[3, -1, 4]$ o sumie $6$).*

---

## 2. Analiza działania algorytmu krok po kroku

### Przykład 1: Ciąg `[1, 2, 2, 1, 3, 4, 3]`

Przechodzimy od lewej do prawej. Jeśli bieżący element jest $\ge$ poprzedniego, wydłużamy aktualny podciąg; w przeciwnym razie rozpoczynamy nowy o długości $1$:

| Indeks $i$ | Wartość $a[i]$ | Warunek $a[i-1] \le a[i]$ | Długość bieżąca | Maksimum (`max`) |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `1` | — *(start)* | `1` | `1` |
| `1` | `2` | tak ($1 \le 2$) | `2` | `2` |
| `2` | `2` | tak ($2 \le 2$) | `3` | `3` |
| `3` | `1` | nie ($2 \le 1$ fałsz) | `1` | `3` |
| `4` | `3` | tak ($1 \le 3$) | `2` | `3` |
| `5` | `4` | tak ($3 \le 4$) | `3` | `3` |
| `6` | `3` | nie ($4 \le 3$ fałsz) | `1` | `3` |

**Wynik:** Najdłuższy spójny podciąg niemalejący ma długość **$3$** (np. `[1, 2, 2]` lub `[1, 3, 4]`).

---

### Przykład 2: Dzienne zmiany temperatury `[2, 3, -1, 4, 4, -2, 5, 5, 5, -3, 1]`

Śledzimy kolejne fragmenty, w których zachodzi $a_{i+1} \ge a_i$:

1. $2 \to 3$: rośnie $\rightarrow$ `[2, 3]` (długość $2$, nowy rekord: $2$)
2. $3 \to -1$: spadek $\rightarrow$ reset
3. $-1 \to 4 \to 4$: nie maleje $\rightarrow$ `[-1, 4, 4]` (długość $3$, nowy rekord: $3$)
4. $4 \to -2$: spadek $\rightarrow$ reset
5. $-2 \to 5 \to 5 \to 5$: nie maleje $\rightarrow$ `[-2, 5, 5, 5]` (długość $4$, nowy rekord: $4$)
6. $5 \to -3$: spadek $\rightarrow$ reset
7. $-3 \to 1$: rośnie $\rightarrow$ `[-3, 1]` (długość $2$)

**Wynik:** Najdłuższy spójny podciąg niemalejący to **`[-2, 5, 5, 5]`** o długości **$4$** (indeksy od `5` do `8`).

---

## 3. Podejście programowania dynamicznego (DP) i pseudokod

W podejściu programowania dynamicznego definiujemy tablicę pomocniczą `DP[0..n-1]`, gdzie:
* **`DP[i]`** oznacza długość najdłuższego spójnego podciągu niemalejącego **kończącego się dokładnie na pozycji `i`**.

Relacja przejścia:
$$DP[i] = \begin{cases} DP[i-1] + 1 & \text{jeśli } A[i] \ge A[i-1] \\ 1 & \text{w przeciwnym razie} \end{cases}$$

### Pseudokod (z wyznaczaniem początku i końca fragmentu)

```text
Wejście: tablica liczb A[0..n-1]
Wyjście: (najlepszy_poczatek, najlepszy_koniec)

DP[0] <-- 1                  // każdy element sam w sobie tworzy fragment długości 1
najlepsza_dlugosc <-- 1
najlepszy_koniec <-- 0

Dla i od 1 do n-1:
    Jeżeli A[i] >= A[i-1]:
        DP[i] <-- DP[i-1] + 1
    Inaczej:
        DP[i] <-- 1

    Jeśli DP[i] > najlepsza_dlugosc:
        najlepsza_dlugosc <-- DP[i]
        najlepszy_koniec <-- i

najlepszy_poczatek <-- najlepszy_koniec - najlepsza_dlugosc + 1
Zwróć (najlepszy_poczatek, najlepszy_koniec)
```

---

## 4. Implementacja w języku Python (pod maturę)

### Wersja 1: Z tablicą `DP` (wierne odwzorowanie pseudokodu)

```python
def najdluzszy_podciag_niemalejacy_dp(A: list[int]) -> tuple[int, int, list[int]]:
    n = len(A)
    if n == 0:
        return -1, -1, []

    DP = [1] * n
    najlepsza_dlugosc = 1
    najlepszy_koniec = 0

    for i in range(1, n):
        if A[i] >= A[i - 1]:
            DP[i] = DP[i - 1] + 1
        else:
            DP[i] = 1

        if DP[i] > najlepsza_dlugosc:
            najlepsza_dlugosc = DP[i]
            najlepszy_koniec = i

    najlepszy_poczatek = najlepszy_koniec - najlepsza_dlugosc + 1
    fragment = A[najlepszy_poczatek : najlepszy_koniec + 1]
    return najlepszy_poczatek, najlepszy_koniec, fragment


# Test dla przykładu z lekcji ZPE:
dane = [2, 3, -1, 4, 4, -2, 5, 5, 5, -3, 1]
poczatek, koniec, podciag = najdluzszy_podciag_niemalejacy_dp(dane)
print(f"Początek: {poczatek}, Koniec: {koniec}")
print(f"Długość: {len(podciag)}, Fragment: {podciag}")
# Wynik: Początek: 5, Koniec: 8 | Długość: 4, Fragment: [-2, 5, 5, 5]
```

### Wersja 2: Optymalizacja pamięciowa $O(1)$

Ponieważ wartość `DP[i]` zależy wyłącznie od poprzedniego kroku (`DP[i-1]`), nie musimy przechowywać całej tablicy `DP` — wystarczy jedna zmienna `obecna_dlugosc`:

```python
def najdluzszy_podciag_niemalejacy_opt(A: list[int]) -> tuple[int, list[int]]:
    n = len(A)
    if n == 0:
        return 0, []

    obecna_dlugosc = 1
    najlepsza_dlugosc = 1
    najlepszy_koniec = 0

    for i in range(1, n):
        if A[i] >= A[i - 1]:
            obecna_dlugosc += 1
        else:
            obecna_dlugosc = 1

        if obecna_dlugosc > najlepsza_dlugosc:
            najlepsza_dlugosc = obecna_dlugosc
            najlepszy_koniec = i

    poczatek = najlepszy_koniec - najlepsza_dlugosc + 1
    return najlepsza_dlugosc, A[poczatek : najlepszy_koniec + 1]
```

---

## 5. Złożoność obliczeniowa i wskazówki maturalne

* **Złożoność czasowa:** $O(n)$ — tablicę przeglądamy tylko raz w pojedynczej pętli.
* **Złożoność pamięciowa:** $O(n)$ w wersji z tablicą `DP` lub $O(1)$ w wersji zoptymalizowanej ze zmienną `obecna_dlugosc`.
* **Uwaga na treść zadania maturalnego:**
  * **Niemalejący** oznacza warunek `A[i] >= A[i - 1]` (dopuszczamy powtórzenia, np. `[4, 4]`).
  * **Rosnący** oznacza ostry warunek `A[i] > A[i - 1]` (bez powtórzeń).
  * Jeśli w zadaniu są dwa podciągi o tej samej maksymalnej długości i trzeba wypisać **pierwszy** z nich, używamy warunku ostrego `if obecna_dlugosc > najlepsza_dlugosc:`. Jeśli trzeba wypisać **ostatni**, zmieniamy na `>=`.