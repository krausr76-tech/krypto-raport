# Raport — BTC i SOL — 24 grudnia 2026 (poranny)

**Data raportu:** 2026-12-24  
**Zakres czasowy danych:** 17–24 grudnia 2026, godz. CET (ceny: otwarcie świecy godzinowej 08:00 CET; dane on-chain: zamknięcie dzienne z 23.12)  
**Autor:** Bot Krypto Raport  

---

## 1. Najważniejsze
- **Fakt — ceny (Coinbase, otwarcie świecy 08:00 CET, 24.12):** Bitcoin **47 565 $** (**+0,74%** w 24h; **+5,58%** w 7 dni), Solana **59,48 $** (**+1,68%** w 24h; **+6,42%** w 7 dni).
- **Fakt — bardzo wysoka dźwignia przy wąskim ruchu ceny:** wartość otwartych pozycji z dźwignią na BTC urosła w dobę o **+7,6%** do **21,06 mld $** (99. percentyl roku w relacji do kapitalizacji, 8 giełd). W pobliżu ceny (±3%) paliwo likwidacji przesunęło się zdecydowanie na stronę pozycji na spadek (**shortów**: 854,7 mln $ vs 301,1 mln $ longów).
- **Fakt — pierwszy napływ do ETF na BTC i sprzedaż ze stratą w danych z wczoraj:** amerykańska sesja ETF z 23.12 przyniosła niewielki napływ **+19,82 mln $** (wstępne, SoSoValue i Farside zgodne; 5 sesji to nadal **−351,07 mln $**). Jednocześnie wczorajsze dane z sieci za 23.12 pokazały spadek wskaźnika SOPR z 1,008 do **0,9270** — monety sprzedawano średnio ze stratą **7,3%**.
- **Fakt — gdzie jest cena BTC wobec średnich cen zakupu (dane z 23.12):** aktualna cena BTC (**47 565 $**) jest **powyżej** średniej ceny zakupu monet długoterminowych posiadaczy (**46 424 $**), ale **poniżej** średniej ceny zakupu wszystkich monet w sieci (**49 463 $**) i **poniżej** średniej ceny zakupu monet krótkoterminowych posiadaczy (**56 983 $**).

---

## 2. Co mówią dane on-chain
*(Na podstawie `on-chain.md`; dane dzienne z 23.12.2026, odczyt 24.12 o 07:27 CET; źródła: Explore21 i BlockHorizon. Dane świeższe niż 48 h.)*

- **Pozycja w cyklu (interpretacja specjalisty):** rynek pozostaje w dolnej, bessowej fazie cyklu — blisko średniej ceny zakupu wszystkich monet w sieci, poniżej niej oraz poniżej kosztu krótkoterminowych posiadaczy, ale wciąż nieco nad kosztem długoterminowych posiadaczy.
- **MVRV (stosunek ceny rynkowej do średniej ceny zakupu wszystkich monet; poniżej 1 oznacza, że rynek jest średnio na stracie):** **0,950** (Explore21: 0,950474; BlockHorizon: 0,9505) — cena zamknięcia z 23.12 była o ok. 5,0% poniżej średniego kosztu wszystkich monet. Dzień wcześniej (22.12) było 0,965 — lekkie pogorszenie.
- **NUPL (łączny niezrealizowany zysk lub strata całego rynku; wartość ujemna oznacza przewagę strat „na papierze”):** **−0,05211** (BlockHorizon), czyli niezrealizowana strata wynosi ok. **5,2%** kapitalizacji (22.12 było −0,0359).
- **SOPR (czy sprzedawane monety zmieniają ręce z zyskiem, czy ze stratą; poniżej 1 oznacza sprzedaż średnio ze stratą):** **0,9270** (BlockHorizon) — monety sprzedawane były 23.12 średnio ze stratą **7,3%**. To wyraźny zwrot w dół względem 22.12 (1,0080), kiedy sprzedaż odbywała się lekko na plusie.
- **Podaż w zysku (jaka część wszystkich monet jest dziś wyceniana wyżej niż cena ich zakupu):** **49%** (Explore21) / **50,71%** (BlockHorizon; różnica **1,71 pkt proc.**). Dzień wcześniej było 52,6–53,5%.
- **Cena BTC (08:00 CET, 47 565 $) wobec trzech średnich cen zakupu z 23.12** *(uwaga: specjaliści liczyli relację do zamknięcia 23.12 = 47 013 $; poniżej relacja do ceny 08:00 CET)*:
  - monety długoterminowych posiadaczy: **46 424 $** (BlockHorizon) — **cena powyżej** o ok. **2,5%** (23.12 w ciągu dnia kurs na krótko zszedł poniżej tego poziomu, do 46 073 $),
  - wszystkie monety w sieci: **49 463 $** (Explore21: 49 463,01 $; BlockHorizon: 49 463,12 $) — **cena poniżej** o ok. **3,8%**,
  - monety krótkoterminowych posiadaczy: **56 983 $** (Explore21: 56 983,08 $; BlockHorizon: 56 972,65 $) — **cena poniżej** o ok. **16,5%**.
- **Rozbieżności i braki:** Explore21 nie publikuje NUPL, SOPR ani średniej ceny zakupu monet długoterminowych (pochodzą wyłącznie z BlockHorizon). Kontrola spójności `NUPL ≈ 1 − 1/MVRV` daje −0,0521 (zgodne z −0,05211 z BlockHorizon). Średnia cena monet krótkoterminowych różni się między źródłami o ok. 10,43 $, a podaż w zysku o 1,71 pkt proc. Konektor CryptoQuant MCP nie jest podłączony (brak niezależnej weryfikacji). Dane za 24.12 nie są jeszcze opublikowane.

---

## 3. Kluczowe liczby
| Co | Wartość | Skąd |
|----|--------|------|
| Cena BTC | 47 565 $ (+0,74% / 24h; +5,58% / 7d), open 08:00 CET 24.12 | Coinbase |
| Cena SOL | 59,48 $ (+1,68% / 24h; +6,42% / 7d), open 08:00 CET 24.12 | Coinbase |
| Średnia cena, po której monety długoterminowych zostały kupione | 46 424 $ (cena powyżej), dane z 23.12 | `on-chain.md` (BlockHorizon — źródło pierwotne) |
| Średnia cena, po której wszystkie monety w sieci zostały kupione | 49 463 $ (cena poniżej), dane z 23.12 | `on-chain.md` (Explore21 / BlockHorizon — źródło pierwotne) |
| Średnia cena, po której monety krótkoterminowych zostały kupione | 56 983 $ (cena poniżej; BlockHorizon: 56 973 $), dane z 23.12 | `on-chain.md` (Explore21 / BlockHorizon — źródło pierwotne) |
| Ile pieniędzy wpłynęło do funduszy ETF na BTC lub z nich wypłynęło | BTC: +19,82 mln $ (sesja 23.12, wstępne; Farside +19,8 mln $); 5 sesji (17–23.12): −351,07 mln $. SOL: 0,00 mln $ (sesja 23.12, wstępne; Farside 0,0 mln $); 5 sesji: −6,39 mln $ | `makro-etf.md` (SoSoValue API / Farside) |
| Łączna wartość otwartych pozycji z dźwignią, BTC / SOL | BTC: 21,06 mld $ (+7,6% vs poprzedni pomiar; 99. percentyl roku); SOL: 2,04 mld $ (+1,8%; 17. percentyl roku) — stan 24.12, 07:41 CET | `dzwignia.md` (8 giełd) |
| Ile pozycji z dźwignią może zostać przymusowo zamkniętych przy ruchu ceny o 3% w górę lub w dół, BTC / SOL (szacunek modelu) | BTC: longi pod ceną 301,1 mln $ / shorty nad ceną 854,7 mln $; SOL: longi pod ceną 25,7 mln $ / shorty nad ceną 80,6 mln $ — stan 24.12, 07:31–07:33 CET | `dzwignia.md` (ByKaranteli) |
| Duże przelewy na giełdy i z giełd w ostatnich 24h (powyżej progu) | BTC: 2 przelewy — 2 384 BTC (ok. 112,3 mln $) z Gemini na nieznany portfel (24.12, 01:41 CET) oraz 2 499 BTC (ok. 117,3 mln $) z nieznanego portfela na Binance (23.12, 22:21 CET). SOL: brak przelewów powyżej progu | `analitycy.md` (Whale Alert) |

---

## 4. Ważne poziomy
**Bitcoin** *(Coinbase, świece dzienne i godzinowe do 24.12, 08:00 CET; poziomy z sieci za 23.12; skupiska z `dzwignia.md` jako szacunek modelu)*
- **Wsparcia:**
  - **46 424 $** — średnia cena zakupu monet długoterminowych posiadaczy (23.12; blisko wczorajszego poziomu).
  - **46 073 $** — wczorajszy dołek (23.12, świeca 16:00 CET).
  - **45 140–45 570 $** — strefa ok. 4,2–5,1% pod obecną ceną, gdzie model ByKaranteli szacuje duże skupisko pozycji na wzrost (**435,7 mln $**).
  - **44 425–44 590 $** — dołki z 21–22.12.
  - **43 630–43 810 $** — dołki z 15, 17 i 18.12; głębiej **42 450 $** (16.12) i **40 788 $** (minimum 90 dni, 05.12).
- **Opory:**
  - **47 922–48 086 $** — szczyty z ostatnich 24h i z 23.12 (oraz psychologiczne **48 000 $**, wskazywane też przez Ali Martineza).
  - **49 463–49 500 $** — **średnia cena zakupu wszystkich monet w sieci** (49 463 $, 23.12) i szczyt wybicia z 22.12 (49 500 $). To główny opór, który zatrzymał poprzedni skok.
  - **50 437–51 134 $** — szczyty z 9–10.12; wyżej **56 983 $** (średnia cena zakupu monet krótkoterminowych posiadaczy, 23.12).

---

## 5. SOL
*(Na podstawie `sol.md`, `dzwignia.md`, `makro-etf.md` i świec Coinbase. Sieć Solana działa bez incydentów — brak ostrzeżenia na górze sekcji.)*

**Cena:** **59,48 $** (Coinbase, otwarcie świecy 08:00 CET; 24h: **+1,68%** / 7d: **+6,42%**). W `sol.md` CoinGecko (07:40 CET) podawał 59,60 $ (+2,03% / +7,42%), a Coinbase 59,61 $ (+2,04%) — niewielka różnica wynika z godziny odczytu.

**Ważne poziomy** *(świece dzienne i godzinowe Coinbase)*
- **Wsparcia:** **57,85 $** (dołek 23.12) / **56,4–56,6 $** (dołki 21–22.12; tu także szacowane skupisko longów ok. 56,45–57,04 $) / **54,6 $** (dołki 14–15.12 i 18.12) / **52,9 $** (dołek 16.12) / **52,1 $** (minimum 90 dni, 04.12).
- **Opory:** **59,81 $** (szczyt z ostatnich 24h) / **60,45 $** (szczyt 23.12) / **60,7–61,5 $** (szczyty 19–20.12) / **62,4 $** (szczyt 22.12) / **63,25 $** (szczyt 09.12).

**ETF**  
Sesja 23.12 (środa): **0,00 mln $** netto (wstępne, SoSoValue API i Farside zgodne; poprzednia sesja 22.12 również 0,0 mln $). Ostatnie 5 sesji (17–23.12): **−6,39 mln $** (SoSoValue API); bieżący tydzień (21–23.12, 3 sesje): **−6,39 mln $**. Łącznie od startu: **+1 378 mln $** (Farside).

**Stablecoiny i sieć**
- **Podaż stablecoinów na Solanie (DefiLlama):** **12,67 mld $**, zmiana 24h: **−0,83%**, 7d: **−2,90%** (w pliku brak kwotowej zmiany w USD i dokładnej godziny punktu danych).
- **Status sieci (status.solana.com):** **All Systems Operational** — wszystkie komponenty sprawne, brak aktywnych incydentów i zaplanowanych prac.
- **TVL (wartość zablokowana w aplikacjach DeFi, AlphaGrowth, 24.12):** **8,09 mld $** (1d: −0,50% / 7d: +5,85%).
- **Staking (Solscan, 23.12):** **416,18 mln SOL** (≈24,63 mld $), zmiana 7d: **+0,07%**.
- **Duże przelewy SOL (Whale Alert, 24h):** brak transferów powyżej progu 20 mln $.

**Dźwignia**
- **Więcej pozycji w pobliżu ceny (±3%) obstawia spadek (shorty):** szacowane paliwo likwidacji to **80,6 mln $** shortów nad ceną wobec **25,7 mln $** longów pod ceną (ponad 3,1× więcej po stronie shortów; ByKaranteli, 24.12, 07:33 CET).
- **Otwarte pozycje z dźwignią (OI):** wg `dzwignia.md` (8 giełd, 24.12, 07:41 CET) **2,04 mld $** (+1,8% vs poprzedni pomiar; **17. percentyl roku** w relacji do kapitalizacji — rynek bez przegrzania). W `sol.md` (Coinalyze, 4 rynki): **1,08 mld $** (+0,47%), finansowanie neutralne (+0,009% do +0,010% / 8h). Na Hyperliquid (AlphaGrowth): OI ok. 281 mln $, finansowanie lekko dodatnie (ok. +8,0% rocznie).
- **Likwidacje 23.12:** łącznie ok. **6,2–6,3 mln $** (longi 4,2–4,3 mln $ / shorty 2,0 mln $ — niewielka skala, minimalna różnica zaokrągleń między `sol.md` a Coinalyze w `dzwignia.md`).
- **Skupiska (szacunek modelu ByKaranteli, nie prawdziwe zlecenia):** największe 1-procentowe pasmo longów w zasięgu 7% to **37,6 mln $** ok. 4,1–5,1% pod ceną (ok. 56,45–57,04 $; poniżej progu 48,5 mln $). Paliwo longów do −10% (ok. 53,53 $) to **128,3 mln $** (4,7% wolumenu 24h) — poniżej progów kaskady ≥10%.
- **Czy może znacząco wpłynąć na cenę?** **Nie** — brak przegrzania (17. percentyl roku), a szacowane paliwo longów do −10% pozostaje poniżej progów głębokiej kaskady likwidacji ≥10%. Możliwy jest co najwyżej lokalny ruch o kilka procent.

**Zmiany techniczne**  
Bez zmian (epoka 1123, brak incydentów i ogłoszonych prac na status.solana.com).

---

## 6. Dźwignia i przelewarowanie (BTC)
**Bitcoin** *(na podstawie `dzwignia.md`, 8 giełd, 24.12, 07:41 CET; ByKaranteli 07:31 CET; Coinalyze 23.12 UTC)*
- **W pobliżu ceny (±3%) zdecydowanie więcej pozycji obstawia spadek (shorty).** Szacowane paliwo likwidacji nad ceną to **854,7 mln $ shortów**, wobec **301,1 mln $ longów** pod ceną (ponad 2,8× więcej po stronie shortów). To nagła zmiana względem wczoraj (23.12 było 631,4 mln $ longów vs 356,3 mln $ shortów) — paliwo ±3% szybko się odwraca i nie jest samodzielnym sygnałem kierunku.
- **OI (łączna wartość otwartych pozycji z dźwignią):** **21,06 mld $** (8/8 giełd, **+7,6%** względem wczorajszych 19,57 mld $). W relacji do kapitalizacji to **2,19%** — czyli **99. percentyl roku** wg Coinalyze (prawie rekordowe nasycenie dźwignią w ostatnich 12 miesiącach).
- **Likwidacje z wczoraj (23.12 UTC, Coinalyze):** **34,2 mln $ longów** / **12,2 mln $ shortów** — umiarkowana skala.
- **Główne skupisko pod ceną (szacunek modelu, nie prawdziwe zlecenia):** pasmo longów o wartości **435,7 mln $** leży ok. 4,2–5,1% pod obecną ceną (ok. **45 140–45 570 $**). Pamiętaj: mapy likwidacji to szacunki modeli matematycznych, nie realna księga zleceń.
- **Czy może znacząco wpłynąć na cenę?** **Tak** (ocena specjalisty `dzwignia.md`) — OI/kapitalizacja jest w **99. percentylu roku** przy wyraźnej koncentracji (pasmo longów 435,7 mln $ ok. 4,2–5,1% pod ceną), więc przy impulsie w cienkim, świątecznym handlu dźwignia może wyraźnie przyspieszyć ruch (zarówno wyciśnięcie shortów nad ceną, jak i zjazd o 4–5% w stronę klastra longów). *Zastrzeżenie względem progu głębokiej kaskady ≥10%:* w dzisiejszym pliku brakuje wyliczenia łącznego paliwa BTC do −10% i jego udziału w wolumenie 24h, dlatego obecny odczyt potwierdza podwyższone ryzyko silniejszego ruchu lokalnego (3–5%), ale sam w sobie nie dowodzi jeszcze rzadkiej kaskady ≥10%.

---

## 7. Co może pchać cenę w górę / w dół
**Za wzrostem**
- **Pierwszy dodatni dzień ETF na BTC** od serii odpływów: **+19,82 mln $** (sesja 23.12, wstępne, SoSoValue i Farside zgodne — `makro-etf.md`).
- **Spora pula shortów nad ceną (±3%):** **854,7 mln $** na BTC i **80,6 mln $** na SOL (szacunek ByKaranteli) może działać jak paliwo przy wybiciu w górę, podobnie jak 22.12.
- **Cena BTC trzyma się nad średnią ceną zakupu monet długoterminowych** (**46 424 $**) mimo wczorajszego naruszenia w ciągu dnia (do 46 073 $).
- **Brak przegrzania dźwigni na SOL** (17. percentyl roku) i stabilny staking (+0,07% w 7 dni) oraz TVL (+5,85% w 7 dni).

**Za spadkiem**
- **Ekstremalnie wysokie OI na BTC** (21,06 mld $, **99. percentyl roku**) przy małym ruchu ceny — rynek łatwo może się gwałtownie „wyczyścić” w dół w okolice skupiska longów **45 140–45 570 $** (435,7 mln $).
- **Słabe wskaźniki on-chain z 23.12:** SOPR spadł z 1,008 do **0,9270** (sprzedaż średnio ze stratą 7,3%), MVRV i NUPL się pogorszyły, a ponad połowa monet (ok. 49–51%) jest na granicy zysku i straty.
- **Bilans tygodnia ETF wciąż ujemny:** 5 sesji BTC to **−351,07 mln $**, SOL **−6,39 mln $**.
- **Spadająca podaż stablecoinów na Solanie:** −0,83% w 24h i **−2,90%** w 7 dni (DefiLlama) — mniej „płynnej gotówki” w ekosystemie.
- **Cienka płynność świąteczna** (Wigilia i Boże Narodzenie) zwiększa podatność rynku na nagłe szarpnięcia w obie strony.

**Kalendarz makro (najbliższe 7 dni, czasy CET; źródło: `makro-etf.md`)**
- **24.12 (czw.), zamknięcie 19:00 CET — USA: Wigilia, skrócona sesja NYSE/Nasdaq (13:00 ET)** — **wpływ średni**. Niższa płynność na giełdach i krótszy handel mogą zwiększyć wahania cen krypto przy nawet mniejszych zleceniach.
- **24.12 (czw.), godzina nieustalona — Japonia: wystąpienie prezesa BoJ Uedy (Keidanren)** — **wpływ średni**. Jastrzębia wzmianka o dalszych podwyżkach stóp w Japonii potrafi umocnić jena i osłabić aktywa ryzykowne, w tym BTC.
- **25.12 (pt.), 00:30 CET — Japonia: Tokyo CPI (grudzień, wstępny)** — **wpływ średni**. Wyższa inflacja w Tokio zwiększa presję na bank centralny Japonii i pośrednio może schłodzić nastroje na globalnych rynkach.
- **25.12 (pt.) — USA: Boże Narodzenie, giełdy zamknięte (brak sesji ETF)** — **wpływ niski**. Brak handlu na ETF-ach i zamknięte rynki USA oznaczają bardzo cienki rynek, na którym pojedyncze duże transakcje mogą robić większe skoki.
- **28.12 (pn.), 00:50 CET — Japonia: podsumowanie opinii BoJ (posiedzenie 17–18.12) oraz wstępna produkcja przemysłowa i sprzedaż detaliczna (listopad)** — **wpływ średni**. Nowe szczegóły o nastawieniu BoJ mogą poruszyć kursem jena i wywołać krótkotrwałą zmienność także na krypto w nocy.
- **28.12 (pn.), 14:30 CET — USA: Advance Economic Indicators (listopad, m.in. bilans handlu towarami)** — **wpływ niski**. To dane drugorzędne, które rzadko samodzielnie przestawiają rynek kryptowalut, chyba że mocno rozminą się z oczekiwaniami.
- **29.12 (wt.), 15:00 CET — USA: indeks cen domów S&P/Case-Shiller (październik)** — **wpływ niski**. Dane są opóźnione i mają niewielkie przełożenie na codzienne decyzje inwestorów na rynku BTC i SOL.
- **29.12 (wt.), 16:00 CET — USA: zaufanie konsumentów Conference Board** — **wpływ średni**. Wyraźnie słabszy odczyt może ożywić obawy o spowolnienie gospodarki i uderzyć w ryzykowne aktywa.
- **30.12 (śr.), 15:45 CET — USA: Chicago PMI (grudzień)** — **wpływ niski**. Regionalny wskaźnik aktywności w przemyśle ma zwykle ograniczone i krótkotrwałe znaczenie dla krypto.
- **30.12 (śr.), 20:00 CET — USA: protokół z posiedzenia FOMC (8–9.12.2026)** — **wpływ wysoki**. Zapis dyskusji Rezerwy Federalnej o przyszłych stopach procentowych może mocno przestawić oczekiwania rynku akcji i kryptowalut.
- **31.12 (czw.), 14:30 CET — USA: wnioski o zasiłek dla bezrobotnych** — **wpływ średni**. Wyraźne odchylenie od prognoz na słabszym końcoworocznym rynku może wywołać krótkie wahania na BTC i SOL.

*Uwaga: ocena poziomu wpływu i ryzyka ma charakter wyłącznie informacyjny i nie jest poradą inwestycyjną.*

---

## 8. Co mówią analitycy
*(Na podstawie `analitycy.md`. Wpisy sprzed ponad 48 h oznaczono wyraźnie jako **>48 h**.)*
- **Michaël van de Poppe** (23.12, 20:45 CET): BTC krąży wokół dziennej średniej 21-MA jako oporu; spodziewa się wybicia w górę śladem indeksu Nasdaq jako pierwszego sygnału odwrócenia trendu i utrzymuje pozycję na wzrost (dokupił też altcoiny ONDO i NEAR). [wpis](https://x.com/i/status/2135824009979932734) — **kierunek: wzrost**.
- **Ali Martinez** (23.12, 20:18 CET): BTC konsoliduje w symetrycznym trójkącie na wykresie godzinowym (strefa 45 000–48 000 $ bez wyraźnego kierunku); wybicie ponad **48 000 $** otwierałoby drogę do **56 000 $**, a spadek pod **45 000 $** w stronę **37 000 $**. [wpis](https://x.com/i/status/2135817452022067663) — **kierunek: boczny**.
- **Rekt Capital** (22.12, 18:53 CET): podsumowuje 4-letni cykl Bitcoina — 2025 jako szczyt hossy, 2026 jako rok bessy, a 2027 jako rok budowania dna przed kolejną falą wzrostów. [wpis](https://x.com/i/status/2135433634916315523) — **kierunek: boczny**.
- **Benjamin Cowen** (22.12, 16:57 CET — *oraz starsze >48 h: 22.12, 06:03 i 21.12, 09:33 CET*): same tytuły i linki do nagrań („Bitcoin: The Capitulation Process”, wywiad, „DXY Faces Resistance”), bez jawnej tezy cenowej. [wpis](https://x.com/i/status/2135404424545677677) — **brak tezy**.
- **Checkmate** (odpowiedź z 22.12, 09:30 CET; główny wpis z 22.12, 01:39 CET — **>48 h**): uważa, że „szczęki asymetrii” dla Bitcoina są najszersze, jakie widział, i że BTC „kwitnie, gdy jest znienawidzony” przez główny nurt. [wpis](https://x.com/i/status/2135173421046940091) — **kierunek: wzrost**.
- **Brak nowych wypowiedzi w oknie 72 h:** Willy Woo, PlanB.

**Whale Alert (ostatnie 24 h, CET; obserwacja, kierunek nie dowodzi zamiaru sprzedaży ani trzymania):**
- 24.12, 01:41 — **2 384 BTC** (ok. 112,3 mln $) z Gemini na nieznany portfel (z giełdy) — [wpis](https://x.com/i/status/2135898595790295290)
- 23.12, 22:21 — **2 499 BTC** (ok. 117,3 mln $) z nieznanego portfela na Binance (na giełdę) — [wpis](https://x.com/i/status/2135848347697123825)
- SOL: brak dużych przelewów powyżej progu 20 mln $. Przepływy BTC na/z giełd prawie się zrównoważyły (różnica ok. 115 BTC na korzyść wpłat).

**Wniosek:** głosy analityków są ostrożnie pozytywne albo wyczekujące („boczny” między 45 000 a 48 000 $), bez wyraźnych prognoz załamania. Gdy większość obserwatorów patrzy neutralnie lub w górę, a dźwignia na BTC jest w 99. percentylu roku, rynek pozostaje podatny na niespodziewany ruch w stronę większego bólu.

---

## 9. Scenariusze
**Najbardziej prawdopodobny** — nerwowa konsolidacja w świątecznym handlu: BTC między **46 070 a 48 100 $** (z testem oporu ok. 48 000 $ lub ponownym sprawdzeniem 46 424 $), SOL w przedziale **57,8–60,5 $**. Niska płynność w Wigilię i Boże Narodzenie sprzyja krótkim „szpilom” bez trwałego kierunku.

**Jeśli ma iść w górę** — zgodnie z regułą o równorzędnej wadze wyciśnięcia shortów przy OI w ≥95. percentylu: wybicie nad **48 086 $** uruchamia część z **854,7 mln $** szacowanych shortów nad ceną i otwiera drogę do ponownego testu **49 463–49 500 $** (średnia cena zakupu wszystkich monet w sieci i szczyt z 22.12). Dopiero trwałe zamknięcie dnia ponad tym pasmem poprawiłoby obraz w średnim terminie. Dla SOL: przebicie **60,45 $**, dalej **61,5–62,4 $**.

**Jeśli ma iść w dół** — zamknięcie pod **46 424 $** i zejście pod wczorajszy dołek **46 073 $** kieruje kurs w stronę dużego skupiska longów przy **45 140–45 570 $** (435,7 mln $ wg modelu), a przy jego wybiciu do **44 425–44 590 $**. Dla SOL: spadek pod **57,85 $**, test **56,4–56,6 $** (strefa skupiska longów 37,6 mln $), dalej **54,6 $**.

**Scenariusz sprzeczny z nastrojami** *(nastroje analityków są łagodnie pozytywne/neutralne, a w pobliżu ceny dominują shorty)* — **„podwójna pułapka” w cienkim handlu**: najpierw krótkie wybicie nad **48 000 $**, które zbiera część shortów i przyciąga nowych kupujących na dźwigni, a potem gwałtowna zawrotka i zjazd o ok. 4–5% w stronę skupiska longów **45 140–45 570 $** (z testem 44 500 $). **Efekty drugiego rzędu:** (1) przy SOPR **0,9270** kolejne zejście pod 46 424 $ mogłoby nasilić sprzedaż na stracie u krótkoterminowych posiadaczy; (2) na otwarciu po świętach słabszy sentyment łatwo przywróciłby odpływy z ETF po wczorajszym drobnym napływie +19,82 mln $; (3) w 7-dniowym spadku podaży stablecoinów na Solanie (−2,90%) słabszy BTC zwykle mocniej ciąży SOL; (4) odwrotny wariant — czyste wybicie nad 49 500 $ z pomocą 854,7 mln $ shortów — zmusiłoby fundusze i krótkoterminowych traderów do szybkiego zamykania zakładów na spadek przy pustym świątecznym arkuszu.

<details>
<summary>10. Czego brakuje (kliknij, aby rozwinąć)</summary>

- **Pliki z `/workspace/krypto-raport/sekcje/2026-12-24/`:** odczytane wszystkie 5 — `on-chain.md`, `dzwignia.md`, `sol.md`, `analitycy.md`, `makro-etf.md`. Brakujących lub pustych: brak.
- **Zgłoszone braki i rozbieżności:**
  - `on-chain.md`: Explore21 nie publikuje NUPL, SOPR ani średniej ceny zakupu monet długoterminowych (tylko BlockHorizon); konektor CryptoQuant MCP niepodłączony; dane za 24.12 jeszcze nieopublikowane; podaż w zysku różni się między źródłami o **1,71 pkt proc.** (49% vs 50,71%), a średni koszt krótkoterminowych o ok. 10,43 $.
  - `dzwignia.md`: brak wyliczenia łącznego paliwa BTC do −10% i jego udziału w wolumenie 24h (dla SOL oba podane), więc ocenę kaskady ≥10% dla BTC trzeba traktować ostrożniej.
  - `sol.md`: brak kwotowej zmiany podaży stablecoinów w USD i dokładnej godziny punktu DefiLlama; różne wartości OI między `dzwignia.md` (2,04 mld $, 8 giełd) a `sol.md` (1,08 mld $, 4 rynki Coinalyze) z powodu innego zakresu giełd; drobna różnica ceny SOL vs open 08:00 CET (59,60 $ z 07:40 vs 59,48 $ z 08:00).
  - `makro-etf.md`: przepływy ETF za 23.12 są wstępne (TFTC jeszcze nie opublikował sesji 23.12; SoSoValue i Farside zgodne dla BTC i SOL). Godzina wystąpienia prezesa BoJ Uedy w dniu 24.12 nieustalona.
- **Dane starsze niż 48 godzin:** główny wpis Checkmate (22.12, 01:39 CET — ok. 54 h) oraz starsze materiały Benjamina Cowena (22.12, 06:03 CET oraz 21.12, 09:33 CET). Wszystkie pozostałe dane (ceny, on-chain z 23.12, dźwignia, SOL, ETF z 23.12, pozostałe wpisy analityków i Whale Alert) są świeższe niż 48 h.
- Pełny raport jest zapisany lokalnie (`/workspace/krypto-raport/2026-12-24-raport.md`) i na GitHubie.

</details>

## 11. Podsumowanie
Ostatnia doba była spokojniejsza niż skok z 22.12: BTC krążył między **46 073 a 47 922 $** i rano otworzył się na **47 565 $** (+0,74% w 24h; +5,58% w 7 dni), a SOL na **59,48 $** (+1,68% w 24h; +6,42% w 7 dni). Obraz z sieci (dane za 23.12) lekko się pogorszył względem dnia wcześniej — sprzedaż znów odbywała się średnio ze stratą (SOPR 0,9270), MVRV spadł do 0,950, a podaż w zysku krąży wokół połowy rynku. Cena BTC wciąż jednak utrzymuje się powyżej średniej ceny zakupu monet długoterminowych (**46 424 $**), pozostając poniżej średniego kosztu wszystkich monet (**49 463 $**) i krótkoterminowych (**56 983 $**).

Za trzymaniem rąk w spokoju przemawia to, że kluczowy poziom 46 424 $ wytrzymał wczoraj w zamknięciu dnia, ETF na BTC przerwał serię odpływów małym plusem (+19,82 mln $), sieć Solana działa bez zakłóceń, a jej rynek dźwigni nie jest przegrzany (17. percentyl roku). Dodatkowo przy cenie BTC jest dziś prawie trzy razy więcej paliwa shortów niż longów (±3%), więc w górę również jest miejsce na szybki ruch.

Z drugiej strony nie można pomijać ryzyka: wartość otwartych pozycji z dźwignią na BTC urosła do **21,06 mld $ (99. percentyl roku)**, a cienka płynność w Wigilię i Boże Narodzenie ułatwia gwałtowne ruchy. Co mogłoby skłonić hodlera do przemyślenia zmiany nastawienia (to nie porada, tylko lista konkretnych warunków): dla BTC — trwałe zamknięcie dnia pod **46 073 $** i wejście w strefę **45 140–45 570 $** (a później pod 44 425 $); dla SOL — zejście pod **56,4–56,6 $** i **54,6 $**. Wyraźna poprawa obrazu nastąpiłaby po trwałym wyjściu BTC powyżej **49 463–49 500 $** (średnia cena zakupu wszystkich monet), a SOL powyżej **62,4 $**.

**Postmortem**  
Wczorajszy scenariusz bazowy (konsolidacja BTC 46 600–48 100 $, SOL 56,4–60,5 $ i większy ruch przy PCE o 14:30 CET) dobrze opisał kierunek i moment wahnięcia — faktycznie po 14:30 CET wolumen wzrósł i BTC zszedł na chwilę do **46 073 $** (527 $ poniżej dolnej granicy przedziału), po czym wrócił nad 46 600 $ i rano dotarł do 47 565 $; SOL w całości zmieściła się w przedziale (57,85–59,81 $). Potwierdziła się też wcześniejsza lekcja, że paliwo ±3% szybko się odwraca (z longów 23.12 na shorty 24.12) — nie powinno się na nim opierać kierunku. Do metodologii (kolejka pending) dopisano regułę, by przy braku danych paliwa BTC do −10% w `dzwignia.md` zawsze jawnie oddzielać ryzyko ruchu lokalnego (3–5%) od głębokiej kaskady ≥10%. Wszystkie 5 plików specjalistów było gotowych przed 08:00 CET.

---
**To nie jest rekomendacja kupna ani sprzedaży.**  
---
