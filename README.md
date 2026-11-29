# [Nazwa Projektu] — Etyczna aplikacja randkowa non-profit (Pilot: Poznań)

**Aplikacja randkowa stworzona po to, żebyś jak najszybciej ją usunął.**  
Zero reklam. Zero abonamentów. Zero uzależniającego przesuwania profili. Otwarty kod na licencji AGPL-3.0.

---

### Szybka nawigacja po repozytorium

* [Część 1: O co w tym chodzi (dla ludzi)](#część-1-dla-ludzi--o-co-w-tym-chodzi)
* [Część 2: Specyfikacja techniczna i architektura (dla twórcy i programistów)](#część-2-dokumentacja-techniczna--punkt-odniesienia)
* [Aktualna logika aplikacji — interaktywny podgląd i symulacja w Stately Studio](https://editor.stately.ai/m/BCC5pLpjRESx6eKEoGMZug)
* [Graf przepływu w formacie Mermaid (widok bezpośrednio na GitHubie)](./FLOW.md)
* [Interaktywna mapa wszystkich ścieżek (plik HTML do otwarcia w przeglądarce)](./flow.html)
* [Licencja AGPL-3.0](./LICENSE)

*(Pod linkiem do Stately Studio można na żywo podejrzeć i przeklikać aktualną logikę całego systemu. Upewnij się też, że pliki `FLOW.md` oraz `flow.html` leżą w głównym folderze repozytorium obok `README.md`.)*

---

# Część 1: Dla ludzi — o co w tym chodzi

Dzisiejsze aplikacje randkowe mają jedną fundamentalną wadę w swoim modelu biznesowym: **zarabiają pieniądze tylko wtedy, kiedy jesteś samotny**. Jeśli znajdziesz kogoś wartościowego i usuniesz aplikację, firma traci klienta. Dlatego komercyjne platformy projektuje się jak kasyna — z nieskończonym przewijaniem, płatnymi pakietami widoczności i algorytmami, które dawkują uwagę tak, żebyś wracał codziennie.

Ten projekt odwraca te zasady do góry nogami. Jest tworzony hobbystycznie, non-profit (utrzymywany wyłącznie z dobrowolnych datków na serwer) i jako otwarte oprogramowanie. Naszą jedyną miarą sukcesu na stronie startowej nie jest liczba aktywnych użytkowników, lecz **Globalny Licznik Utraconych Kont** — czyli liczba osób, które naprawdę się poznały i wspólnie zamknęły swoje profile.

## Jak to działa w 6 prostych krokach

1. **Wchodzisz przez zaproszenie.** Na starcie aplikacja działa lokalnie w Poznaniu i jest zamknięta na kody od znajomych. Dzięki temu w środku nie ma botów, masowego spamu ani przypadkowych profili.
2. **Prosty, prawdziwy profil.** Zamiast dziesięciu wyretuszowanych zdjęć z wakacji robisz jedno naturalne zdjęcie na żywo z aparatu oraz nagrywasz 20 sekund swojego głosu. Głos i naturalna twarz mówią o człowieku więcej niż najdłuższy opis.
3. **Uczciwa kolejka 1:1 (Śluza).** Jeśli w danym momencie w aplikacji jest duża przewaga jednej płci, nowi użytkownicy czekają w jawnej kolejce z widocznym numerem. Zapobiega to sytuacji z typowych aplikacji, gdzie na sali jest pięćdziesięciu mężczyzn i pięć kobiet.
4. **Jedna niedziela, jedno mocne dopasowanie.** Od poniedziałku do piątku aplikacja jest cicha — niczego nie przewijasz i nie tracisz czasu. W weekend potwierdzasz jednym kliknięciem, że masz w tym tygodniu czas na kawę, a w niedzielę o 19:00 dostajesz maksymalnie jedną, najlepiej dopasowaną osobę.
5. **Spokojna decyzja bez presji.** Masz pełne 48 godzin (od niedzieli 19:00 do wtorku 19:00), żeby w spokoju odsłuchać głos i zdecydować, czy otwierasz rozmowę. Jeśli obie osoby powiedzą „Tak”, od razu otwiera się czat. Jeśli nie — we wtorek wieczorem karta zamyka się neutralnym komunikatem, bez przykrego poczucia natychmiastowego odrzucenia.
6. **Krótki czat, prawdziwa kawa.** Czat nie służy do wielotygodniowego pisania, tylko do szybkiego umówienia spotkania w kawiarni. Możesz prowadzić maksymalnie dwie rozmowy naraz, żeby każda osoba dostawała realną uwagę.

## Tygodniowy rytm aplikacji

| Kiedy | Co się dzieje | Po co to jest |
|---|---|---|
| **Pn – Pt 18:00** | Błoga cisza | Zero przewijania i uzależniania. Skupiasz się na życiu lub obecnej rozmowie. |
| **Pt 18:00 – Nd 12:00** | Okno check-inu | Jednym kliknięciem potwierdzasz: „Wchodzę” albo „Pauza”. Nikt nie trafia na osoby na urlopie czy chore. |
| **Nd 12:00 – Nd 19:00** | Cicha diagnostyka | System sprawdza, czy twoje filtry wieku lub odległości nie są zbyt wąskie, i daje 7 godzin na ewentualną poprawkę. |
| **Nd 19:00** | Niedzielny Rzut | Otwarty algorytm dobiera po 1 mocnej parze. Jeśli dla kogoś zabrakło pary, dostaje priorytet numer jeden na kolejną niedzielę. |
| **Nd 19:00 – Wt 19:00** | 48 godzin na decyzję | Tajne głosowanie. Oboje klikacie „Tak” — czat otwiera się od razu. W przeciwnym razie para wygasa neutralnie we wtorek. |

## Pomysły

* **Zero zarabiania na samotności.** Brak paywalli, brak płatnych wyróżnień profilu, brak reklam i brak sprzedaży danych.
* **Podpowiedzi tylko w liczbach, nie w wartościach.** Niedzielna diagnostyka może zasugerować korektę wyłącznie przedziału wieku albo promienia kilometrów — nigdy nie namawia do zmiany twardych granic życiowych (np. podejścia do dzieci czy palenia).
* **Brak „drugiej ligi” i dogrywek.** Świadoma rezygnacja z poniedziałkowego dobierania resztek, żeby nikt nie czuł się jak osoba z ławki rezerwowych. Każdy wchodzi z równą szansą w kolejną niedzielę.
* **Neutralne zamykanie odmów.** Odrzucenia nie przychodzą po minucie jak zatrzaśnięcie drzwi przed nosem — zbiorcze, neutralne zamknięcie po 48 godzinach oszczędza niepotrzebnych ciosów w samoocenę.
* **48 godzin dla ludzi poza biurowym grafikiem.** Dwie pełne doby na decyzję dają równe szanse osobom pracującym na długich zmianach i dyżurach.
* **Prywatność zaszyta w działaniu aplikacji.** Brak przechowywania numeru telefonu, brak śledzenia lokalizacji w tle i logowanie przez Passkey (odcisk palca lub twarz, które nigdy nie opuszczają telefonu).

## Licencja i otwartość

Kod projektu jest dostępny na licencji **AGPL-3.0**. W prostym tłumaczeniu oznacza to tarczę ochronną: każdy może zajrzeć do kodu i sprawdzić, czy algorytm jest uczciwy, ale żadna korporacja nie może po cichu skopiować tej aplikacji, dokleić do niej płatnych abonamentów i zamknąć zmian na własnym serwerze.

---

# Część 2: Dokumentacja techniczna — punkt odniesienia

Ta sekcja stanowi pełną specyfikację logiki, bezpieczeństwa i maszyn stanów ustaloną przed wdrożeniem MVP. Wszystkie decyzje architektoniczne wynikają z założeń: **minimalizacja danych (RODO)**, **minimalizacja kosztów serwera i SMS** oraz **odporność na nadużycia i przypadki brzegowe**.

## 1. Architektura i założenia technologiczne

* **Format klienta:** PWA (Progressive Web App) w lekkim, czystym stacku (Vanilla HTML/CSS/JS lub minimalistyczny frontend). Pozwala całkowicie ominąć prowizje, opłaty deweloperskie i arbitralną cenzurę Apple App Store oraz Google Play.
* **Hosting i backend:** Pojedynczy, niedrogi serwer VPS (koszt rzędu 20–30 zł/mies.), relacyjna baza danych (**PostgreSQL** lub **SQLite** na start) oraz **Redis** dla krótkotrwałych tokenów OTP (TTL 5 minut) i operacji w pamięci.
* **Status prawny:** Projekt hobbystyczny, niekomercyjny (brak przychodu z działalności; dobrowolne datki wyłącznie na utrzymanie infrastruktury). Zgodność z RODO realizowana przez zasadę *Privacy by Design* i minimalizację gromadzonych danych.
* **Wizualizacja i testowanie logiki:**
  * **Aktualna logika systemu na żywo (Stately Studio / XState):** [podejrzyj i przetestuj wszystkie stany pod tym linkiem](https://editor.stately.ai/m/BCC5pLpjRESx6eKEoGMZug) — rozbicie na 3 równoległe tory (`CyklTygodniowy`, `CzatSlot1`, `CzatSlot2`).
  * Interaktywna mapa stanów: [`./flow.html`](./flow.html)
  * Diagramy tekstowe na GitHuba: [`./FLOW.md`](./FLOW.md)

## 2. Bezpieczeństwo, tożsamość i RODO

### Bramka wejścia (dwie ścieżki na ekranie startowym)
Ekran startowy wyświetla krótki opis pomysłu, globalny licznik utraconych kont oraz dokładnie dwa przyciski: **`Mam kod zaproszenia`** (rejestracja) oraz **`Już mam konto`** (logowanie).

### Rejestracja i ochrona portfela (RAM-only + HMAC)
1. **Sprawdzenie kodu przed SMS:** System najpierw weryfikuje ważność jednorazowego kodu zaproszenia, zanim uruchomi płatną bramkę SMS (ochrona przed botami i drenowaniem budżetu).
2. **Przetwarzanie numeru wyłącznie w RAM:** Numer telefonu nigdy nie trafia do logów ani bazy danych. W pamięci RAM wyliczany jest nieodwracalny skrót `HMAC-SHA256(numer, SECRET_PEPPER)` (gdzie `SECRET_PEPPER` przechowywany jest wyłącznie w zmiennych środowiskowych poza bazą).
3. **Jednorazowy kod OTP:** 6-cyfrowy kod SMS zapisywany jest w Redisie z czasem życia **5 minut** i limitem **maksymalnie 3 prób**. Po poprawnej weryfikacji surowy numer jest natychmiast usuwany z RAM, a w bazie zapisywany jest wyłącznie skrót `phoneHash`.
4. **Utworzenie Passkey (WebAuthn):** Bezpośrednio po weryfikacji SMS urządzenie generuje parę kluczy kryptograficznych (klucz prywatny w bezpiecznym module urządzenia, klucz publiczny na serwerze). Kolejne logowania kosztują **0 zł** i są z natury odporne na phishing (klucz jest powiązany z domeną).
5. **Zgody RODO (3 osobne checkboxy):** (a) potwierdzenie ukończenia 18 lat, (b) akceptacja regulaminu i polityki prywatności, (c) wyraźna zgoda na przetwarzanie danych o preferencjach płci (dane szczególnej kategorii wg art. 9 RODO).
6. **Media bez metadanych:** Zdjęcie profilowe robione jest na żywo z kamery przez WebRTC (brak wgrywania starych zdjęć z galerii), a backend automatycznie czyści wszystkie metadane **EXIF/GPS** przed zapisem. Głosówka ma sztywny limit 20 sekund.

### Logowanie powracające, odzyskiwanie i Router Powrotu
* **Standardowe logowanie:** Wyzwanie kryptograficzne (challenge-response) przez Passkey za 0 zł.
* **Odzyskiwanie na nowym urządzeniu:** Użytkownik podaje numer -> serwer liczy `HMAC-SHA256` w RAM -> znajduje istniejący `phoneHash` -> wysyła 1 awaryjny SMS -> usuwa stary klucz publiczny i podpina nowy Passkey.
* **Router Powrotu:** Po autoryzacji serwer kieruje użytkownika dokładnie do jego zapisanego stanu:
  * `PrzedpokojSluza` (nadal w kolejce),
  * `AktywnyWSystemie` (normalny dostęp),
  * `Zamrozenie14Dni` (aktywna kara na nowe rzuty),
  * `BanPermanentny` (odmowa dostępu),
  * **Przerwanie hibernacji:** jeśli konto było w trakcie 30-dniowej hibernacji pary, logowanie natychmiast przerywa hibernację, **anuluje planowane `+2` do globalnego licznika** i przywraca konto do aktywnej puli.

## 3. Śluza proporcji 1:1 (`PrzedpokojSluza`)

* **Liczenie aktywnej puli:** Proporcje płci nie są liczone ze wszystkich kont w bazie, lecz wyłącznie z użytkowników **aktywnych w ostatnich 2 niedzielach**. Osoby na pauzie dłuższej niż 2 tygodnie nie blokują miejsc w śluzie.
* **Transparentność:** Użytkownik w przedpokoju widzi realne statystyki aktywnej puli oraz swoje miejsce w kolejce. W dowolnym momencie może się wylogować lub usunąć konto (RODO).
* **System 3 zaproszeń z łatką anty-oszustwową:** Każda osoba w kolejce otrzymuje 3 kody zaproszeń. Zaproszenie osoby płci deficytowej pozwala obojgu przeskoczyć kolejkę, ale **dopiero w momencie, gdy zaproszona osoba dokończy pełny profil i faktycznie wejdzie do swojego pierwszego niedzielnego rzutu** (eliminuje rejestrowanie fikcyjnych kont znajomych „na chwilę”).

## 4. Cykl tygodniowy i algorytm dopasowań

* **Brak poniedziałkowej dogrywki:** Usunięta świadomie na etapie audytu etycznego, by nie dzielić ludzi na pierwszą i drugą kategorię.
* **Check-in (Pt 18:00 – Nd 12:00):** Wymagane jawne potwierdzenie gotowości na dany tydzień. Brak reakcji do Nd 12:00 automatycznie wyklucza z bieżącego rzutu bez kar.
* **Diagnostyka filtrów (Nd 12:00 – Nd 19:00):** Próbny skan wyłącznie na zamkniętej liście obecności. Ostrzeżenie o zbyt wąskiej puli dotyczy **wyłącznie filtrów numerycznych (wiek, promień km)** — nigdy wartości życiowych.
* **Niedzielny Rzut (Nd 19:00):** Otwartoźródłowy silnik buduje ważony graf obustronnej kompatybilności (twarde filtry jako krawędzie dopuszczalne, wspólne pasje i preferencje jako wagi) i przydziela maksymalnie 1 parę na osobę.
* **Pusta niedziela:** Uczciwy komunikat o braku mocnego dopasowania w tym tygodniu + przyznanie flagi **Priorytet #1** na kolejne losowanie.
* **Okno decyzyjne 48h (Nd 19:00 – Wt 19:00):**
  * Obustronne „Tak” -> natychmiastowe otwarcie czatu w pierwszym wolnym slocie (Slot 1 lub Slot 2).
  * Jednostronne „Nie” -> ukrywane przed drugą stroną aż do Wtorku 19:00 (bufor godności), po czym para zamyka się neutralnym komunikatem identycznym jak przy braku odpowiedzi.
  * 2 kolejne zignorowane rzuty po potwierdzonym check-inie -> automatyczne, bezkarne przełączenie konta w stan `PauzaUzytkownika`.

## 5. Równoległy model 2 slotów czatu i pełny cykl życia rozmowy

Wnętrze aplikacji (`AktywnyWSystemie`) działa jako **maszyna równoległa o 3 niezależnych torach**: `CyklTygodniowy`, `CzatSlot1` oraz `CzatSlot2`.

### Zasada limitu 2 slotów (Blokada 3. niedzieli)
* W jedną niedzielę użytkownik otrzymuje maksymalnie 1 parę. Dwa równoległe czaty powstają wyłącznie przez nałożenie się dwóch kolejnych niedziel (np. gdy kawa z Niedzieli #1 jest umówiona za 10 dni).
* **Automatyczny hamulec (Blokada 2/2):** Gdy oba sloty (`2/2`) są zajęte, `CyklTygodniowy` automatycznie przechodzi w stan `BlokadaTrzeciejNiedzieli` i blokuje wejście w kolejne losowanie. W sekundzie zwolnienia dowolnego slotu blokada znika samoczynnie.

### Cztery etapy życia pojedynczego slotu czatu
1. **`Ustalamy` (dogadywanie terminu):**
   * Zegar bezczynności: **48 godzin pełnej ciszy** automatycznie zamyka czat.
   * Twardy limit etapu: **maksymalnie 7 dni** na ustalenie daty spotkania (chroni przed wiecznym pisaniem bez spotkania).
   * Przycisk **`Zakończ z klasą`**: natychmiastowe, uprzejme zamknięcie wątku i zwolnienie slotu.
2. **`Umówieni` (zaklepana kawa):**
   * Po obustronnym zatwierdzeniu daty, godziny i okolicy **oba zegary (48h i 7 dni) zostają zapauzowane**.
   * Darmowe odwołanie lub przełożenie możliwe jest do **3 godzin przed terminem** (zero kar).
   * **Weryfikacja przy stoliku:** Obie osoby wpisują na żywo krótki, 4-cyfrowy kod powitania -> przejście do `PoSpotkaniu`.
   * **Protokół sporu (No-show):** Odblokowuje się 10 minut po czasie spotkania. Zamiast śledzenia po stronie serwera, telefon wykonuje lokalnie **2 sprawdzenia GPS w odstępie 10 minut** w promieniu 150 m od ustalonej okolicy (zabezpieczenie przed oszustwem „przejazd tramwajem obok lokalu”). Potwierdzone wystawienie zamyka sporny czat i nakłada na sprawcę **`Zamrozenie14Dni`** wyłącznie na torze `CyklTygodniowy` — **nie zamyka** ewentualnego drugiego, uczciwie prowadzonego czatu w drugim slocie.
3. **`PoSpotkaniu` (po kawie):**
   * Brak presji 48h — naturalne przejście do spotkań w świecie rzeczywistym (często przeniesienie na komunikatory zewnętrzne).
   * Dostępne akcje: `Nie zaskoczyło` (zwolnienie slotu) lub `Wychodzimy stąd razem`.
4. **`PrzegladPo14Dniach` (łatka przeciw „Czatom-Zombie”):**
   * Wyzwalany po **14 dniach kompletnej ciszy** w stanie `PoSpotkaniu`.
   * Dyskretne pytanie z 3 wyborami: (1) *Wciąż się spotykamy* (reset na kolejne 14 dni + sugestia włączenia pauzy), (2) *Zwalniam miejsce* (ciche zamknięcie bez niezręcznego powiadomienia dla drugiej strony), (3) *To jest to — zamykamy konta razem* (start procedury `+2`).
   * **Auto-archiwizacja:** Ignorowanie przeglądu przez kolejne **7 dni** (21 dni ciszy łącznie) automatycznie archiwizuje wątek i odblokowuje slot.

## 6. Zamykanie kont, Hibernacja 30 dni i stany końcowe

| Stan końcowy / przejściowy | Mechanizm i warunek wejścia | Wpływ na dane i licznik |
|---|---|---|
| **`CzekaNaPotwierdzenie7Dni`** | Podwójny uścisk dłoni: pierwsza osoba klika „Wychodzimy razem”, druga ma 7 dni na prywatne potwierdzenie. | Brak potwierdzenia w 7 dni -> konto inicjatora trafia do `KontoUsunieteSolo` (zero nabijania licznika). |
| **`Hibernacja30Dni`** | Obie strony potwierdziły wspólne wyjście. Konta znikają z puli na 30 dni kwarantanny. | Powrót którejkolwiek osoby przed upływem 30 dni przerywa hibernację i anuluje `+2`. |
| **`UsunieteLicznikPlus2`** | Minęło pełne 30 dni hibernacji bez powrotu obu stron. | Trwałe skasowanie wszystkich danych pary; Globalny Licznik Utraconych Kont rośnie o **`+2`**. |
| **`KontoUsunieteSolo`** | Samodzielne usunięcie konta w dowolnym momencie (prawo RODO). | Natychmiastowe, trwałe usunięcie danych i zamknięcie otwartych wątków; licznik bez zmian. |
| **`BanPermanentny`** | Potwierdzone zgłoszenie poważnego nadużycia (nękanie, spam, oszustwo). | Usunięcie profilu; w bazie pozostaje wyłącznie zablokowany `phoneHash`, by uniemożliwić powrót z tym samym numerem. |

## 7. Granice MVP (Pilot w Poznaniu)

Aby dowieźć pierwszą działającą wersję bez przeinwestowania czasu, sztywno rozdzielamy zakres prac:

* **Wchodzi do MVP (v1.0):** PWA w przeglądarce, rejestracja kodem zaproszenia + SMS (RAM HMAC) + Passkey, surowe zdjęcie WebRTC + 20s głosówki, Śluza 1:1, cykl weekendowy (check-in, diagnostyka wieku/km, niedzielny rzut, 48h okno), 2 sloty czatu (Ustalamy, Umówieni, 4-cyfrowy kod przy stoliku, PoSpotkaniu, cichy przegląd 14 dni), protokół sporu GPS, 30-dniowa hibernacja i licznik `+2`.
* **Świadomie wycięte (na v2.0 lub nigdy):** Natywne aplikacje iOS/Android w sklepach, potwierdzanie spotkań przez NFC, zaawansowany czat (wysyłanie zdjęć, GIF-ów, reakcji), obsługa wielu miast przed zweryfikowaniem działania algorytmu w Poznaniu.

## 8. Mapa drogowa projektu

* [x] Definicja założeń, modelu non-profit i licencji AGPL-3.0
* [x] Audyt luk bezpieczeństwa, prywatności (RAM HMAC, Passkey, RODO) i psychologii (48h, czat-zombie, brak dogrywki)
* [x] Interaktywna mapa przepływu (`flow.html`), diagramy Mermaid (`FLOW.md`) oraz żywa maszyna stanów w [Stately Studio](https://editor.stately.ai/m/BCC5pLpjRESx6eKEoGMZug)
* [ ] Projekt schematu relacyjnej bazy danych (tabele, relacje, indeksy)
* [ ] Symulacja populacyjna (300 wirtualnych użytkowników w Poznaniu przez 52 niedziele — testy śluzy 1:1 i algorytmu ważonego)
* [ ] Implementacja backendu (auth SMS/Passkey, silnik niedzielnego rzutu, obsługa stanów czatu)
* [ ] Implementacja minimalistycznego frontendu PWA i testy pilotażowe w Poznaniu
