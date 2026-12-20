# Zadanie: trener i symulator programowania tokarki HEIDENHAIN MANUALplus 4110

## 1. Kim jestem i czego chcę

Pracuję na co dzień jako tokarz CNC na tokarce ze sterowaniem **HEIDENHAIN MANUALplus 4110**, a sporadycznie na **MANUALplus 620**. Chcę nauczyć się samodzielnie programować te maszyny. Zbuduj mi aplikację, która udaje sterowanie 4110 i uczy mnie krok po kroku: mam naciskać takie same klawisze jak na maszynie i widzieć, co zrobi nóż.

Załączam podręcznik `aecb34.pdf`: „User Training MANUALplus 4110”, NC SW 507 807-xx, 9/2004, 164 strony, po angielsku. **To główne źródło prawdy o ekranach, klawiszach, cyklach i kolejności czynności.**

Chcę się nauczyć wszystkich czterech rzeczy:
1. konturów ICP,
2. cykli (tryb Nauczenie / Teach-in),
3. programowania DIN/ISO,
4. ustawiania maszyny: narzędzia, baza detalu, pomiar, korekcje.

Na mojej maszynie menu jest **po polsku**, więc cała aplikacja też ma być po polsku.

## 2. Zanim zaczniesz

1. Przeczytaj cały podręcznik, nie tylko spis treści. Jeśli nie widzisz pliku albo widzisz sam tekst bez rysunków, **powiedz mi o tym od razu**. Wymiary detali z rysunków podaję w punkcie 6.
2. Napisz krótko (do 15 zdań), jak rozumiesz zadanie, co zrobisz i czego nie jesteś w stanie zrobić.
3. Pytaj tylko o to, czego nie ustalisz z podręcznika ani z tego opisu, najwyżej 5 pytań naraz. Przy drobiazgach przyjmij rozsądne założenie, zapisz je i pracuj dalej.

Nie zgaduj po cichu. Jeśli czegoś nie ma w podręczniku (np. składni DIN albo polskich nazw softkeys), skorzystaj z oficjalnej dokumentacji Heidenhain, jeżeli masz do niej dostęp, i oznacz to w aplikacji i w README jako niepotwierdzone dla 4110.

## 3. Forma techniczna

- Aplikacja webowa w czystym HTML, CSS i JavaScript, rysowanie na canvas lub SVG.
- Działa **całkowicie bez internetu**: żadnych CDN, zewnętrznych czcionek, bibliotek z sieci ani telemetrii.
- Uruchamia się przez otwarcie `index.html` w Chrome (także z `file://`), bez serwera i bez budowania.
- Główne urządzenie: **tablet z Androidem 11, ekran 1920×1200, układ poziomy, obsługa palcem**. Obszar strony ma ok. 1097×686 px CSS i wszystko musi się w nim mieścić bez przewijania ekranu sterowania. Na komputerze ma działać także klawiatura (F1–F8 jako softkeys, cyfry, strzałki, Enter).
- Programy, kontury, narzędzia i postępy nauki zapisują się lokalnie i przetrwają zamknięcie aplikacji.

**Sposób oddania:**
- Jeśli masz dostęp do plików i terminala: utwórz projekt w swoim osobnym katalogu, nie ruszaj innych katalogów, uruchom i przetestuj aplikację. Jeśli masz Android SDK, zbuduj też APK (WebView, bez uprawnienia do internetu).
- Jeśli pracujesz tylko w oknie czatu: oddaj komplet plików do pobrania, a gdy to niemożliwe, kompletną treść każdego pliku wraz z nazwą. Przy długim kodzie podziel go na pliki i części; kończ każdą część informacją, co będzie w następnej. **Nie skracaj kodu** zapisami typu „reszta bez zmian” lub „tu dopisz”.

## 4. Co ma robić aplikacja

### 4.1. Wierny pulpit sterowania
- Ekran z wierszem trybów, wskazaniami X, Z, T, F, S, oknem roboczym i rzędem 8 softkeys pod ekranem.
- Menu 9-polowe odpowiadające klawiaturze numerycznej (7-8-9 u góry, 1-2-3 na dole).
- Klawiatura danych: cyfry, kropka, minus, strzałki, Menu, Process (tryb), Info, kasowanie, strona góra/dół, Enter, Store. Rozróżniaj Enter (zatwierdza pole) i Store (kończy wprowadzanie).
- Pulpit maszyny: cykl start/stop, wrzeciono, potwierdzenie zmiany narzędzia, override posuwu 0–100% i więcej, ruch ręczny osi z krokami 0,01 / 0,1 / 1 / 10 mm.

### 4.2. Funkcje sterowania
- **Ustawianie:** baza detalu (Z=0), strefa ochronna, punkt zmiany narzędzia, nastawianie T/S/F, pomiar narzędzia przez dotyk średnicy i czoła.
- **Narzędzia:** lista, dodawanie, edycja, kopiowanie; wymiary nastawcze, promień ostrza, kąt przystawienia, kąt płytki, korekcje DX/DZ, parametry skrawania.
- **Nauczenie:** tworzenie programu z cykli, edycja, kopiowanie i usuwanie cykli. Cykle: półwyrób, bieg szybki, najazd punktu zmiany, skrawanie wzdłuż i plan, obróbka ICP wzdłuż i plan, rowek i rowek ICP, gwint, wiercenie. Tam, gdzie przewiduje to sterowanie, przejście zgrubne i wykańczające.
- **Edytor ICP:** linie we wszystkich kierunkach, linie pod kątem, łuki (promień, środek), przejścia styczne, fazki, zaokrąglenia, podcięcie DIN 76, dodawanie zaokrągleń do gotowego konturu, odwracanie konturu. Elementy niepełne pozostają „nierozwiązane”, aż domknie je następny element. Gdy są dwa rozwiązania, wybieram jedno z nich.
- **Grafika:** tory narzędzia, ślad ostrza, obróbka z usuwaniem materiału, pojedynczy wiersz, powiększenie, ostrzeżenia.
- **Przebieg programu:** praca ciągła i pojedyncza, start od wybranego cyklu, korekcja narzędzia w trakcie pracy.
- **DIN:** edytor wierszy z podpowiedziami parametrów, sprawdzanie błędów z numerem wiersza, symulacja. Co najmniej G0, G1, G2, G3, G14, G20, G26, G40–G42, G80, G810, G820, G890, gwint, wiercenie, G95/G96/G97. Dodatkowo styl 620 DIN PLUS: segmenty programu i odwołania NS/NE.

### 4.3. Wirtualna maszyna, która naprawdę liczy
To jest najważniejsza część. Detal nie może być animacją ani gotowym obrazkiem.
- Materiał jest modelowany i usuwany zgodnie z **rzeczywistym kształtem ostrza** (promień, kąty płytki), także w otworze.
- Uwzględniaj kompensację promienia ostrza. Bez niej w DIN fazki i łuki mają wychodzić z błędem, tak jak w rzeczywistości.
- Wykrywaj materiał, którego nóż nie może zebrać, kolizję biegiem szybkim, najazd na uchwyt i przekroczenie strefy ochronnej.
- Gotowy detal mogę zmierzyć w dowolnym miejscu, a wynik wynika z modelu. Zła korekcja lub źle zmierzone narzędzie mają dać zły wymiar.

### 4.4. Nauka
- **Lekcje krok po kroku** wykonywane na symulatorze: polecenie, podświetlony następny klawisz, krótkie „dlaczego”, numer strony podręcznika. Program sprawdza, czy krok wykonano, i sam przechodzi dalej. Przycisk „Pokaż mi” wykonuje krok za mnie. Lekcje mają objąć cały podręcznik, w tym trzy detale z punktu 6, oraz podstawy DIN.
- **Zadania samodzielne:** rysunek z pełnymi wymiarami, piszę program dowolną metodą, a aplikacja porównuje obrobiony detal z rysunkiem i mówi, gdzie i o ile jest błąd.
- **Ściąga** (funkcje G, parametry cykli, wzory) i **quiz** z wyjaśnieniami.

## 5. Zasady, w których łatwo o błąd

- Wartości **X to średnice**. Dosuw P w cyklach zgrubnych jest na promień.
- Nóż jest **przed osią**: na ekranie X rośnie w dół, uchwyt jest po lewej, Z=0 na czole, w stronę uchwytu Z jest ujemne. Sprawdź na konkretnym przykładzie, że G2 i G3 nie są zamienione: przy toczeniu zewnętrznym w stronę uchwytu łuk wklęsły to G2, a wypukły to G3.
- Stała prędkość skrawania: n = 1000·v / (π·d), zawsze z ograniczeniem obrotów.
- Przy gwintowaniu override posuwu nie zmienia skoku.
- Gdy zmierzona średnica jest o 0,2 mm za duża, podręcznik każe wpisać korekcję DX = +0,2 i taki ma być kierunek działania.
- Podręcznik nie uczy programowania DIN. Nie twierdź, że składnia jest potwierdzona dla 4110, jeśli tego nie sprawdzisz.

## 6. Dane kontrolne: trzy detale z podręcznika

Kontury podaję w kolejności elementów ICP. Zaokrąglenia dotyczą naroża między sąsiednimi elementami. Przy niezgodności z podręcznikiem zgłoś mi ją.

**Narzędzia:** T1 zdzierak: promień ostrza 0,8, kąt przystawienia 93°, płytka 80°. T6 wykańczak: 0,4, 93°, 55°. T8 nóż do gwintów 60°. T10 nóż do rowków, szerokość 5 mm, promień 0,2. Punkt zmiany narzędzia ustaw daleko od detalu.

### 6.1. Trzpień gwintowany
- Pręt ø60, długość 100, naddatek czoła 1.
- Kontur: start X16 Z0 z fazką 1,5×45°; podcięcie gwintu DIN 76 do X20 Z−30 dla skoku 1,5; linia do X40 Z−35; linia do Z−55; zaokrąglenie R4; linia do X55 z fazką 2×45°; linia do Z−70; linia do X60.
- Zgrubnie: ICP wzdłuż, T1, start X60 Z4, P4, I0,3, K0,1, S200 m/min, F0,4. Na gotowo: T6, S220, F0,25.
- Gwint M16×1,5: T8, X16, Z4, Z2 −29, S600 obr/min.
- **Kontrola:** po T1 ma się pojawić ostrzeżenie o materiale resztkowym w podcięciu, bo płytka 80° tam nie wejdzie. Po T6 ma go nie być. Dno podcięcia: ø13,7.

### 6.2. Matryca
- Pręt ø95, długość 50, naddatek czoła 1.
- Kontur: start X95 Z−26; linia do X90; linia do Z−17; linia pod kątem 81,5° (bez punktu końcowego); łuk R7,5 o środku X0 Z−11,6; linia kończąca się w X4 Z0 pod kątem 5,5°. Potem zaokrąglenia kolejnych naroży: R1, R3,5, R2,5, R1.
- Zgrubnie: ICP plan, T1, start X95 Z4, P4, I0,3, K0,1. Na gotowo: odwrócony kontur, ICP wzdłuż, T6.
- **Kontrola (przed zaokrągleniem):** linia 81,5° przechodzi w łuk w X14,994 Z−11,395, a łuk w linię 5,5° w X4,868 Z−4,506.

### 6.3. Rolka kształtowa
- Pręt ø60, długość 75, naddatek czoła 1.
- Kontur: start X60 Z0; linia do Z−5; styczny łuk wypukły R5 (bez punktu końcowego); linia pod kątem 6° kończąca się w X49,5 Z−32; linia do X35 Z−34; linia do Z−45; linia do X60 Z−49; linia do Z−51. Potem R1,5 w pięciu narożach, zaczynając od przejścia łuku R5 w linię 6°.
- Cykl: rowek ICP radialnie, T10, start X62 Z2, I0,2, K0,2, S120, F0,2, zgrubnie i na gotowo.
- **Kontrola (przed zaokrągleniem):** łuk R5 kończy się w X54,222 Z−9,532.

## 7. Kiedy uznam pracę za skończoną

1. Aplikacja otwiera się bez internetu i bez błędów w konsoli.
2. Każdy z trzech detali da się zaprogramować od zera samymi klawiszami symulatora, bez gotowca.
3. Po obróbce na gotowo średnice zgadzają się z konturem z tolerancją 0,02 mm, bez kolizji, a punkty kontrolne z punktu 6 się zgadzają.
4. Przez każdą lekcję da się przejść od początku do końca.
5. Ocena zadań zalicza poprawny detal, a odrzuca surowy pręt i detal za gruby o 0,3 mm.
6. Na ekranie 1097×686 nic się nie ucina ani nie nachodzi na siebie, a klawisze da się trafić palcem.
7. Nie ma martwych przycisków. Funkcja niezrobiona jest wyszarzona i mówi, że jej nie ma.

Sprawdź to testami, a nie na oko. Obliczenia geometrii i usuwania materiału oddziel od interfejsu, aby dało się je testować osobno. **Jeśli nie możesz czegoś uruchomić, napisz wprost, że to niesprawdzone.** Nie pisz, że coś działa, jeśli tego nie wykonano.

## 8. Kolejność pracy

Gdy nie zmieścisz się w całości, najpierw skończ wcześniejsze punkty, zamiast robić wszystko po trochu:
1. geometria konturów, model materiału i testy na trzech detalach,
2. pulpit, narzędzia, Nauczenie, ICP, grafika i przebieg programu,
3. lekcje z podręcznika,
4. ustawianie i pomiar, DIN, styl 620,
5. zadania, ściąga, quiz.

Po każdym etapie aplikacja ma się dać uruchomić.

## 9. Co oddać na koniec

- komplet plików aplikacji i testów,
- krótkie README po polsku: jak uruchomić, co działa, czego nie ma,
- raport: co sprawdzono i z jakim wynikiem, czego nie sprawdzono, jakie założenia przyjęto i co jest niepotwierdzone dla 4110,
- listę tego, w czym mogę pomóc (np. zdjęcia ekranów, programy z maszyny).

Pisz do mnie po polsku, prosto i konkretnie. Znam się na toczeniu, nie na programowaniu komputerów. To program do nauki: umieść w nim ostrzeżenie, żeby nie przenosić programów na prawdziwą maszynę bez sprawdzenia.
