# Funkcje w języku C/C++
## Inżyniera oprogramowania
Optymalnym rozwiązaniem jest umieszczanie kodu źródłowego funkcji w osobnych plikach. Dzięki temu rozwiązaniu zyskujemy na skalowalności projektu. Daje to między innymi wymienione poniżej korzyści:
* możliwość wyodrębnienia kodu
* wykorzystanie kodu (dołączanie plików) do innych projektów
* łatwość utrzymania kodu

## Dodajemy do projektu dwa pliki:
* Functions.h
* Functions.cpp

W pierwszym pliku będziemy tworzyli deklaracje funkcji, w drugim ich implementacje.
Tak mogłaby wyglądać zawartość pliku Functions.h
```c++
#ifndef H_FUNCTIONS_SCI
#define H_FUNCTIONS_SCI

// tutaj będziemy umieszczali deklaracje funkcji

#endif//H_FUNCTIONS_SCI
```
a tak pliku Functions.cpp
```c++
#include "Functions.h"

// tutaj będziemy umieszczali implementacje funkcji
```
Należy zwrócić uwagę, że pliki posiadają dyrektywy. Dyrektywa zawarte w pierwszym pliku powodują zabezpiecza przed powtórnym dołączaniem do kodu binarnego deklaracji. Natomiast dyrektywa w drugim pliku to dołączenie pliku nagłówkowego **Functions.cpp**.

_Warto pamiętać o zasadach wymienionych poniżej:_
1. Plik nagłówkowy oraz plik implementacyjny powinny mieć taką samą nazwę, co jest to wygodne w utrzymaniu kodu
2. Nazwa pliku powinna być czytelna, odzwierciedlać jego zawartość
3. Do zapisu nazwy dyrektywy w pliku nagłówkowym powinniśmy stosować duże litery
4. Pamiętaj, żeby nigdy w swoich projektach (dotyczy to wszystkiego tego co sami deklarujemy), nie stosować polskich znaków diakrytycznych.
5. Warto zachować kolejność deklaracji w pliku nagłówkowym i implementacyjnym.
1. Bardzo ważne - bezwzględnie wymagam dokumentowania kodu. Sposób dokumentowania może być zgodny z tym, który wykorzystuję w omawianych tutaj rozwiązaniach.