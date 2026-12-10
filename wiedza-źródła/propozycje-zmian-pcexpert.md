# Propozycje zmian na stronie pcexpert.com.pl

Analiza z 9 grudnia 2026. Niczego na stronie ani w repo nie zmieniano, to wyłącznie lista propozycji.

## Podstawa analizy

**Wersja strony:** `origin/main` repozytorium `mtobiasz/pcexpert`, commit `bf37af50` z 9.12.2026 („Blog: Luka w Exchange Server…”).

**Stan repo:** `/opt/pcexpert` jest na tym samym commicie co `origin/main`, więc nie było czego pobierać. Katalog roboczy ma jednak nierozwiązany konflikt w `claude/marketing/log-zmian.md` i zmiany w poczekalni z innej pracy, dlatego czytana była czysta kopia `origin/main` w katalogu tymczasowym.

**Dane źródłowe:** oba pliki z `/opt/sprzedaz`:
- `formula-oferta.md` (Formuła OFERTA: Obietnica, Fundament, Emocje, Ryzyko, Turbo, Akcja, do tego sekwencja ceny i „przyznaj się do wady”),
- `5-poziomow-swiadomosci-kreacje.md` (5 poziomów świadomości klienta).

**Przejrzane podstrony:** strona główna, `/cennik/`, `/darmowa-konsultacja/`, `/outsourcing-it-wroclaw/`, `/it-dla-biur-rachunkowych/`, `/opinia/`.

---

## Co proponuję, od najważniejszego

### 1. Przekreślone ceny bez powodu

**Gdzie:** strona główna, cennik, outsourcing.

**Co jest teraz:** „Poprzednio 799 zł → 499 zł”, „Poprzednio 1299 zł → 999 zł”, „Poprzednio 190 zł → 160 zł”. Przekreślenia wiszą bez daty i bez uzasadnienia.

**Dlaczego to problem:** materiał wprost nazywa to rabatem „z sufitu” („Rabat bez powodu sugeruje, że normalna cena była z sufitu”) i wieczną promocją („Promocja »tylko dziś«, która wisi czwarty tydzień”). Klienci to wyczuwają, a takie zagrywki palą zaufanie.

**Propozycja:** jedno z dwojga:
- dopisać prawdziwy powód i termin (wzór z materiału: deadline + limit + prawdziwy powód, np. „Biorę trzy wdrożenia w miesiącu, bo przy czwartym siada jakość”),
- albo usunąć przekreślenia i zostawić samą cenę.

### 2. Brak opinii klientów na stronie

**Co jest teraz:** jest tylko podstrona `/opinia/` z prośbą o wystawienie opinii w Google. Na stronie głównej, w cenniku i na outsourcingu słowo „opinia” pojawia się wyłącznie w linkach do tej podstrony. Nie ma cytatów, oceny ani referencji. Liczby „129 obsługiwanych firm” i „2339 zrealizowanych projektów” nie mają żadnego potwierdzenia.

**Dlaczego to problem:** klient, który już zna ofertę i się waha (poziom 4, „świadomy produktu”), potrzebuje dowodu społecznego: „musi zobaczyć, że inni ludzie tacy jak on już to kupili i są zadowoleni”.

**Propozycja:** 3 cytaty z Google z oceną na stronie głównej, w cenniku i na stronach docelowych Google Ads. Ta sama pozycja jest już zapisana jako „do zrobienia” w `oferta/UWAGI.md` dla szablonu oferty.

### 3. Brak jakiejkolwiek gwarancji

**Co jest teraz:** na stronie głównej, w cenniku i na outsourcingu słowo „gwarancja” nie pada ani razu (w `content.js` występuje tylko w kontekście gwarancji na sprzęt). Nie ma też okresu próbnego ani warunków wypowiedzenia umowy.

**Dlaczego to problem:** litera R. Jeśli całe ryzyko leży po stronie klienta, przekonać go może tylko niska cena. Typowe ryzyka klienta obsługi IT to zawód („poprzedni informatyk”), uzależnienie od jednej osoby i chaos przy zmianie.

**Propozycja:** nazwać to, co już robicie (gwarancja ma mieć nazwę mówiącą, czego dotyczy):
- **„Hasła i dokumentacja są Twoje”**: odpowiada na obawę przed uzależnieniem od informatyka. Treść już jest na stronie („dokumentację i hasła prowadzimy tak, żeby firma nie była zależna od jednej osoby”), brakuje nazwy i wyeksponowania.
- **„Audyt przed podpisaniem umowy”**: darmowy audyt już jest i jest to „oferta miękka” (klient najpierw testuje), ale ginie jako jeden z ośmiu punktów pakietu.
- **Warunki umowy:** okres wypowiedzenia i brak umowy na czas określony, jeśli tak jest.

### 4. Nagłówek strony głównej opisuje usługę, a nie obiecuje zmiany

**Co jest teraz:** H1 „Obsługa informatyczna firm” i akapit „PCExpert to wrocławska firma informatyczna, która od ponad 17 lat zajmuje się obsługą IT firm…”. To opis, nie obietnica (litera O: „pierwsze opisuje usługę, drugie obiecuje spokój”).

**Co działa dobrze:** strony branżowe. `/it-dla-biur-rachunkowych/` ma H1 „Księgowość nie może czekać na informatyka” i język klienta („Do 20. ZUS, do 25. VAT i JPK”).

**Propozycja:** zostawić frazę SEO w tytule strony i nadtytule, a w nagłówku dać jedną obietnicę językiem klienta, np. wokół „telefon odbiera informatyk” (to sformułowanie już jest na stronach pod Google Ads). Jedna obietnica, nie trzy.

### 5. Kolejność sekcji na stronie głównej

**Co jest teraz:** sekcja „Z czym firmy dzwonią do nas najczęściej” („Komputer nie działa albo działa wolno”, „Nie działa poczta”, „Informatyk odszedł i nikt nie zna haseł”) jest napisana językiem klienta, ale stoi dopiero za katalogiem 17 usług i za cennikiem.

**Propozycja:** przenieść ją zaraz pod nagłówek. Katalog usług („Administracja serwerami”, „Bazy danych”) to język firmy, a nie klienta, więc powinien iść niżej.

### 6. Pakiety to lista cech bez „po co mi to”

**Co jest teraz:** „1 serwer”, „Kopie zapasowe danych”, „Wsparcie Microsoft 365”, „Wsparcie w wykorzystaniu narzędzi AI”. Osiem punktów powtarza się w trzech pakietach, a różnią się tylko trzy wiersze (liczba komputerów, serwerów i godzin na miejscu).

**Dlaczego to problem:** litera F. Do każdego elementu trzeba dołożyć fakt i odpowiedź na „po co mi to?”. Element bez „po co” tylko robi szum.

**Propozycja:**
- dopisać do każdego punktu krótką korzyść, tak jak na stronie outsourcingu („Pilnujemy aktualizacji, kopii i uprawnień, żeby serwer nie zatrzymał pracy całego biura”);
- wyróżnić trzy wiersze, którymi pakiety faktycznie się różnią;
- wyjaśnić „+ AI” w nazwie planu jako nazwany dodatek (litera T: bonus z nazwą, wartością i powodem), np. zasady korzystania z AI w firmie;
- dla trzech najważniejszych korzyści dopisać piętro obrazowe i emocjonalne (litera E), w czasie teraźniejszym i w drugiej osobie.

### 7. Cena bez kontekstu

**Co jest teraz:** cena pada jako goła liczba. Sekcja „Abonament czy informatyk na etacie?” nie ma żadnej liczby poza „od 499 zł”.

**Propozycja:** dane ze strony wystarczą do uczciwego porównania (kroki 5 i 6 sekwencji ceny):
- 499 zł to ok. 100 zł za komputer miesięcznie, czyli ok. 23 zł za dzień roboczy;
- same 3 godziny na miejscu w Planie Expert kosztowałyby jednorazowo 480 zł (3 × 160 zł), a pakiet obejmuje jeszcze pomoc zdalną, kopie i Microsoft 365;
- w porównaniu z etatem warto podać choć rząd wielkości kosztu etatu.

### 8. Niespójność czasu reakcji

**Co jest teraz:** strona główna mówi „Czas reakcji do 15 min”, a FAQ i outsourcing „Czas reakcji zapisujemy w umowie (SLA)”. Formularze obiecują z kolei „oddzwaniamy do 1 godziny”.

**Propozycja:** ustalić jedną wersję i stosować ją wszędzie. Jeśli 15 minut jest prawdziwe i da się je zapisać w umowie, to jest gotowy materiał na nazwaną gwarancję z punktu 3.

### 9. Blog na stronie głównej

**Co jest teraz:** w HTML strony głównej są 102 wpisy blogowe (plik ma 224 KB). Nie sprawdzałem w przeglądarce, ile z nich faktycznie widać.

**Propozycja:** 3–6 najnowszych i link do bloga. Blog obsługuje poziomy 1 i 2 (nieświadomi i świadomi problemu), a strona główna powinna prowadzić do oferty.

### 10. Do testu, nie na pewno

- **Formularz „dobierz pakiet w 3 pytaniach”** (liczba komputerów, serwer, co sprawia kłopot) obok obecnego „zostaw numer”. To połączenie bonusu pod wymówkę „nie wiem, który pakiet” z ofertą kwalifikowaną. Nie zamiast krótkiego formularza, tylko jako drugi wariant, bo formularz „zostaw numer” dopiero co trafił na strony pod Google Ads i warto najpierw zobaczyć jego wyniki.
- **Jedna szczera wada**, np. godziny pracy pon.–pt. 7:00–18:00 podane wprost jako ograniczenie („jeśli potrzebujesz informatyka w nocy i w weekendy, to nie my”).

---

## Jak to się ma do 5 poziomów świadomości

| Poziom | Co jest na stronie | Czego brakuje |
|---|---|---|
| 1. Nieświadomi problemu | Blog (ponad 100 wpisów o bezpieczeństwie, awariach, AI) | Nic, ten poziom jest obsłużony |
| 2. Świadomi problemu | Sekcja „Z czym firmy dzwonią”, strony branżowe | Sekcja jest za nisko na stronie głównej (punkt 5) |
| 3. Świadomi rozwiązania | „Abonament czy etat”, proces w 4 krokach | Liczby w porównaniu (punkt 7), obietnica w nagłówku (punkt 4) |
| 4. Świadomi produktu | Cennik, FAQ | Opinie (punkt 2), gwarancje (punkt 3), powód ceny (punkt 1) |
| 5. Najbardziej świadomi | Podstrona `/opinia/` | Poza stroną: oferta dla obecnych klientów (np. dodatkowe usługi) |

Największa luka jest na poziomie 4, czyli tam, gdzie klient jest najbliżej decyzji.

---

## Czego potrzeba przed wdrożeniem

- **Punkt 1:** czy 799 zł i 1299 zł to były realne ceny i czy obecne mają termin.
- **Punkt 2:** które opinie z Google można zacytować.
- **Punkt 3:** jaki jest okres wypowiedzenia i co faktycznie da się zagwarantować.
- **Punkt 8:** która wersja czasu reakcji jest prawdziwa.

Punkty 4, 5, 6, 7 i 9 da się zrobić z tego, co już jest na stronie.
