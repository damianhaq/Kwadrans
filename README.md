# 🚪 [Nazwa robocza] — Aplikacja randkowa zaprojektowana, by tracić użytkowników

> **Status:** Koncepcja & Specyfikacja MVP (po audycie luk logicznych)  
> **Model:** Non-profit & Open Source (docelowo PWA — bez sklepów Apple/Google na start)  
> **Miasto pilotażowe:** Poznań (24–35 lat, próg startowy: 250–300 osób)  
> **Główna metryka sukcesu:** Liczba kont, które zniknęły z bazy, bo ludzie się odnaleźli.

---

## 🎯 Manifest — dlaczego ten projekt powstaje?

Dzisiejszy rynek aplikacji randkowych jest zepsuty nie przez brak technologii, lecz przez **konflikt interesów wpisany w model biznesowy**. Komercyjne platformy zarabiają na subskrypcjach, boostach i czasie spędzonym przed ekranem. Jeśli połączą dwie osoby w tydzień, tracą dwóch płacących klientów.

Ten projekt wywraca założenie do góry nogami. Jest budowany jako **narzędzie użyteczności publicznej (jak Wikipedia czy Signal)** — bez reklam, paywalli, ciemnych wzorców (dark patterns) i inwestorów oczekujących wzrostu retencji. Jedynym celem systemu jest jak najskuteczniejsze wyprowadzenie ludzi z aplikacji do prawdziwego życia.

---

## 📉 Główna metryka: Globalny Licznik Utraconych Kont

Zamiast chwalić się milionami uwięzionych w bazie profili, strona główna projektu eksponuje jedną liczbę: **ile kont aplikacja już straciła**.

### Zasady anty-ściemowe (jak naliczamy +2)
* **Obustronne potwierdzenie (okno 7 dni):** Gdy pierwsza osoba przy usuwaniu konta wskaże, że odchodzi razem ze sparowaną wcześniej osobą, licznik jeszcze nie drga. Druga osoba otrzymuje dyskretne potwierdzenie. Jeśli nie potwierdzi w ciągu 7 dni — pierwsze konto po prostu znika, bez podbijania statystyk.
* **30-dniowa hibernacja (filtr „jednej udanej kawy”):** Po obustronnym potwierdzeniu oba konta przechodzą w 30-dniowe uśpienie. Globalny licznik rośnie o `+2` dopiero po 30 dniach nieobecności obu stron.
* **Kontekst czasowy:** W trakcie pilotażu na stronie głównej widoczny jest pasek postępu do startu (np. *248/300 osób gotowych na Niedzielę Zero*), a po starcie licznik utraconych kont wraz z datą uruchomienia projektu.

---

## 🔐 Weryfikacja tożsamości i minimalizacja danych (MVP)

Zasada **jeden człowiek = jedno konto** w wariancie tanim, realnym dla małego projektu w Polsce i bezpiecznym pod kątem RODO (bez integracji z mObywatelem na starcie):

1. **Bramka z kodem zaproszenia:** Zapobiega kosztownemu spamowaniu SMS-ami przez boty; kod zużywa się atomowo dopiero po pomyślnej weryfikacji.
2. **Polski numer komórkowy (`+48`) + ślepy skrót HMAC w RAM:**
   * Polskie karty SIM są rejestrowane na PESEL, co na starcie odcina zagraniczne farmy botów (z dodatkową blokadą numerów VoIP/stacjonarnych).
   * Serwer przetwarza surowy numer wyłącznie w pamięci RAM: liczy jednokierunkowy skrót `HMAC-SHA256(numer, PEPPER)` z tajnym kluczem przechowywanym poza bazą danych, wysyła 6-cyfrowy kod OTP (ważny 5 minut, max 3 próby w Redisie) i **natychmiast usuwa surowy numer z pamięci**.
   * W bazie danych zapisywany jest wyłącznie `phoneHash` — pozwala to wykrywać multikonta, pilnować banów i odzyskiwać konto na nowym telefonie, nie przechowując numerów telefonów.
3. **Passkeys (WebAuthn) na co dzień:** Zaraz po rejestracji użytkownik podpina logowanie odciskiem palca / twarzą w telefonie, dzięki czemu projekt nie ponosi kosztów SMS przy kolejnych logowaniach.
4. **Profil anty-iluzoryczny bez pułapek biometrii:**
   * **1 surowe zdjęcie** wykonane na żywo aparatem wewnątrz aplikacji (WebRTC, bez możliwości wgrania starej fotki z galerii), odświeżane co 6 miesięcy. Serwer automatycznie usuwa metadane EXIF (w tym GPS). Zdjęcie służy wyłącznie ludziom — **brak skanowania twarzy i biometrii** (unikanie art. 9 RODO).
   * **20-sekundowa notatka głosowa** (z podpowiedziami tematu na ekranie).
   * **Twarde filtry życiowe w tle** (wiek, dystans, palenie, stosunek do dzieci, cel relacji) — sprzeczności odsiewane są obustronnie, zanim ktokolwiek się zobaczy.
5. **Ścieżka rozwoju (po pilotażu):** Opcjonalna, darmowa weryfikacja czipu **e-Dowodu / paszportu przez NFC** (standard ICAO 9303) w pamięci RAM jako złoty standard dla osób bez zaproszenia.

---

## ⚖️ Śluza 1:1 i system zaproszeń (Web of Trust)

Aby uniknąć patologii znanej z komercyjnych aplikacji (zalew jednej płci i ucieczka drugiej), aplikacja działa jak przejrzysty zawór proporcji:

* **Jawna śluza 55:45:** Każdy z zaproszeniem może od razu założyć profil, ale wejście z przedpokoju (`WAITLIST`) do aktywnej sali losowań (`ACTIVE`) następuje falami z zachowaniem maksymalnej proporcji ok. 55:45. Oczekujący widzą uczciwy, jawny licznik swojej pozycji w kolejce.
* **Liczenie wyłącznie aktywnych graczy:** Śluza bierze pod uwagę wyłącznie osoby biorące udział w losowaniach z **ostatnich 2 niedziel**. Konta na dłuższej pauzie nie zatykają slotów proporcji (a po powrocie wchodzą z powrotem bez kolejki).
* **Priorytetowe zaproszenia „pod prąd” (z bezpiecznikiem):** Każdy zweryfikowany użytkownik dostaje na start 3 kody zaproszeń. Zaproszenie osoby z płci aktualnie deficytowej pozwala obojgu przeskoczyć kolejkę — **ale bonus odpala się dopiero wtedy, gdy zaproszona osoba dokończy profil (zdjęcie + głos) i weźmie udział w swoim pierwszym niedzielnym rzucie** (blokada nadużyć typu „rejestracja zajętej znajomej na minutę”).
* **Odpowiedzialność w łańcuchu:** Jeśli zaproszone osoby dostają bany lub notoryczne zamrożenia za ghosting, kranik z nowymi kodami dla zapraszającego zostaje zakręcony.

---

## 🗓️ Rytm tygodnia i silnik dopasowań

Koniec z całodobowym swipowaniem. Aplikacja działa w spokojnym, przewidywalnym cyklu tygodniowym:

| Czas | Zdarzenie | Jak to działa |
|---|---|---|
| **Pt 18:00 – Nd 12:00** | **Okno check-inu** | Jednym kliknięciem potwierdzasz: *„Wchodzę w ten tydzień”* lub *„Pauza”*. Wyklucza parowanie z osobami na wyjeździe lub chorymi. |
| **Nd 12:00** | **Diagnostyka filtrów (Prewencja)** | Dopiero po zamknięciu listy obecności silnik robi próbny skan sali. Jeśli czyjeś twarde filtry pasują do zbyt małej liczby osób, dostaje ostrzeżenie z 7-godzinnym zapasem na ewentualną korektę przed rzutem. |
| **Nd 19:00** | **Niedzielny Rzut Główny** | Otwartoźródłowy silnik buduje ważony graf obustronnej kompatybilności i rozdaje po **1 mocnym dopasowaniu**. |
| **Nd 19:00 – Pn 18:00** | **23-godzinny zegar decyzyjny** | Obie strony odsłuchują głos i klikają *„Otwórz rozmowę”* lub *„Nie tym razem”*. Brak obustronnej decyzji do Pn 18:00 zamyka parę neutralnym komunikatem (zero wiszenia w próżni). |
| **Pn 19:00** | **Poniedziałkowa Dogrywka** | Drugie, mniejsze losowanie wyłącznie na **wolnej ławce rezerwowych** (pechowcy z niedzieli oraz osoby, które kliknęły „Tak”, ale druga strona nie odpowiedziała lub odrzuciła parę). |

### Logika silnika dopasowań (Open Source)
* **Priorytet za pustą niedzielę (gwarancja kolejki):** Osoby, które tydzień temu nie dostały pary mimo rozsądnych filtrów, otrzymują ogromną wagę priorytetową i są parowane w pierwszej kolejności.
* **Heurystyka niedoboru (MRV):** Wśród pozostałych system paruje najpierw osoby mające **najmniej pasujących kandydatów** w grafie, aby użytkownik z 20 opcjami nie „zjadł” jedynej pasującej pary komuś z 1 opcją.
* **Miękkie dopasowanie:** Waga krawędzi uwzględnia wspólne tagi/pasje (Indeks Jaccarda), zbliżenie wiekowe, lekki bonus za potwierdzone wcześniej spotkania na żywo oraz drobny czynnik losowy przy remisach.

---

## 💬 Higiena rozmowy i spotkania na żywo

* **Limit 2 aktywnych wątków:** Nie dostaniesz kolejnego dopasowania, dopóki nie zwolnisz slotu (zamknięcie wątku lub przejście do spotkania).
* **Dwa stany rozmowy:**
  1. **`Ustalamy`:** Działa automatyczne zamknięcie po **48 godzinach ciszy** oraz twardy sufit **7 dni na umówienie spotkania** (eliminacja niekończącego się pisania bez chęci wyjścia z domu).
  2. **`Umówieni`:** Po wspólnym zatwierdzeniu terminu i przybliżonej okolicy spotkania licznik 48 godzin ciszy **pauzuje się** aż do dnia kawy (czat nie skasuje się sam przed randką).
* **Przycisk „Zakończ z klasą”:** Pozwala bezboleśnie zamknąć wątek jednym kliknięciem z uprzejmym, ludzkim komunikatem zamiast znikania bez słowa.
* **Zero przymusowego timera na randce (bezpieczeństwo przede wszystkim):** Aplikacja **nie wymusza** wysiedzenia określonego czasu przy stoliku. Każdy ma prawo wstać po 3 minutach bez żadnych kar, jeśli czuje się niekomfortowo.
* **Prywatna weryfikacja obecności (bez śledzenia GPS):**
  * **Start spotkania:** Pasywny „uścisk dłoni” telefonów przez **Bluetooth Low Energy (BLE)** (jednorazowy zaszyfrowany token pary). Plan awaryjny: krótki, rotujący **4-cyfrowy kod PIN / QR** wpisywany przy stoliku na przełamanie lodów.
  * **Darmowe odwołanie:** Zawsze widoczny na górze czatu przycisk *„Odwołaj / przełóż”* — użyty do 3 godzin przed spotkaniem nie wiąże się z żadną karą.
  * **Protokół sporu („kto kogo wystawił”):** Przycisk zgłoszenia nieobecności aktywuje się 10 minut po umówionej godzinie i wykonuje **lokalnie na telefonie dwa ciche sprawdzenia GPS w odstępie 10 minut** w promieniu ok. 150 m od ustalonego punktu (blokada „przejazdu tramwajem obok kawiarni”). Na serwer trafia wyłącznie wartość logiczna `dotarł: prawda/fałsz` — zero historii lokalizacji.
* **Czas jako waluta odpowiedzialności:** Zniknięcie bez słowa lub potwierdzone niepojawienie się na umówionym spotkaniu skutkuje **14-dniowym zamrożeniem zweryfikowanego konta**.
* **Prywatny feedback bez „gwiazdek z Ubera”:** Brak publicznych ocen. Po spotkaniu system pyta prywatnie o spójność profilu z rzeczywistością; powtarzające się sygnały (np. nieaktualne zdjęcie) skutkują cichą prośbą o aktualizację fotki.

---

## 🛡️ Rejestr załatanych luk logicznych (Audit Log)

| Wykryta luka / przypadek brzegowy | Wdrożona poprawka architektoniczna |
|---|---|
| **1. Fałszywy alarm filtrów w sobotę o 19:01** | Zastąpienie jednego momentu oknem check-inu (pt 18:00 – nd 12:00); diagnostyka zbyt wąskich filtrów uruchamia się dopiero w niedzielę o 12:00. |
| **2. Puste obietnice o „6 wolnych osobach” o 20:00** | Rozdzielenie diagnostyki: w niedzielę wieczorem liczymy wyłącznie wolną ławkę rezerwowych na poniedziałkową dogrywkę, albo uczciwie wskazujemy wzrost puli na kolejną niedzielę. |
| **3. Czyściec po rzucie (jednostronne milczenie)** | Twardy zegar 23h na decyzję (do pn 18:00); osoba, która kliknęła „Tak” i została zignorowana, automatycznie trafia z priorytetem na poniedziałkową dogrywkę o 19:00. |
| **4. Kasowanie czatu przed umówioną randką i „ping-pong co 47h”** | Wprowadzenie dwóch stanów czatu: `Ustalamy` (48h ciszy / max 7 dni) oraz `Umówieni` (pauza licznika ciszy do terminu spotkania). |
| **5. Przejazd tramwajem obok kawiarni przy sporze GPS** | Dwa lokalne sprawdzenia bliskości w odstępie 10 minut po czasie startu + zawsze widoczny przycisk bezkarnego odwołania (do 3h przed). |
| **6. Pauzujące konta zatykające śluzę 1:1** | Śluza przelicza proporcje wyłącznie na podstawie osób aktywnych w ostatnich 2 niedzielnych rzutach. |
| **7. Przekręt na „zajętą znajomą” w zaproszeniach** | Bonus ominięcia kolejki aktywuje się dopiero po ukończeniu pełnego profilu przez zaproszoną osobę i jej udziale w pierwszym rzucie. |

---

## 🚀 Strategia zimnego startu (Pilotaż: Poznań), budżet i prawo

### Napełnianie basenu przed Niedzielą Zero
* **Wąska grupa pilotażowa:** Poznań + 20 km, wiek 24–35 lat. Losowania startują dopiero po zebraniu **250–300 zweryfikowanych osób** (ok. 125–150 na płeć), co nawet po odrzuceniu 75% puli przez twarde filtry daje każdemu ponad 30 kompatybilnych kandydatów na start.
* **Kanały rozsiewu za 0 zł:** Brak publikacji na technicznych forach/grupach IT na starcie (ryzyko zatkania śluzy). Start od „Kręgu Zero” (30–40 znajomych z naciskiem na kobiety), poznańskich miejsc offline (szkoły tańca, ścianki wspinaczkowe, grupy biegowe, planszówki, koła naukowe UAM/UEP/UMP) oraz minimalistycznych czarno-białych wlepek z kodem QR w kawiarniach specialty (Jeżyce, Łazarz, Wilda).

### Szacunkowy koszt MVP (300 osób, wersja PWA)
* **Domena `.pl`:** ok. 15–20 zł za pierwszy rok (SSL darmowy).
* **Mały serwer VPS w Europie (aplikacja + baza + zdjęcia/audio < 200 MB):** ok. 20–30 zł / mies.
* **Bramka SMS (ok. 10 gr / SMS, tylko przy rejestracji):** ok. 40–50 zł jednorazowego doładowania.
* **Opłaty sklepów Apple / Google:** 0 zł (aplikacja webowa PWA dodawana do ekranu głównego).
* **Łącznie:** ok. **60–70 zł na start** i **25–35 zł miesięcznie**.

### Aspekty prawne i finansowanie
* **Etap pilotażu (0 zł przychodu):** Projekt uruchamiany hobbystycznie przez osobę prywatną — **dobrowolne datki („kawa za wyjście”) pozostają wyłączone**, aby uniknąć kwestii podatkowych i działalności gospodarczej.
* **4 podstawy RODO i bezpieczeństwa prawnego:**
  1. Prosta, ludzka Polityka Prywatności (z danymi administratora, dedykowanym mailem i jasnym cyklem kasowania danych).
  2. Zwięzły Regulamin (18+, zasady blokad, brak odpowiedzialności twórcy za zachowania w świecie realnym, ścieżka zgłaszania nadużyć).
  3. **Osobny, dobrowolny checkbox zgody** na przetwarzanie preferowanej płci wyłącznie w celu dopasowania (ochrona w zakresie danych szczególnej kategorii / orientacji).
  4. Zaakceptowane elektroniczne umowy powierzenia przetwarzania danych (DPA) u dostawcy serwera i bramki SMS (wybór bramki obsługującej osoby fizyczne bez NIP).
* **Etap rozwoju (po pilotażu):** Rejestracja bezpłatnego **stowarzyszenia zwykłego** (min. 3 osoby) z własnym kontem i NIP — otwiera to drogę do jawnego modelu datków w stylu Wikipedii oraz ewentualnych integracji z instytucjami.

---

## 🚧 Backlog / Kolejne kroki w repozytorium

- [ ] **Nazwa i licencja:** Wybór finalnej nazwy projektu i licencji Open Source (rekomendowana `AGPL-3.0`, aby nikt nie mógł zamknąć kodu za paywallem).
- [ ] **Schemat bazy danych (`docs/schema.sql`):** Zaprojektowanie tabel dla użytkowników (`phoneHash`, statusy śluzy), łańcucha zaproszeń, dwóch stanów czatu, spotkań i 30-dniowej hibernacji licznika.
- [ ] **Silnik dopasowań (`src/matching/`):** Implementacja pełnego harmonogramu (okno check-inu, diagnostyka o 12:00, rzut główny o 19:00, dogrywka w poniedziałek) + symulacja Monte Carlo dla 300 fikcyjnych kont.
- [ ] **Warstwa Auth (`src/auth/`):** Implementacja przepływu `SMS -> HMAC w RAM -> Redis OTP -> Passkeys (WebAuthn)` oraz przechwytywania zdjęcia przez WebRTC z czyszczeniem EXIF (`sharp`).
- [ ] **Dokumenty i Copy (`docs/legal/`, `docs/copy.md`):** Szkic regulaminu, polityki prywatności, treści na stronę startową oraz projekt czarno-białych wlepek do poznańskich kawiarni.
- [ ] **Analiza „efektu bumerangu”:** Decyzja, czy powrót pary po ponad 30 dniach cofa globalny licznik, czy raportujemy osobną statystykę trwałości wyjść po 6 miesiącach.

---

*Dokument roboczy stanowiący pełną bazę koncepcyjną pod dalsze prace projektowe i wdrożeniowe.*
