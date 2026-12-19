# Ewolucja mioglobiny u ssaków nurkujących

**Analiza filogenetyczna białka MB i zmian jego ładunku powierzchniowego u linii wodnych**

Autorzy: Zofia Sikorska, Anastasiya Pautarak


## Spis treści

1. [Wstęp](#1-wstęp)
2. [Pytania badawcze i hipotezy](#2-pytania-badawcze-i-hipotezy)
3. [Czego oczekujemy](#3-czego-oczekujemy)
4. [Dane](#4-dane) 
5. [Metody](#5-metody)
6. [Wyniki](#6-wyniki)
7. [Dyskusja](#7-dyskusja)
8. [Literatura](#8-literatura)

---

## 1. Wstęp

### Mioglobina i nurkowanie

Mioglobina (MB) to niewielkie białko mięśni szkieletowych i sercowych, zbudowane z jednego łańcucha
polipeptydowego (153 reszty) i jednej grupy hemowej.
Magazynuje tlen w mięśniach, a pierwsza struktura przestrzenna jakiegokolwiek białka, którą określono
metodami krystalografii, to właśnie mioglobina kaszalota.

Ssaki nurkujące (walenie, foki, wydry, bobry) pozostają pod wodą długo, więc potrzebują dużych zapasów
tlenu w mięśniach. Cały zapas zależy w dużej mierze od stężenia mioglobiny w mięśniu.
U waleni stężenie mioglobiny jest 10–20 razy większe niż u ich lądowych przodków,
które rozdzieliły się od nich około 50 mln lat temu.

### Dlaczego ładunek białka ma znaczenie

Wysokie stężenie białka w komórce grozi jego agregacją. Według Mircety i in. rozwiązaniem, które
wyewoluowało niezależnie w wielu liniach wodnych, jest **zwiększenie dodatniego ładunku powierzchniowego
mioglobiny**. Cząsteczki o jednoimiennym ładunku odpychają się, więc mogą być upakowane gęściej bez
łączenia się ze sobą. Autorzy rekonstruowali sekwencje przodków na drzewie 130 gatunków ssaków
i pokazali, że ładunek rośnie w liniach wodnych i półwodnych, a jego wartość pozwala szacować
maksymalne stężenie mioglobiny w mięśniach.

### Cel projektu

Chcemy sprawdzić, czy to, co opisali
Mirceta i in., daje się odtworzyć w analizie filogenetycznej przeprowadzonej w Pythonie, i jakie konkretne
zmiany w sekwencji temu towarzyszą. Wykorzystujemy do tego:

- sekwencje białkowe MB z kilkudziesięciu gatunków ssaków (walenie, płetwonogie, syreny, gatunki półwodne i lądowe)
  oraz kurę jako grupę zewnętrzną,
- drzewa filogenetyczne (największej wiarygodności i neighbor-joining) z oceną wsparcia węzłów (bootstrap),
- analizę konserwatywności reszt i ich lokalizacji w strukturze 1MBN (mioglobina kaszalota),
- sekwencje przodków waleni i płetwonogich, zmiany na ich gałęziach i datowanie węzłów,
- porównanie topologii drzewa MB z drzewem drugiego genu (cytochrom b, CYTB) jako przybliżeniem drzewa gatunków.

---

## 2. Pytania badawcze i hipotezy

| | Pytanie | Hipoteza robocza |
|---|---|---|
| **P1** | Czy drzewo MB odzwierciedla pokrewieństwo gatunków, czy styl życia? | **H1:** topologia podąża za taksonomią. Konwergencja jest zbyt subtelna, żeby zmienić układ drzewa. |
| **P2** | Czy ładunek netto MB rośnie ze stopniem związania z wodą? | **H2:** lądowe < półwodne < nurkujące. |
| **P3** | Które reszty zmieniły się na gałęziach waleni i płetwonogich i czy to te same pozycje? | **H3:** na obu gałęziach część zmian zwiększa ładunek dodatni. Konwergencja dotyczy ładunku, niekoniecznie tych samych podstawień. |
| **P4** | Które reszty są konserwatywne i gdzie leżą w strukturze? | **H4:** reszty konserwatywne skupiają się wokół hemu i w rdzeniu białka, a zmienność w obrębie powierzchni. |
| **P5** | Kiedy w ewolucji pojawiły się te zmiany? | **H5:** wzrost ładunku zbiega się z wejściem linii do wody. |
| **P6** | Czy gatunki wodne odbiegają położeniem w drzewie MB od drzewa gatunków (CYTB)? | **H6:** niezgodności dotyczą głównie słabo wspartych węzłów. Ewentualnie przesunięte gatunki wodne byłyby śladem konwergencji. |

---

## 3. Czego oczekujemy


| Hipoteza | Co by ją potwierdziło | Co by ją obaliło |
|---|---|---|
| **H1** | Walenie, płetwonogie i naczelne tworzą klady zgodne z taksonomią. Gatunki nurkujące nie grupują się razem niezależnie od pokrewieństwa. | Wspólny klad niespokrewnionych gatunków wodnych o wysokim bootstrapie. |
| **H2** | Dodatnia, istotna korelacja ładunku ze stylem życia i wyższe mediany ładunku u gatunków wodnych. | Brak korelacji albo lądowe z ładunkiem takim jak nurkujące. |
| **H3** | Na gałęziach przodków kladów wodnych pojawiają się podstawienia dodające ładunek dodatni (K, R) lub usuwające ujemny (D, E). | Zmiany o ładunku neutralnym lub przeciwnym. |
| **H4** | Reszty w pełni konserwatywne leżą przy hemie. | Konserwatywne reszty rozproszone losowo albo głównie na powierzchni. |
| **H5** | Wiek węzłów, w których pojawia się zmiana ładunku, odpowiada czasowi wejścia linii do wody. | Wiek niezgodny z biologią linii. |
| **H6** | Różnice między drzewami skupione w węzłach o niskim bootstrapie. | Stabilne przesunięcia gatunków wodnych względem drzewa gatunków. |

---

## 4. Dane

### Źródło
Sekwencje białkowe pobrano z bazy NCBI Protein (tylko rekordy RefSeq) przez
Biopython. Numery accession wszystkich użytych
sekwencji są w plikach `wyniki/MB_log.csv` i `wyniki/CYTB_log.csv`.

### Zbiory sekwencji
| Zbiór | Gen | Zapytanie NCBI | Okno długości | Rola |
|---|---|---|---|---|
| A | mioglobina (MB) | `(MB[Gene Name] OR myoglobin[Title]) AND "<gatunek>"[Organism] AND refseq[filter]` | 140–170 aa | główna analiza |
| B | cytochrom b (CYTB) | `(CYTB[Gene Name] OR MT-CYB[Gene Name] OR "cytochrome b"[Title]) AND "<gatunek>"[Organism] AND refseq[filter]` | 360–400 aa | przybliżenie drzewa gatunków, porównanie topologii |

### Dobór gatunków
Zaplanowano 79 gatunków ssaków i grupę zewnętrzną (kura, *Gallus gallus*): walenie (19), płetwonogie (11),
syreny (2), gatunki półwodne (13) i lądowe jako grupy kontrolne, w tym bliscy krewni linii wodnych
(parzystokopytne, mięsożerne, gryzonie). Dobór miał zapewnić po kilka gatunków z każdego niezależnego
wyjścia do wody oraz pary bliskich krewnych o różnym stylu życia (np. hipopotam i krowa, wydra i borsuk,
bóbr i mysz).

Styl życia przypisano do czterech kategorii: **lądowy**, **półwodny**, **nurkujący płytko**, **nurkujący głęboko**. Przypisania mają charakter przybliżony, a granica
między kategoriami „płytko" i „głęboko" jest umowna.

### Wybór sekwencji i filtrowanie
1. Dla każdego gatunku wybrano najdłuższe białko RefSeq mieszczące się w oknie długości.
2. Usunięto sekwencje krótsze niż 90% mediany długości. W żadnym zbiorze nie było takich sekwencji.
3. Usunięto identyczne duplikaty (zachowano pierwszy gatunek z danej sekwencji).

### Wyniki pobierania i filtrowania
| Zbiór | Zaplanowano | Pobrano | Po filtrowaniu |
|---|---|---|---|
| MB | 79 | 68 | **62** |
| CYTB | 79 | 75 | **75** |

Gatunki bez mioglobiny w RefSeq (w oknie 140–170 aa): 
- *Ziphius cavirostris*, 
- *Sousa chinensis*,
*Megaptera novaeangliae*, 
- *Arctocephalus gazella*, 
- *Dugong dugon*, 
- *Pteronura brasiliensis*,
- *Castor fiber*, 
- *Ondatra zibethicus*, 
- *Myocastor coypus*, 
- *Hydrochoerus hydrochaeris*,
- *Erinaceus europaeus*.


Gatunki bez CYTB w RefSeq: 
- *Mirounga angustirostris*, 
- *Arctocephalus gazella*, 
- *Hydrochoerus hydrochaeris*, 
- *Oryctolagus cuniculus*

Usunięte jako identyczne (MB):
| Usunięty gatunek | Identyczny z |
|---|---|
| *Neophocaena asiaeorientalis* | *Phocoena phocoena* |
| *Lagenorhynchus obliquidens* | *Tursiops truncatus* |
| *Eschrichtius robustus* | *Balaenoptera musculus* |
| *Mirounga leonina* | *Mirounga angustirostris* |
| *Vulpes vulpes* | *Canis lupus familiaris* |
| *Ursus arctos* | *Ursus maritimus* |

W pięciu parach oba gatunki mają ten sam styl życia. 

### Skład końcowego zbioru MB (62 sekwencje)

| Grupa | lądowy | półwodny | nurkujący płytko | nurkujący głęboko | razem |
|---|---|---|---|---|---|
| Afrotheria | 1 | 0 | 0 | 0 | 1 |
| Artiodactyla | 6 | 1 | 0 | 0 | 7 |
| Carnivora | 6 | 4 | 0 | 0 | 10 |
| Cetacea | 0 | 0 | 7 | 6 | 13 |
| Chiroptera | 2 | 0 | 0 | 0 | 2 |
| Eulipotyphla | 0 | 1 | 0 | 0 | 1 |
| Lagomorpha | 1 | 0 | 0 | 0 | 1 |
| Marsupialia | 2 | 0 | 0 | 0 | 2 |
| Monotremata | 0 | 1 | 0 | 0 | 1 |
| Perissodactyla | 2 | 0 | 0 | 0 | 2 |
| Pinnipedia | 0 | 0 | 7 | 2 | 9 |
| Primates | 4 | 0 | 0 | 0 | 4 |
| Rodentia | 6 | 1 | 0 | 0 | 7 |
| Sirenia | 0 | 0 | 1 | 0 | 1 |
| Grupa zewnętrzna (kura) | 1 | 0 | 0 | 0 | 1 |
| **Razem** | **31** | **8** | **15** | **8** | **62** |

Długość białek: 153–170 aa (mediana 154).

### Niezależne linie wodne w zbiorze
| Linia | Gatunków | Styl życia |
|---|---|---|
| Walenie | 13 | 6 głęboko, 7 płytko |
| Płetwonogie | 9 | 2 głęboko, 7 płytko |
| Mustelidae (wydry, norka) | 3 | półwodne |
| Syreny | 1 | płytko |
| Niedźwiedź polarny | 1 | półwodny |
| Bóbr | 1 | półwodny |
| Hipopotam | 1 | półwodny |
| Gwiazdonos | 1 | półwodny |
| Dziobak | 1 | półwodny |


---


## 5. Metody

### 5.1 Alignment
Sekwencje każdego zbioru wyrównano programem MAFFT. Z alignmentu usunięto kolumny,
w których więcej niż 20% sekwencji miało przerwę, co zmniejszyło szum w rekonstrukcji drzew.

| Zbiór | Sekwencji | Kolumn przed przycięciem | Kolumn po przycięciu |
|---|---|---|---|
| MB | 62 | 195 | 154 |
| CYTB | 75 | 383 | 379 |

### 5.2.1 Drzewo największej wiarygodności (ML)
Drzewa zbudowano w IQ-TREE. Model substytucji wybrał ModelFinder według
kryterium BIC: dla MB **Q.PLANT+G4**. Wsparcie węzłów oceniono bootstrapem (UFBoot2, 1000 replikatów);
wartości ≥ 95 uznajemy za silne wsparcie, a poniżej 70 za słabe. Drzewa ukorzeniono na kurze
(*Gallus gallus*, `-o`).

### 5.2.2 Drzewo neighbor-joining (NJ)
Dla MB zbudowano też drzewo NJ na macierzy odległości BLOSUM62, ukorzenione
na kurze. NJ służy jako prosta metoda porównawcza dla ML.

### 5.3 Wsparcie węzłów

Wsparcie węzłów drzewa ML oceniono ultraszybkim bootstrapem. Wartości ≥ 95 uznano za silne wsparcie, 70–94 za umiarkowane, a poniżej 70 za słabe. Klad uznano za monofiletyczny,
jeśli jego najbliższy wspólny przodek obejmuje dokładnie te gatunki i żadnych innych. Drzewo NJ nie ma
oszacowania wsparcia.

### 5.4 Konserwatywność reszt

Zmienność każdej kolumny przyciętego alignmentu opisano entropią Shannona. Entropia 0 oznacza
kolumnę w pełni konserwatywną. Porównano rozkłady entropii dwóch kladów, waleni i parzystokopytnych, testem
Manna–Whitneya, a dodatkowo policzono liczbę kolumn zmiennych i średnią entropię w każdym kladzie.

Reszty specyficzne dla kladu zdefiniowano jako kolumny, w których (i) wszystkie gatunki kladu mają ten sam
aminokwas, (ii) ten aminokwas występuje u mniej niż 20% pozostałych gatunków i (iii) różni się od reszty
dominującej u pozostałych gatunków. Dla waleni analizę powtórzono z wykluczeniem płetwonogich, aby oddzielić
reszty wspólne dla wszystkich ssaków wodnych od specyficznych dla waleni. Numeracja kolumn odnosi się do
przyciętego alignmentu, a przy mapowaniu na strukturę przeliczono ją na numerację białka referencyjnego.

### 5.5 Ładunek netto białka

Ładunek netto każdego białka obliczono w Biopythonie dla pH 6,5 i 7,2.
Styl życia zakodowano liczbowo (0 – lądowy, 1 – półwodny, 2 – nurkujący płytko, 3 – nurkujący głęboko).
Związek ładunku ze stylem życia oceniono korelacją rang Spearmana, bez uwzględnienia grupy zewnętrznej.


### 5.6 Porównanie drzew i modeli

Odległość Robinsona–Fouldsa policzono w DendroPy dla (a) drzewa ML i NJ tego samego zbioru
(MB) oraz (b) drzew MB i CYTB, ograniczonych do gatunków wspólnych dla obu zbiorów. Przed porównaniem drzewa
sprowadzono do wspólnego zbioru gatunków i tej samej przestrzeni nazw taksonów. Dodatkowo odległość RF dla pary MB–CYTB policzono po zwinięciu węzłów o wsparciu UFBoot < 70

Porównanie modeli podstawień przeprowadzono dla LG, WAG i JTT z rozkładem gamma o 4 kategoriach. Dla każdego modelu zbudowano drzewo ML i porównano modele kryterium BIC
oraz odległością RF od drzewa zbudowanego modelem wybranym przez ModelFinder.

### 5.7 Rekonstrukcja sekwencji przodków i zmiany na gałęziach

Sekwencje przodków zrekonstruowano metodą największej wiarygodności w IQ-TREE na ustalonej
topologii drzewa ML. Dla każdej pozycji przyjęto aminokwas
o najwyższym prawdopodobieństwie a posteriori. Raportujemy średnie PP po pozycjach.

Zmiany aminokwasowe na gałęziach kladów wodnych wyznaczono porównując sekwencję najbliższego wspólnego
przodka kladu z sekwencją jego węzła rodzicielskiego, a nie z kladem nazwanym taksonomicznie, ponieważ
niektóre kłady nie są monofiletyczne. Dla każdej substytucji obliczono zmianę ładunku i wyodrębniono
zmiany wspólne dla różnych kladów wodnych. Sekwencje przodków zapisano do `MB_przodkowie.fasta`.

### 5.8 Datowanie molekularne

Wiek węzłów oszacowano w IQ-TREE metodą LSD2 na ustalonej topologii drzewa ML,
z modelem Q.PLANT+G4 i wszystkimi gatunkami współczesnymi. Użyto sześciu kalibracji
punktowych w milionach lat (Ma), ustawionych na węzłach, które w drzewie ML są dobrze wspartymi kladami
(UFBoot ≥ 95) i odpowiadają podziałowi, którego data jest znana:

| Para gatunków | Węzeł w drzewie ML | UFBoot | Data podziału (Ma) |
|---|---|---|---|
| *Homo sapiens* – *Gallus gallus* | korzeń | – | 319|
| *Bos taurus* – *Ovis aries* | przeżuwacze | 100 | 24.1 |
| *Homo sapiens* – *Macaca mulatta* | naczelne | 96 | 28.9 |
| *Felis catus* – *Panthera tigris* | kotowate | 100 | 13.8 |
| *Mus musculus* – *Mesocricetus auratus* | Muroidea | 97 | 26.9 |
| *Monodelphis domestica* – *Sarcophilus harrisii* | torbacze | 95 | 74 |

Daty podziałów (mediany) pobrano z TimeTree 5. Pliki wyjściowe IQ-TREE mają skalę czasu proporcjonalną do dat,
więc wiek węzła w Ma odczytano jako odległość od węzła do liścia pomnożoną przez stosunek wieku korzenia do
wysokości drzewa. Poprawność przeliczenia sprawdzono na wszystkich kalibracjach: odczytane wieki zgadzają się
z zadanymi. Wiek kladu odczytano dla najbliższego wspólnego przodka jego
gatunków.

### 5.9 Struktura białka i wizualizacja

Jako strukturę referencyjną wykorzystano mioglobinę kaszalota. Struktura nie zawiera Met1,
więc numer reszty w 1MBN odpowiada numerowi w sekwencji NCBI pomniejszonemu o 1. Konserwatywność zmapowano
na strukturę skryptem PyMOL: do kolumny B zapisano wartość 1 − H / log₂(20), gdzie H to entropia
kolumny (0 – kolumna zmienna, 1 – w pełni konserwatywna), a reszty specyficzne dla kladów zaznaczono osobnym
kolorem. Struktury przodków przewidziano w AlphaFold Server, a ich
nałożenie na strukturę kaszalota i RMSD policzono poleceniem `align` w PyMOL.

---

## 6. Wyniki

### 6.1 Alignment

| Zbiór | Liczba sekwencji | Kolumny przed przycięciem | Kolumny po przycięciu |
|---|---|---|---|
| A – mioglobina (MB) | 62 | 195 | 154 |
| B – cytochrom b (CYTB) | 75 | 383 | 379 |

Przycięcie usunęło kolumny z więcej niż 20% przerw: 41 kolumn z alignmentu MB i 4 z alignmentu CYTB.
Mioglobina jest krótkim białkiem (153–170 aa, mediana 154), więc po przycięciu zostaje niewiele pozycji
informatywnych, co ogranicza rozdzielczość drzewa. Cytochrom b ma ponad dwa razy więcej
pozycji (379).

### 6.2 Drzewa filogenetyczne

![Rys. 1](wyniki/fig1_grupy.png)
**Rys. 1.** Drzewo ML mioglobiny, 62 gatunki, grupa zewnętrzna: *Gallus gallus*.
Kolory liści oznaczają grupy taksonomiczne.

![Rys. 2](wyniki/fig2_styl.png)
**Rys. 2.** To samo drzewo ML. Kolory liści oznaczają styl życia.

![Rys. 3](wyniki/fig3_nj.png)
**Rys. 3.** Drzewo NJ (odległości BLOSUM62) tego samego zbioru, kolory wg stylu życia.

Przy kolorowaniu wg grupy taksonomicznej (Rys. 1) drzewo ML odtwarza dobrze znane kłady: walenie, płetwonogie,
naczelne, przeżuwacze, kotowate, wydry, gryzonie Muroidea i torbacze tworzą monofiletyczne grupy.
Przy kolorowaniu wg stylu życia (Rys. 2) gatunki wodne nie skupiają się w jednej gałęzi. Gatunki
nurkujące głęboko leżą w kilku miejscach drzewa, a nawet w obrębie waleni nie tworzą jednego
kladu. Pokrewieństwo lepiej więc
wyjaśnia położenie gatunku na drzewie niż styl życia. Drzewo NJ jest słabiej rozdzielone niż drzewo ML i odtwarza mniej kladów.

### 6.3 Wsparcie węzłów

Z 59 węzłów wewnętrznych drzewa ML 23 mają UFBoot ≥ 95, 21 mieści się w przedziale 50–94, a 15 ma
wsparcie poniżej 50. Młode kłady są dobrze wsparte, a głębokie podziały między rzędami ssaków są słabe.

| Klad | Monofiletyczny | UFBoot | Ocena |
|---|---|---|---|
| Kaszalot + kogia | tak | 100 | silne |
| Fokowate | tak | 100 | silne |
| Przeżuwacze | tak | 100 | silne |
| Kotowate | tak | 100 | silne |
| Uchatkowate + mors | tak | 99 | silne |
| Walenie | tak | 98 | silne |
| Płetwonogie | tak | 97 | silne |
| Wydry (*Enhydra*, *Lutra*) | tak | 97 | silne |
| Muroidea | tak | 97 | silne |
| Naczelne | tak | 96 | silne |
| Torbacze (*Monodelphis*, *Sarcophilus*) | tak | 95 | silne |
| Cavia + *Heterocephalus* | tak | 93 | umiarkowane |
| Walenie zębate (delfinowate i morświny, bez *Physeter*, *Kogia*, *Mesoplodon*) | tak | 87 | umiarkowane |
| Bóbr + manat | tak | 44 | słabe |
| Walenie + parzystokopytne | nie | 39 | słabe |
| Wszystkie gryzonie | nie | 20 | słabe |
| Afrotheria (słoń + manat) | nie | 60 | niemonofiletyczne |
| Mięsożerne (z płetwonogimi) | nie | – | niemonofiletyczne |

Odstępstwa od taksonomii:

- **Korzeń.** Węzeł korzenia ma trzy odnogi: 60 ssaków, pies domowy (*Canis lupus familiaris*) i kurę.
  Pies leży więc poza pozostałymi ssakami, co jest artefaktem, bo mięsożerne nie są monofiletyczne w tym drzewie.
- **Walenie zębate.** Kaszalot, kogia i *Mesoplodon* (nurkujące głęboko) łączą się z fiszbinowcami, a nie z delfinowatymi, więc walenie zębate nie są monofiletyczne.
- **Bóbr i manat.** Bóbr (*Castor canadensis*) łączy się z manatem (*Trichechus manatus*),
  a nie z pozostałymi gryzoniami. Słoń (*Loxodonta africana*) łączy się z nosorożcem.
- **Parzystokopytne.** Świnia leży poza kladem przeżuwaczy, a koń grupuje się z przeżuwaczami.
- **Długie gałęzie.** Najdłuższe wśród ssaków mają *Heterocephalus glaber* (0,59 podstawień na pozycję),
  *Myotis lucifugus* (0,20), *Loxodonta africana* (0,15) i *Ornithorhynchus anatinus* (0,13),
  co może zaburzać ich położenie w drzewie. Dla porównania gałąź kury ma 0,36.

### 6.4 Konserwatywność reszt

Z 154 kolumn przyciętego alignmentu MB 49 (32%) jest w pełni konserwatywnych we wszystkich 62 gatunkach
(entropia = 0). Zmienność w obrębie dwóch porównywanych kladów jest podobna:

| Klad | n gatunków | Kolumny zmienne | Średnia entropia (bity) |
|---|---|---|---|
| Walenie (Cetacea) | 13 | 30 | 0,149 |
| Parzystokopyte (Artiodactyla) | 7 | 32 | 0,164 |

Test Manna–Whitneya dla rozkładów entropii obu kladów:  U = 11727, p = 0.811.
Profile entropii wzdłuż
alignmentu pokazują pojedyncze piki w różnych miejscach i nie ujawniają
regionu, w którym jeden z kladów byłby wyraźnie bardziej zmienny.


![Rys. 4](wyniki/MB_entropia.png)
**Rys. 4.** Entropia Shannona kolumn alignmentu MB dla waleni (n = 13) i parzystokopytnych (n = 7).

**Reszty specyficzne dla kladów.** Kolumna jest specyficzna, jeśli cały klad ma w niej tę samą resztę, a mniej
niż 20% pozostałych gatunków ją ma. Numeracja według struktury 1MBN:

| Klad | Pozycja (1MBN) | Reszta u innych | Reszta w kladzie | Frakcja innych z tą resztą |
|---|---|---|---|---|
| Walenie (bez płetwonogich) | 53 | D | A | 0,15 |
| Walenie (bez płetwonogich) | 116 | Q | H | 0,18 |
| Walenie (bez płetwonogich) | 140 | N | K | 0,08 |
| Płetwonogie (bez waleni) | 57 | A | R | 0,00 |

Dla waleni znaleziono trzy takie pozycje, dla płetwonogich jedną. Żadna pozycja nie jest wspólna dla obu
kladów. Tylko pozycja 57 u płetwonogich (A→R) jest unikalna, bo nie występuje u żadnego innego gatunku.
Pozostałe cztery resztę kladu mają też u części gatunków poza kladem: pozycja 53 u 6, pozycja 116 u 7,
a pozycja 140 u 3 z 39 pozostałych gatunków (frakcje 0,15, 0,18 i 0,08).

### 6.5 Ładunek netto a styl życia

Ładunek netto białka obliczono dla 61 ssaków przy pH 6,5 i 7,2. Ładunek rośnie wraz ze stylem życia: korelacja Spearmana ze skalą 0–3 wynosi
ρ = 0,75 (p = 3,7·10⁻¹²) przy pH 6,5 i ρ = 0,74 (p = 5,9·10⁻¹²) przy pH 7,2.

| Styl życia | n | Mediana ładunku, pH 6,5 (min–max) | Mediana ładunku, pH 7,2 (min–max) |
|---|---|---|---|
| Lądowy (0) | 30 | 1,99 (0,08–6,72) | −0,11 (−1,93–4,84) |
| Półwodny (1) | 8 | 3,64 (1,23–4,76) | 1,81 (−1,06–2,84) |
| Nurkujący płytko (2) | 15 | 4,69 (1,22–5,45) | 2,06 (−1,06–3,01) |
| Nurkujący głęboko (3) | 8 | 4,69 (4,68–5,15) | 2,07 (2,06–2,18) |

Ładunek rośnie od gatunków lądowych przez półwodne do nurkujących płytko, a między nurkującymi płytko
i głęboko mediany są identyczne, więc ładunek wychodzi na
plateau. Nurkujące głęboko mają ładunek niemal stały, a pozostałe grupy są bardziej rozrzucone.
Zmiana pH z 6,5 na 7,2 obniża ładunek o ok. 2 jednostki w każdej grupie
i nie zmienia kolejności grup.

Wartości odstające:
- **Lądowe:** *Heterocephalus glaber*, znacznie powyżej reszty grupy
  i na poziomie nurkujących, oraz *Myotis lucifugus*.
- **Półwodne:** *Hippopotamus amphibius*.
- **Nurkujące płytko:** *Trichechus manatus* i *Balaenoptera physalus*.

![Rys. 5](wyniki/MB_ladunek_pH6.5.png)
**Rys. 5.** Ładunek netto mioglobiny (pH 6,5) w grupach stylu życia.

![Rys. 6](wyniki/MB_ladunek_pH7.2.png)
**Rys. 6.** To samo dla pH 7,2.

### 6.6 Porównanie drzew i modeli

**Odległość Robinsona–Fouldsa.** Oba porównania dają odległości blisko połowy lub więcej maksymalnej wartości:

| Porównanie | Gatunki wspólne | RF | RF maks. (2(n−3)) | RF znormalizowane |
|---|---|---|---|---|
| MB: ML vs NJ | 62 | 60 | 118 | 0,51 |
| MB (ML) vs CYTB (ML) | 60 | 76 | 114 | 0,67 |

Drzewa ML i NJ dla mioglobiny różnią się więc w połowie podziałów, a drzewa MB i CYTB w dwóch trzecich.

**Porównanie modeli podstawień (MB, +G4).** Wszystkie trzy drzewa są podobne do drzewa wybranego przez ModelFinder
(Q.PLANT+G4):

| Model | BIC | ΔBIC względem Q.PLANT+G4 | RF vs drzewo ML (z 118) |
|---|---|---|---|
| Q.PLANT+G4 (wybrany przez ModelFinder) | 6145,7 | 0 | 0 |
| JTT+G4 | 6184,2 | 38,6 | 26 |
| LG+G4 | 6221,3 | 75,6 | 22 |
| WAG+G4 | 6229,5 | 83,9 | 24 |

Model wybrany przez ModelFinder ma BIC niższy o 38,6–83,9 od trzech klasycznych modeli, więc jest wyraźnie
lepiej dopasowany (ΔBIC > 10 uznaje się za silne poparcie). Mimo to wybór modelu niewiele zmienia
topologię: drzewa zbudowane modelami LG, WAG i JTT różnią się od drzewa ML o 22–26 podziałów (19–22% maksimum).

Po zwinięciu węzłów o wsparciu UFBoot poniżej 70 odległość RF między drzewami MB i CYTB
spada z 76 do 44. Znaczna część różnic między drzewami wynika więc ze słabo wspartych węzłów, ale
rozbieżność nie znika całkowicie.

### 6.7 Rekonstrukcja sekwencji przodków

Sekwencje przodków zrekonstruowano na topologii drzewa ML. Zmiany na gałęzi kladu wyznaczono
względem jego węzła rodzicielskiego.

| Klad | Pozycja (1MBN) | Zmiana | Δ ładunku | PP |
|---|---|---|---|---|
| Walenie | 27 | E → D | 0 | 0,89 |
| Walenie | 34 | T → K | +1 | 1,00 |
| Walenie | 118 | K → R | 0 | 0,90 |
| Walenie | 140 | N → K | +1 | 1,00 |
| Płetwonogie | 57 | G → R | +1 | 0,99 |
| Płetwonogie | 127 | A → T | 0 | 0,94 |
| Płetwonogie | 132 | R → K | 0 | 0,88 |

Ładunek netto zrekonstruowanego przodka (pH 6,5 / pH 7,2):

| Klad | Rodzic | Przodek kladu | Zmiana |
|---|---|---|---|
| Walenie | 2,45 / 0,01 | 4,44 / 2,01 | +2,0 |
| Płetwonogie | 2,99 / 0,89 | 3,99 / 1,89 | +1,0 |

Na gałęzi prowadzącej do przodka waleni zaszły cztery podstawienia, z których dwa zwiększają ładunek, a na gałęzi płetwonogich trzy, z których jedno zwiększa ładunek o +1. Pozostałe zmiany nie zmieniają ładunku. Suma Δ ładunku odpowiada różnicy ładunków przodka
i rodzica. Wszystkie podstawienia mają PP ≥ 0,88. Waleni i płetwonogich nie łączy żadne wspólne podstawienie. Sekwencje przodków i ich rodziców zapisano w `MB_przodkowie.fasta`.

### 6.8 Datowanie molekularne

Kontrola kalibracji potwierdziła, że wszystkie sześć kalibracji zostało odtworzonych. Oszacowany wiek ostatniego wspólnego przodka porównano z niezależnymi oszacowaniami TimeTree
dla par gatunków, których najbliższy wspólny przodek w drzewie ML jest koroną danego kladu.

| Klad | n gatunków | Wiek z datowania MB (mln lat) | TimeTree (mln lat) | Stosunek MB/TimeTree |
|---|---|---|---|---|
| Walenie | 13 | 80,0 | 34 (CI 32,4–34,7; 41 badań) | 2,4 |
| Płetwonogie | 9 | 78,4 | 24,6 (CI 22,6–26,6; 21 badań) | 3,2 |

Wieki oszacowane z mioglobiny są odpowiednio około 2,4 i 3,2 razy starsze niż wartości z TimeTree
i leżą daleko poza ich przedziałami ufności. Datowanie na podstawie samej mioglobiny nie daje więc
wiarygodnych wieków tych kladów.

### 6.9 Pymol


![Rys. 7](wyniki/MB_pymol.png)
**Rys. 7.** Struktura mioglobiny kaszalota (PDB 1MBN) z konserwatywnością pozycji z alignmentu 62 gatunków
(skala od białego, zmienne, do czerwonego, w pełni konserwatywne; 1 − H/log₂20). Hem pokazano zielonymi
pałeczkami. Reszty specyficzne dla waleni (pozycje 53, 116, 140) zaznaczono kolorem cyjan, a dla płetwonogich (pozycja 57)
pomarańczowym.

## 7. Dyskusja

### 7.1 Drzewo odzwierciedla pokrewieństwo, a nie styl życia

Drzewo ML mioglobiny odtwarza dobrze znane kłady,
a gatunki wodne nie tworzą wspólnej gałęzi (Rys. 2). Nawet w obrębie waleni nurkujące głęboko gatunki nie leżą razem:
kaszalot i kogia łączą się ze sobą, a *Mesoplodon* leży osobno. Jest to zgodne z H1: wspólne pochodzenie
wyjaśnia położenie gatunku w drzewie lepiej niż styl życia, więc ewentualna konwergencja funkcjonalna mioglobiny nie jest
widoczna w topologii. Odstępstwa od taksonomii dotyczą węzłów o słabym wsparciu i uznajemy je za skutek niewielkiej
ilości informacji w krótkim białku oraz długich gałęzi, a nie za wynik
biologiczny. Z tego samego powodu nie interpretujemy pozycji korzenia ani głębokich podziałów między rzędami.


### 7.2 Ładunek netto i hipoteza Mircety

Ładunek netto mioglobiny rośnie wraz ze stylem życia (Spearman ρ = 0,75 przy pH 6,5 i 0,74 przy pH 7,2, n = 61):
mediana wynosi 1,99 u gatunków lądowych, 3,64 u półwodnych i 4,69 u nurkujących (pH 6,5). To zgodne
z hipotezą, że konwergentny wzrost ładunku powierzchniowego mioglobiny towarzyszy życiu w wodzie. 

### 7.3 Konwergencja na poziomie ładunku, a nie reszt

Rekonstrukcja przodków pokazuje, że na gałęziach prowadzących do waleni i płetwonogich ładunek wzrósł (o +2,0 i +1,0 przy pH 6,5)
dzięki substytucjom na różnych pozycjach. Odpowiada to obrazowi z konserwatywności: reszty specyficzne dla obu kladów nie pokrywają się. Wynik jest zgodny
z konwergencją na poziomie ładunku, a nie konkretnych reszt, i z tym, że do podobnego efektu fizykochemicznego
prowadzą różne zmiany.

Ładunek rodziców jest już wyższy niż mediana gatunków lądowych, więc
część zmian ładunku zaszła przed powstaniem kladów, a gałęzie waleni i płetwonogich dołożyły kolejne +2 i +1. Zgadza się to z modelem,
w którym ładunek narasta stopniowo w kolejnych liniach. Wyniki są też zgodne w kierunku: wzrost ładunku wiąże się z innymi
zmianami stabilności i selekcji u waleni.

### 7.4 Konserwatywność waleni i parzystokopytnych

Walenie i parzystokopytne nie różnią się rozkładem entropii (Mann–Whitney p = 0,811; 30 vs 32 kolumny zmienne, średnia entropia 0,149
vs 0,164), a 32% pozycji (49 z 154) jest w pełni konserwatywnych w całym zbiorze. Przy wspomnianej wcześniej dużej liczbie remisów
(większość kolumn ma entropię 0 w obu grupach), zależności kolumn od siebie i różnej liczbie gatunków w grupach test ma
ograniczoną siłę, więc brak różnicy oznacza tylko, że tą miarą nie widać odmiennego tempa ewolucji waleni. Nie wyklucza to zmian
w pojedynczych pozycjach, które pokazuje analiza reszt specyficznych.

### 7.5 Metody, modele i dwa zbiory sekwencji

Odległość RF między drzewem ML i NJ mioglobiny wynosi 60 z 118 (0,51), czyli drzewa różnią się w połowie podziałów. NJ
z odległościami BLOSUM62 daje drzewo bez wsparcia i gorzej radzi sobie przy krótkich, podobnych do siebie sekwencjach, więc
wyniki oparte na drzewie ML uznajemy za bardziej wiarygodne. Wybór modelu ma duży wpływ na wartość BIC, ale mały na topologię: drzewa różnią się od drzewa ML o 22–26 podziałów.
Q.PLANT estymowano na białkach roślinnych, więc jest to model najlepiej dopasowany statystycznie, a nie biologicznie „właściwy"
dla ssaków, co przy tak małej zmienności topologii nie wpływa na wnioski. Drzewa MB i CYTB różnią się o 76 z 114 podziałów (0,67),
a po zwinięciu węzłów o UFBoot < 70 o 44 z 76 (0,58). Zwinięcie słabych węzłów zmniejszyło odległość tylko częściowo,
ale RF nie odróżnia konfliktu od zwykłej różnicy w rozdzielczości, więc
jest to górne oszacowanie rozbieżności.

### 7.6 Datowanie

Datowanie na podstawie samej mioglobiny dało wieki zawyżone w porównaniu z TimeTree: 80,0 mln lat dla waleni
i 78,4 mln lat dla płetwonogich, czyli 2,4 i 3,2 raza więcej. Za rozbieżność odpowiadają prawdopodobnie
trzy czynniki: 
- kalibracje leżą w młodych kladach (13,8–28,9 mln lat), poza torbaczami (74) i korzeniem (319), więc węzły ssaków
w środku drzewa są tylko interpolowane; 
- tempo zmian jest bardzo nierówne (długie gałęzie *Heterocephalus*, *Myotis*, kury),
co zaburza oszacowanie jednego tempa; 
- i wreszcie korona waleni w drzewie MB obejmuje kaszalota, kogię i *Mesoplodon* na długich
gałęziach, co podwyższa jej wysokość. 

Wynik traktujemy jako ilustrację ograniczeń metody dla tego zbioru, a nie jako oszacowanie
wieku kladów.

### 7.7 Ograniczenia

- **Dane.** Wykorzystano tylko sekwencje z RefSeq (11 gatunków z mioglobiną nie miało wpisu), a część sekwencji to białka przewidziane.
  Przypisanie gatunków do stylów życia wykonałyśmy samodzielnie na podstawie wiedzy ogólnej i literatury, bez formalnej klasyfikacji
  zależnej od czasu nurkowania. Zbiór ma około dziewięciu niezależnych linii wodnych, a manat reprezentuje całe brzegowce.
- **Statystyka.** Korelacja ładunku ze stylem życia nie uwzględnia pokrewieństwa. Test konserwatywności ma małą siłę.
- **Marker.** Mioglobina ma 154 pozycje po przycięciu, co ogranicza rozdzielczość drzewa, rekonstrukcji przodków i datowania.
- **Powtarzalność.** UFBoot jest losowy, więc wartości wsparcia mogą się różnić o kilka punktów między przebiegami.
- **Struktury.** Struktury przodków pochodzą z przewidywania AlphaFold, a nie z eksperymentu.

### 7.8 Podsumowanie hipotez

| Hipoteza | Co ustaliłyśmy | Ocena | Sekcja |
|---|---|---|---|
| **H1:** topologia podąża za taksonomią | Dobrze wsparte kłady (walenie 98, płetwonogie 97, naczelne 96, przeżuwacze 100) są zgodne z taksonomią. Gatunki nurkujące głęboko nie tworzą wspólnego kladu, nawet w obrębie waleni. | Potwierdzona | 6.2, 6.3 |
| **H2:** ładunek lądowe < półwodne < nurkujące | Mediana ładunku (pH 6,5): 1,99 < 3,64 < 4,69; ρ = 0,75 (pH 6,5) i 0,74 (pH 7,2). Nurkujące płytko i głęboko mają tę samą medianę (4,69). Manat i hipopotam mają niski ładunek. Korelacja nie uwzględnia pokrewieństwa. | Potwierdzona częściowo: lądowe < wodne tak, stopniowanie z głębokością nie | 6.5 |
| **H3:** na gałęziach waleni i płetwonogich część zmian zwiększa ładunek, niekoniecznie na tych samych pozycjach | Walenie: +2,0 (T34K, N140K). Płetwonogie: +1,0 (G57R). Brak wspólnych podstawień. Zmiany to pojedyncze zdarzenia na gałęzi przodka, a N140K występuje też u człekokształtnych. | Potwierdzona na poziomie ładunku, nie reszt | 6.4, 6.7 |
| **H4:** reszty konserwatywne wokół hemu i w rdzeniu, zmienność na powierzchni | 49 z 154 pozycji w pełni konserwatywnych. Konserwatywność zmapowana na 1MBN (Rys. 7), ale bez pomiaru dostępności reszt do rozpuszczalnika i bez testu rozkładu przestrzennego. | Nie rozstrzygnięta | 6.4, 6.9 |
| **H5:** wzrost ładunku zbiega się z wejściem linii do wody | Datowanie dało wieki 2,4–3,2 razy starsze niż TimeTree, więc nie nadaje się do osadzenia zmian w czasie. Ładunek rodziców obu kladów był już wyższy niż mediana lądowych. | Nie rozstrzygnięta | 6.7, 6.8 |
| **H6:** niezgodności MB–CYTB dotyczą głównie słabo wspartych węzłów | RF MB vs CYTB = 76 z 114 (0,67), po zwinięciu węzłów < 70: 44 z 76 (0,58). Zwinięcie słabych węzłów zmniejszyło odległość tylko częściowo, a RF nie odróżnia konfliktu od różnicy w rozdzielczości.| Potwierdzona c zęściowo | 6.6 |

### 7.9 Wnioski

Mioglobina ssaków podąża za taksonomią, a nie za stylem życia. Ładunek netto rośnie w liniach wodnych (głównie u waleni i płetwonogich) przez zmiany
na różnych pozycjach, co wskazuje na konwergencję na poziomie ładunku, ale wymaga to potwierdzenia metodą uwzględniającą pokrewieństwo
oraz sprawdzenia, czy zmienione reszty leżą na powierzchni białka.

---

## 8. Literatura

### Podstawy biologiczne

1. Mirceta S., Signore A. V., Burns J. M., Cossins A. R., Campbell K. L., Berenbrink M. (2013).
   *Evolution of mammalian diving capacity traced by myoglobin net surface charge.*
   **Science** 340(6138): 1234192. doi:10.1126/science.1234192
2. Dasmeh P., Serohijos A. W. R., Kepp K. P., Shakhnovich E. I. (2013).
   *Positively selected sites in cetacean myoglobins contribute to protein stability.*
   **PLoS Computational Biology** 9(3): e1002929. doi:10.1371/journal.pcbi.1002929
3. Kendrew J. C., Dickerson R. E., Strandberg B. E., Hart R. G., Davies D. R., Phillips D. C., Shore V. C. (1960).
   *Structure of myoglobin: a three-dimensional Fourier synthesis at 2 Å resolution.* **Nature** 185: 422–427.
