# 🚪 [Nazwa robocza] — Aplikacja randkowa zaprojektowana, by tracić użytkowników

> **Status:** Koncepcja / Burza mózgów  
> **Model:** Non-profit & Open Source  
> **Główna metryka sukcesu:** Liczba kont, które zniknęły z bazy, bo ludzie się odnaleźli.

---

## 🎯 Manifest — dlaczego ten projekt powstaje?

Dzisiejszy rynek aplikacji randkowych jest zepsuty nie przez brak technologii, lecz przez **konflikt interesów wpisany w model biznesowy**. Komercyjne platformy zarabiają na subskrypcjach, boostach i czasie spędzonym w ekranie. Jeśli połączą dwie osoby w tydzień, tracą dwóch płacących klientów.

Ten projekt wywraca założenie do góry nogami. Jest pomyślany jako **narzędzie użyteczności publicznej (jak Wikipedia czy Signal)** — bez reklam, paywalli, ciemnych wzorców (dark patterns) i inwestorów oczekujących wzrostu retencji. Jedynym celem systemu jest jak najskuteczniejsze wyprowadzenie ludzi z aplikacji do prawdziwego życia.

---

## 📉 Główna metryka: Globalny Licznik Utraconych Kont

Zamiast chwalić się milionami uwięzionych w bazie profili, strona główna projektu eksponuje jedną, brutalnie szczerą liczbę: **ile kont aplikacja już straciła**.

### Zasady działania licznika (żeby nikt nie uznał go za marketingową ściemę)
* **Obustronne potwierdzenie:** Licznik rośnie o `+2` wyłącznie wtedy, gdy **obie sparowane wcześniej osoby** przy usuwaniu konta wskażą, że odchodzą z aplikacji razem.
* **30-dniowa hibernacja (filtr „jednej udanej kawy”):** Po kliknięciu pożegnania konta najpierw przechodzą w stan uśpienia. Licznik przeskakuje dopiero po 30 dniach nieobecności obu stron.
* **Kontekst czasowy:** Licznik jest pokazywany jawnie wraz z datą startu projektu (lub uruchamiany publicznie po przekroczeniu pierwszego sensownego progu), aby budować zaufanie tempem działania, a nie pustą liczbą na starcie.

---

## ⚙️ Kluczowe mechanizmy systemu

### 1. Jeden człowiek = jedno konto (śmierć botom bez kaucji)
* Rejestracja wymaga jednorazowej weryfikacji tożsamości (np. przez mObywatela / BankID / mechanizm oparty o Zero-Knowledge Proof).
* Aplikacja **nie przechowuje** imienia, nazwiska ani numeru PESEL — zapisuje wyłącznie jednokierunkowy skrót kryptograficzny potwierdzający: *unikalna, pełnoletnia osoba, rocznik X*.
* **Efekt:** Zero botów, zero scamerów, zero profili zapasowych i zero odejmowania sobie dekady z metryki.

### 2. Niedzielny rzut (koniec z jednorękim bandytą)
* Przez sześć dni w tygodniu aplikacja nie podsuwa żadnych nowych twarzy — brak bezmyślnego przewijania i uzależniania od dopaminy.
* Raz w tygodniu (np. w niedzielę o 19:00) jawny, otwartoźródłowy algorytm (oparty m.in. na problemie stabilnych małżeństw Gale’a–Shapleya i sprawiedliwej rotacji kolejki) dobiera **1–2 najmocniej dopasowane osoby** w okolicy.

### 3. Profil anty-iluzoryczny
Koniec z wyretuszowanymi fotkami sprzed pięciu lat i pustymi opisami:
* **1 surowe zdjęcie** wykonane aparatem wewnątrz aplikacji (bez filtrów, odświeżane cyklicznie co 6 miesięcy).
* **20-sekundowa notatka głosowa** — barwa głosu i sposób mówienia weryfikują wstępną chemię szybciej niż ściana tekstu.
* **Twarde filtry życiowe w tle** — stosunek do dzieci, palenie, chęć przeprowadzki, oczekiwany typ relacji, dystans. Sprzeczności są odsiewane automatycznie, zanim kogokolwiek zobaczysz.

### 4. Limit dwóch aktywnych wątków i kulturalne zamykanie drzwi
* Możesz prowadzić maksymalnie **2 otwarte rozmowy naraz**. Nie dostaniesz kolejnego niedzielnego dopasowania, dopóki nie zamkniesz przynajmniej jednej z nich lub nie przejdzie ona do spotkania na żywo.
* Wbudowany przycisk bezbolesnego zakończenia rozmowy wysyła drugiej stronie normalny, kulturalny komunikat pożegnalny.
* Brak odpowiedzi przez 48 godzin automatycznie zamyka wątek (koniec z kolekcjonowaniem par „na zapas”).

### 5. Czas jako waluta odpowiedzialności (zamiast pieniędzy)
* Skoro każdy ma tylko jedno zweryfikowane konto, nie trzeba podpinać kart płatniczych ani pobierać kaucji, żeby zwalczać brak szacunku.
* Kulturalne odwołanie spotkania z wyprzedzeniem = zero konsekwencji.
* Zniknięcie bez słowa w trakcie umawiania lub niepojawienie się na umówionym spotkaniu = **automatyczne 14-dniowe zamrożenie konta**, którego nie da się obejść założeniem nowego profilu.

### 6. Prywatna pętla zwrotna zamiast „gwiazdek z Ubera”
* Brak publicznych ocen użytkowników (zero dystopijnych rankingów).
* Po spotkaniu system pyta prywatnie o dwie rzeczy widoczne tylko dla silnika dopasowań: spójność profilu z rzeczywistością oraz powód ewentualnego braku dalszego ciągu.
* Jeśli kilka osób z rzędu zgłosi nieaktualne zdjęcie, aplikacja po cichu prosi użytkownika o odświeżenie fotki — bez publicznego piętnowania.

---

## ⚖️ Czym to się różni od rynku?

| Obszar | Klasyczne apki (Tinder / Badoo) | Ten projekt (Non-profit) |
| :--- | :--- | :--- |
| **Cel istnienia** | Maksymalizacja czasu w aplikacji i ARPU | Jak najszybsze usunięcie konta przez parę |
| **Główna metryka** | Liczba aktywnych użytkowników i subskrybentów | **Globalny licznik utraconych kont** |
| **Wiarygodność bazy** | Boty, profile-zombie, łowcy obserwujących | 1 człowiek = 1 konto (kryptograficzna weryfikacja) |
| **Mechanika wyboru** | Nieskończone swipowanie 24/7 | 1–2 dopasowania w tygodniu (niedzielny rzut) |
| **Walka z ghostingiem** | Brak (pełna bezkarność) | Limit 2 rozmów + 14-dniowy cooldown za wystawianie |
| **Algorytm** | Czarna skrzynka faworyzująca płacących | Open Source, jawne zasady kolejkowania |

---

## 💸 Finansowanie i architektura kosztów

Brak ciężkiego wideo, reklam, działów marketingu i presji funduszy VC sprawia, że koszt serwerów dla tekstu, pojedynczych zdjęć i krótkiego audio pozostaje bardzo niski.

* **Model Wikipedii:** Zero abonamentów i mikropłatności w trakcie korzystania.
* **Dobrowolna „kawa za wyjście”:** Dopiero w momencie usuwania konta po znalezieniu pary aplikacja wyświetla jedno, całkowicie opcjonalne pytanie: *„Udało się? Jeśli chcesz, dorzuć równowartość kawy na serwery dla kolejnych osób”*.
* Pełna jawność finansowa (publiczny licznik kosztów serwerów i otrzymanych darowizn).

---

## 🚧 Otwarte pytania i rzeczy do rozkminienia (Backlog)

Ta sekcja służy do dalszych prac koncepcyjnych w repozytorium:

- [ ] **Tożsamość i prywatność (Legal/Tech):** Jak technicznie i zgodnie z RODO spiąć anonimową weryfikację pełnoletności i unikalności konta (np. mObywatel, OpenID, Zero-Knowledge Proofs, eIDAS 2.0)?
- [ ] **Algorytm i nierównowaga płci:** Jak zaprojektować sprawiedliwą kolejkę w niedzielnym rzucie, aby nikt nie czekał tygodniami w próżni, ale też nie dostawał słabych dopasowań na siłę?
- [ ] **Zimny start bez budżetu:** Jak zebrać pierwszą krytyczną masę użytkowników w jednym mieście testowym (np. listy oczekujących, uruchamianie dopiero po osiągnięciu sensownych proporcji w danej grupie wiekowej)?
- [ ] **Efekt bumerangu w liczniku:** Czy powrót pary po kilku miesiącach powinien cofać globalny licznik, czy licznik powinien mierzyć po prostu potwierdzone 30-dniowe wyjścia (z osobną statystyką trwałości po pół roku)?
- [ ] **Weryfikacja „no-show”:** Jak zabezpieczyć system przed złośliwym zgłaszaniem nieobecności przez urażoną stronę (np. wymóg kilku niezależnych sygnałów zanim zadziała zamrożenie)?
- [ ] **UX ekranu pożegnalnego:** Jak zaprojektować moment usuwania konta we dwójkę, żeby był autentyczny, prosty i naturalnie zachęcał do polecania apki znajomym?
- [ ] **Nazwa i licencja:** Wybór finalnej nazwy projektu oraz licencji Open Source (np. `AGPL-3.0`, aby nikt nie mógł skopiować kodu i zamknąć go za paywallem).

---

*Dokument roboczy utworzony jako punkt wyjścia do dalszych prac nad architekturą i mechaniką produktu.*
