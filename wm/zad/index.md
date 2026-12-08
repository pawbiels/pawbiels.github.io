---
pagetitle: "Zadania"
header-includes:
  - |
    <link rel="icon" href="/css/favicon.ico">
---

<main>

# Zadania WM <!-- omit in toc -->

[**Wstecz**](../)

_wersja 08.12.2026_

- [Zakres kolokwium nr 1](#zakres-kolokwium-nr-1)
  - [Ramy statycznie wyznaczalne](#ramy-statycznie-wyznaczalne)
- [Zakres kolokwium nr 2](#zakres-kolokwium-nr-2)
  - [Ściskanie i rozciąganie](#ściskanie-i-rozciąganie)
  - [Zginanie](#zginanie)
    - [Wzory](#wzory)
    - [Geometryczne momenty bezwładności](#geometryczne-momenty-bezwładności)
    - [Zginanie proste](#zginanie-proste)
    - [Zginanie ukośne](#zginanie-ukośne)
    - [Zginanie z siłą normalną](#zginanie-z-siłą-normalną)
- [Zakres kolokwium nr 3](#zakres-kolokwium-nr-3)
  - [Skręcanie](#skręcanie)


## Zakres kolokwium nr 1

### Ramy statycznie wyznaczalne

Wyznacz wykresy sił wewnętrznych N, T, M w poniższych ramach obciążonych siłami skupionymi. Sprawdź równowagę sił wewnętrznych w narożnikach lub węzłach.

<img class="svg" src="./rama01.svg" alt="Rama 1">

<img class="svg" src="./rama02.svg" alt="Rama 2">

Uwaga: Przypomnieć o dodaniu przykładów przed kolokwium poprawkowym xD

## Zakres kolokwium nr 2

### Ściskanie i rozciąganie

### Zginanie

#### Wzory

Centralne momenty bezwładności prostokąta:

$$ I_{y\text{C}} = \frac{bh^3}{12} $$
$$ I_{z\text{C}} = \frac{hb^3}{12} $$

Centralne momenty bezwładności koła:

$$ I_{y\text{C}} = I_{z\text{C}} = \frac{\pi R^4}{4} $$

Momenty bezwładności figury względem osi odsuniętych od środka ciężkości figury:

$$ I_y = I_{y\text{C}} + Az_\text{C}^2 $$
$$ I_z = I_{z\text{C}} + Ay_\text{C}^2 $$

Rozkład naprężeń normalnych w przekroju przy zginaniu ukośnym z siłą normalną:

$$ \sigma(y,z) = \frac{N_x}{A} + \frac{M_y}{I_y}z - \frac{M_z}{I_z}y $$

**Uwaga!** W poniższych przykładach ze zginaniem musisz właściwie zinterpretować znak momentu zginającego na podstawie zwrotu wektora w płaszczyźnie przekroju na rysunku.

#### Geometryczne momenty bezwładności

Wyznacz charakterystyki geometryczne poniższych przekrojów:
- pole powierzchni przekroju poprzecznego,
- położenie środka ciężkości,
- geometryczne momenty bezwładności względem głównych osi bezwładności _y_ i _z_.

<img class="svg" src="./przekroj01.svg" alt="Przekrój 1">

<img class="svg" src="./przekroj02.svg" alt="Przekrój 2">

<img class="svg" src="./przekroj03.svg" alt="Przekrój 3">

<img class="svg" src="./przekroj04.svg" alt="Przekrój 4">

#### Zginanie proste

Wyznacz rozkład naprężeń normalnych w przekrojach obciążonych momentem zginającym względem jednej z osi głównych.

<img class="svg" src="./zginanieProste01.svg" alt="">

#### Zginanie ukośne

Wyznacz rozkład naprężeń normalnych w przekrojach obciążonych momentem zginającym względem obydwu osi głównych.

<img class="svg" src="./zginanieUkosne01.svg" alt="">

#### Zginanie z siłą normalną

Wyznacz rozkład naprężeń normalnych w przekrojach obciążonych momentem lub momentami zginającymi oraz siłą normalną.

<img class="svg" src="./zginanieWszystko01.svg" alt="">

## Zakres kolokwium nr 3

### Skręcanie

Dla prętów o przekrojach kołowych lub rur okrągłych:

$$ \tau(\rho)= \frac{M_x}{I_x} \rho $$

Dla prętów o przekrojach cienkościennych otwartych:

$$ \tau(t) = \frac{M_x}{I_\text{S}} t $$

$$ I_\text{S} = \frac{\sum ht^3}{3} $$

Dla prętów o przekrojach cienkościennych zamkniętych:

$$ \tau(t) = \frac{M_x}{2 A t} $$

$$ I_\text{S} = \frac{4 A^2}{\sum h/t } $$

</main>