# Metody sortowania prostego

Materiał opracowany na podstawie rozdziału 2 (*Rozwiązywanie problemów z wykorzystaniem struktur danych*) — tematy **12.3 – 12.5**.

---

## 1. Sortowanie przez wybieranie (*Selection Sort*)

### Idea algorytmu
**Sortowanie przez wybieranie** polega na wyszukiwaniu elementu, który powinien znaleźć się na danej pozycji w posortowanej tablicy, a następnie zamianie go miejscami z elementem znajdującym się dotychczas na tej pozycji.

Chcąc posortować tablicę $n$-elementową niemalejąco:
1. W pierwszej iteracji szukamy najmniejszej liczby w całej tablicy i zamieniamy ją z pierwszym elementem ($A[0]$).
2. W drugiej iteracji pomijamy pierwszy element (jest już na właściwym miejscu) i szukamy najmniejszej liczby wśród pozostałych elementów, po czym zamieniamy ją z drugim elementem ($A[1]$).
3. Postępujemy analogicznie aż do przedostatniego elementu ($n - 2$). Wyznaczenie przedostatniego elementu automatycznie ustawia największy element na ostatniej pozycji.

> **Warto wiedzieć:** Może się zdarzyć, że szukany element jest już na właściwej pozycji — wtedy liczba jest zamieniana sama ze sobą. Aby wyeliminować tę sytuację, można dodać przed zamianą warunek `jeśli m != i`.

### Przykład działania
Tablica początkowa: `[6, 4, 9, 1, 5]`

* **Krok 1:** Najmniejszy element to `1`. Zamieniamy z pierwszym (`6`). $\rightarrow$ `[1, 4, 9, 6, 5]`
* **Krok 2:** Szukamy minimum od drugiego elementu. Jest to `4` (już na swoim miejscu). $\rightarrow$ `[1, 4, 9, 6, 5]`
* **Krok 3:** Szukamy minimum z `[9, 6, 5]`. Jest to `5`. Zamieniamy z `9`. $\rightarrow$ `[1, 4, 5, 6, 9]`
* **Krok 4:** Szukamy minimum z `[6, 9]`. Jest to `6` (już na swoim miejscu). $\rightarrow$ `[1, 4, 5, 6, 9]`

### Pseudokod
```text
dla i <- 0, 1, ..., n - 2 wykonuj
    m <- i
    dla j <- i + 1, i + 2, ..., n - 1 wykonuj
        jeśli A[j] < A[m] to m <- j
    pom <- A[i]
    A[i] <- A[m]
    A[m] <- pom
```

### Implementacja w C++
```cpp
void Sortuj(int A[])
{
    int i, j, m, pom;
    for (i = 0; i < N - 1; i++)
    {
        m = i;
        for (j = i + 1; j < N; j++)
            if (A[j] < A[m]) m = j;
        pom = A[i];
        A[i] = A[m];
        A[m] = pom;
    }
}
```

### Implementacja w Pythonie
```python
def sortowanie_przez_wybieranie(A):
    n = len(A)
    for i in range(n - 1):
        m = i
        for j in range(i + 1, n):
            if A[j] < A[m]:
                m = j
        A[i], A[m] = A[m], A[i]
    return A
```

---

## 2. Sortowanie przez wstawianie (*Insertion Sort*)

### Idea algorytmu
**Sortowanie przez wstawianie** polega na przeglądaniu kolejnych elementów ciągu i wstawianiu ich w odpowiednie miejsca już uporządkowanego podciągu (początkowo przyjmujemy, że pierwszy element stanowi 1-elementowy uporządkowany podciąg).

Aby wstawić rozpatrywany element na właściwe miejsce:
1. Zapamiętujemy go w zmiennej pomocniczej (`pom`).
2. Przesuwamy w prawo o jedną pozycję wszystkie elementy posortowanego podciągu, które są większe od zapamiętanego elementu.
3. Kopiujemy wartość ze zmiennej pomocniczej w zwolnione miejsce.

### Przykład działania
Tablica początkowa: `[6, 4, 9, 1, 5]` (pierwszy element `6` uznajemy za posortowany)

* **Krok 1:** Bierzemy `4`. Przesuwamy `6` w prawo, wstawiamy `4` na początek. $\rightarrow$ `[4, 6, 9, 1, 5]`
* **Krok 2:** Bierzemy `9`. Jest większa od `6` i `4`, więc zostaje na swoim miejscu. $\rightarrow$ `[4, 6, 9, 1, 5]`
* **Krok 3:** Bierzemy `1`. Przesuwamy w prawo kolejno `9`, `6`, `4`. Wstawiamy `1` na początek. $\rightarrow$ `[1, 4, 6, 9, 5]`
* **Krok 4:** Bierzemy `5`. Przesuwamy w prawo `9` oraz `6`. Wstawiamy `5` za `4`. $\rightarrow$ `[1, 4, 5, 6, 9]`

### Wersja podstawowa (pseudokod)
```text
dla i <- 1, 2, ..., n - 1 wykonuj
    pom <- A[i]           // zapisanie rozpatrywanego elementu
    j <- i - 1            // pozycja ostatniego elementu posortowanej części
    dopóki j >= 0 oraz A[j] > pom wykonuj
        A[j + 1] <- A[j]  // przesunięcie elementu w prawo
        j <- j - 1
    A[j + 1] <- pom       // wstawienie elementu na zwolnioną pozycję
```

### Wersja podstawowa (Python)
```python
def sortowanie_przez_wstawianie(A):
    n = len(A)
    for i in range(1, n):
        pom = A[i]
        j = i - 1
        while j >= 0 and A[j] > pom:
            A[j + 1] = A[j]
            j -= 1
        A[j + 1] = pom
    return A
```

### Wersja z wartownikiem
Warunek pętli `dopóki` można uprościć, wprowadzając **wartownika**. Funkcję zmiennej pomocniczej pełni wtedy element `A[0]`, a właściwe dane do posortowania znajdują się pod indeksami od $1$ do $n$ (tablica ma rozmiar $N + 1$). Dzięki temu nie trzeba w każdym kroku sprawdzać, czy indeks `j >= 0` — pętla na pewno zatrzyma się najpóźniej przy porównaniu `A[0] > A[0]`.

**Specyfikacja:**
* **Dane:** $A[1..n]$ – tablica $n$ liczb całkowitych (z dodatkowym miejscem $A[0]$ na wartownika).
* **Wynik:** tablica $A$ z uporządkowanymi elementami: $A[1] \le A[2] \le \dots \le A[n]$.

**Pseudokod z wartownikiem:**
```text
dla i <- 2, 3, ..., n wykonuj
    A[0] <- A[i]
    j <- i - 1
    dopóki A[j] > A[0] wykonuj
        A[j + 1] <- A[j]
        j <- j - 1
    A[j + 1] <- A[0]
```

**Implementacja w C++ (z wartownikiem):**
```cpp
// Uwaga: w funkcji main tablica musi być zadeklarowana jako: int A[N + 1];
void Sortuj(int A[])
{
    int i, j;
    for (i = 2; i <= N; i++)
    {
        A[0] = A[i];
        j = i - 1;
        while (A[j] > A[0])
        {
            A[j + 1] = A[j];
            j--;
        }
        A[j + 1] = A[0];
    }
}
```

**Implementacja w Pythonie (z wartownikiem):**
```python
def sortowanie_wstawianie_wartownik(A):
    # Zakładamy, że A[0] to miejsce na wartownika, a dane są na indeksach 1..n
    n = len(A) - 1
    for i in range(2, n + 1):
        A[0] = A[i]
        j = i - 1
        while A[j] > A[0]:
            A[j + 1] = A[j]
            j -= 1
        A[j + 1] = A[0]
    return A
```

---

## 3. Porównanie metod sortowania prostego

Dla algorytmów sortowania prostego **operacjami dominującymi (elementarnymi)** są porównania elementów ciągu.

### Sortowanie bąbelkowe i przez wybieranie
W obu tych algorytmach pętle `for` wykonują się zawsze tyle samo razy, niezależnie od ułożenia danych wejściowych. Zewnętrzna pętla wykonuje się $n - 1$ razy, a wewnętrzna kolejno $n - 1$, $n - 2$, ..., $1$ razy. Korzystając ze wzoru na sumę ciągu arytmetycznego, liczba porównań wynosi:

$$(n - 1) + (n - 2) + \dots + 2 + 1 = \frac{(n - 1) + 1}{2} \cdot (n - 1) = \frac{n^2}{2} - \frac{n}{2}$$

* **Złożoność czasowa (pesymistyczna i oczekiwana):** $O(n^2)$ (kwadratowa).
* **Różnica w praktyce:** Sortowanie przez wybieranie jest sprawniejsze od bąbelkowego, ponieważ zamienia elementy w zewnętrznej pętli (maksymalnie $n - 1$ zamian), podczas gdy bąbelkowe robi to w pętli wewnętrznej.

### Sortowanie przez wstawianie
Liczba porównań w pętli `while` zależy od danych wejściowych:
* **Sytuacja optymistyczna** (tablica już posortowana): pętla wewnętrzna kończy się po 1 porównaniu dla każdego elementu $\rightarrow$ $n - 1$ porównań, złożoność liniowa $O(n)$.
* **Sytuacja pesymistyczna** (tablica posortowana odwrotnie): każdy element musi zostać przesunięty na sam początek $\rightarrow$ liczba porównań wynosi $\frac{n^2}{2} - \frac{n}{2}$, złożoność kwadratowa $O(n^2)$.
* **Sytuacja oczekiwana (średnia):** dla losowych danych przesuwana jest średnio połowa dotychczas posortowanych elementów $\rightarrow$ około $\frac{n^2}{4}$ porównań, złożoność kwadratowa $O(n^2)$.

### Podsumowanie złożoności

| Algorytm | Złożoność pesymistyczna | Złożoność średnia | Charakterystyka |
| :--- | :---: | :---: | :--- |
| **Sortowanie bąbelkowe** | $O(n^2)$ | $O(n^2)$ | Najwolniejsze z powodu dużej liczby zamian w pętli wewnętrznej. |
| **Sortowanie przez wybieranie** | $O(n^2)$ | $O(n^2)$ | Zawsze wykonuje $\frac{n^2 - n}{2}$ porównań, ale bardzo mało zamian (maks. $n-1$). |
| **Sortowanie przez wstawianie** | $O(n^2)$ | $O(n^2)$ | Najsprawniejsze z metod prostych dla danych częściowo uporządkowanych (średnio $\approx \frac{n^2}{4}$ porównań). |

> **Zapamiętaj:** Przy niewielkiej liczbie elementów wybór konkretnej metody prostej nie ma dużego znaczenia. Wszystkie omówione algorytmy działają jednak wolno przy porządkowaniu dużych zbiorów danych.

---

## 4. Ćwiczenia z treści rozdziału (rozwiązania w Pythonie)

### Ćwiczenie 2
> Napisz i przetestuj program sortujący niemalejąco tablicę liczb całkowitych algorytmem sortowania przez wybieranie.

```python
def sortowanie_przez_wybieranie(A):
    n = len(A)
    for i in range(n - 1):
        m = i
        for j in range(i + 1, n):
            if A[j] < A[m]:
                m = j
        A[i], A[m] = A[m], A[i]
    return A

tablica = [6, 4, 9, 1, 5]
print("Przed:", tablica)
print("Po:", sortowanie_przez_wybieranie(tablica.copy()))
```

### Ćwiczenie 3
> Napisz i przetestuj program sortujący niemalejąco tablicę liczb całkowitych algorytmem sortowania przez wstawianie (z wartownikiem).

```python
import random

def losuj(n):
    # Tworzymy tablicę N+1 elementową, indeks 0 to miejsce na wartownika
    return [0] + [random.randint(1, 100) for _ in range(n)]

def wypisz(A):
    print(A[1:])

def sortowanie_wstawianie_wartownik(A):
    n = len(A) - 1
    for i in range(2, n + 1):
        A[0] = A[i]
        j = i - 1
        while A[j] > A[0]:
            A[j + 1] = A[j]
            j -= 1
        A[j + 1] = A[0]

A = losuj(10)
print("Wylosowana tablica:")
wypisz(A)
sortowanie_wstawianie_wartownik(A)
print("Posortowana tablica:")
wypisz(A)
```

### Ćwiczenie 4
> Napisz program sortujący niemalejąco tablicę $n$ liczb całkowitych algorytmem sortowania przez wstawianie, a następnie zmodyfikuj go tak, aby liczył wykonywane porównania. Przetestuj działanie programu dla różnych wartości $n$. Porównaj otrzymane wyniki z wartością $\frac{n^2}{4}$.

```python
import random

def wstawianie_licz_porownania(A):
    n = len(A)
    porownania = 0
    for i in range(1, n):
        pom = A[i]
        j = i - 1
        while j >= 0:
            porownania += 1
            if A[j] > pom:
                A[j + 1] = A[j]
                j -= 1
            else:
                break
        A[j + 1] = pom
    return porownania

for n in [10, 50, 100, 500]:
    tab = [random.randint(1, 1000) for _ in range(n)]
    wykonane = wstawianie_licz_porownania(tab)
    teoretyczne = (n ** 2) / 4
    print(f"n = {n:3d} | Wykonane porównania: {wykonane:6d} | Wzór n^2/4: {teoretyczne:8.1f}")
```

---

## 5. Zadania podsumowujące (rozwiązania w Pythonie)

### Zadanie 1
> Napisz program, który uporządkuje liczby w tablicy tak, aby pierwszym elementem tablicy była liczba z najmniejszą cyfrą jedności, a ostatnim – liczba z największą cyfrą jedności. Jeśli dwie liczby mają taką samą cyfrę jedności, uznaj je za równe.

```python
def sortuj_cyfra_jednosci(A):
    n = len(A)
    for i in range(n - 1):
        m = i
        for j in range(i + 1, n):
            if A[j] % 10 < A[m] % 10:
                m = j
        A[i], A[m] = A[m], A[i]
    return A

print("Zad 1:", sortuj_cyfra_jednosci([29, 14, 51, 34, 80, 17]))
```

### Zadanie 2
> Napisz program, który posortuje niemalejąco tablicę liczb całkowitych. Jako pierwszy powinien zostać wyznaczony ostatni element tablicy, następnie przedostatni itd. Podczas rozwiązywania zadania skorzystaj z algorytmu sortowania przez wybieranie.

```python
def wybieranie_od_konca(A):
    n = len(A)
    for i in range(n - 1, 0, -1):
        maks_idx = 0
        for j in range(1, i + 1):
            if A[j] > A[maks_idx]:
                maks_idx = j
        A[i], A[maks_idx] = A[maks_idx], A[i]
    return A

print("Zad 2:", wybieranie_od_konca([6, 4, 9, 1, 5]))
```

### Zadanie 3
> Zmodyfikuj omówiony w temacie program realizujący algorytm sortowania bąbelkowego tak, aby sprawdzał, czy w danej iteracji wewnętrznej pętli jakiekolwiek elementy zostały zamienione miejscami. Algorytm powinien kończyć działanie, jeżeli w danej iteracji nie było ani jednej zamiany elementów.

```python
def sortowanie_babelkowe_optymalne(A):
    n = len(A)
    for i in range(n - 1):
        zamiana = False
        for j in range(n - 1 - i):
            if A[j] > A[j + 1]:
                A[j], A[j + 1] = A[j + 1], A[j]
                zamiana = True
        if not zamiana:
            break
    return A

print("Zad 3:", sortowanie_babelkowe_optymalne([1, 2, 3, 5, 4]))
```

### Zadanie 4 *(Trudniejsze)*
> Napisz program sortujący liczby całkowite nieujemne według sumy ich cyfr: na pierwszym miejscu powinna się znaleźć liczba, której suma cyfr jest najmniejsza.

```python
def suma_cyfr(x):
    suma = 0
    while x > 0:
        suma += x % 10
        x //= 10
    return suma

def sortuj_suma_cyfr(A):
    n = len(A)
    for i in range(1, n):
        pom = A[i]
        j = i - 1
        while j >= 0 and suma_cyfr(A[j]) > suma_cyfr(pom):
            A[j + 1] = A[j]
            j -= 1
        A[j + 1] = pom
    return A

print("Zad 4:", sortuj_suma_cyfr([99, 12, 100, 45, 7]))
```

### Zadanie 5 *(Trudniejsze)*
> Napisz program sortujący liczby całkowite nieujemne według liczby jedynek w ich zapisie binarnym: na pierwszym miejscu powinna się znaleźć liczba z największą liczbą jedynek w zapisie binarnym.

```python
def liczba_jedynek_bin(x):
    return bin(x).count('1')

def sortuj_jedynki_bin(A):
    n = len(A)
    for i in range(1, n):
        pom = A[i]
        j = i - 1
        while j >= 0 and liczba_jedynek_bin(A[j]) < liczba_jedynek_bin(pom):
            A[j + 1] = A[j]
            j -= 1
        A[j + 1] = pom
    return A

print("Zad 5:", sortuj_jedynki_bin([4, 7, 8, 15, 3]))
```

### Zadanie 6 *(Trudniejsze)*
> Napisz program porządkujący liczby w tablicy tak, aby najpierw znalazły się w niej liczby nieparzyste, a potem liczby parzyste.

```python
def sortuj_nieparzyste_parzyste(A):
    n = len(A)
    for i in range(n - 1):
        for j in range(n - 1 - i):
            if A[j] % 2 == 0 and A[j + 1] % 2 != 0:
                A[j], A[j + 1] = A[j + 1], A[j]
    return A

print("Zad 6:", sortuj_nieparzyste_parzyste([2, 5, 8, 3, 1, 4, 7]))
```

### Zadanie 7 *(Trudniejsze)*
> Napisz program, który uporządkuje niemalejąco tablicę liczb, wykorzystując algorytm sortowania przez wstawianie. Miejsce do wstawienia elementu program powinien znajdować metodą przeszukiwania binarnego. *(Uwaga: Przesunięcie elementów nadal będzie liniowe).*

```python
def wyszukiwanie_binarne(A, szukana, lewy, prawy):
    while lewy <= prawy:
        srodek = (lewy + prawy) // 2
        if A[srodek] <= szukana:
            lewy = srodek + 1
        else:
            prawy = srodek - 1
    return lewy

def sortowanie_wstawianie_binarne(A):
    n = len(A)
    for i in range(1, n):
        pom = A[i]
        poz = wyszukiwanie_binarne(A, pom, 0, i - 1)
        j = i - 1
        while j >= poz:
            A[j + 1] = A[j]
            j -= 1
        A[poz] = pom
    return A

print("Zad 7:", sortowanie_wstawianie_binarne([6, 4, 9, 1, 5, 2, 8]))
```