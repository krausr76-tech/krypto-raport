# Raport — BTC i SOL — 27 grudnia 2026 (poranny)

**Data raportu:** 2026-12-27  
**Zakres czasowy danych:** 20–27 grudnia 2026 (świece Coinbase do 27.12, 08:00 CET; dane on-chain za 26.12; ostatnia sesja ETF za 24.12)  
**Autor:** Bot Krypto Raport  

---

## 1. Najważniejsze
- **Ceny na 27.12, godz. 08:00 CET (Coinbase, otwarcie świecy 1h):** Bitcoin **49 292,13 USD** (zmiana 24h: **+0,74%**; 7d: **+6,00%**), Solana **60,03 USD** (zmiana 24h: **+0,40%**; 7d: **+0,92%**). W ostatnich 24 godzinach oba aktywa poruszały się w spokojnym, świąteczno-weekendowym zakresie: BTC **48 619,65–49 701,39 USD**, SOL **59,37–60,43 USD**.
- **Dźwignia na BTC mocno się uspokoiła tuż przy cenie, ale ryzyko głębszego ruchu nadal wisi w tle:** w ciągu doby przewaga longów (zakładów na wzrost) w zasięgu ±3% spadła z **3,77×** do zaledwie **1,11×** (**460,5 mln USD** longów pod ceną vs **413,7 mln USD** shortów nad ceną, ByKaranteli 27.12, 07:31 CET). Jednocześnie łączna wartość otwartych pozycji względem kapitalizacji rynku (**OI/MC**) wciąż jest na **99. percentylu roku** (wyżej niż w 99% dni ostatnich 12 miesięcy), a przy mniejszym weekendowym handlu paliwo longów do −10% stanowi już **9,6% wolumenu 24h** (dzień wcześniej 8,3%).
- **Pozycja BTC względem średnich kosztów zakupu:** cena otwarcia 08:00 CET (**49 292,13 USD**) jest **powyżej** średniej ceny zakupu posiadaczy długoterminowych (**46 374,83 USD**, +6,29%), minimalnie **poniżej** średniej ceny zakupu wszystkich monet w sieci (**49 426,47–49 426,58 USD**, −0,27%) i wyraźnie **poniżej** średniej ceny zakupu posiadaczy krótkoterminowych (**56 923,63–56 928,13 USD**, −13,41%).
- **ETF-y bez nowych sesji przez święto i weekend:** ostatnie finalne dane pochodzą z czwartku **24.12.2026** (dane starsze niż 48 h): BTC **+281,71 mln USD**, SOL **+4,11 mln USD** (SoSoValue API; zgodne z Farside). Kolejna sesja w USA dopiero w poniedziałek **28.12**.

## 2. Co mówią dane on-chain
Dane pochodzą z pliku `on-chain.md` (źródła pierwotne: Explore21 i BlockHorizon) i obejmują ostatnią zamkniętą dobę **26.12.2026** (odczyt **27.12, 07:32 CET**; dzień 27.12 nie jest jeszcze zamknięty).

- **Gdzie jesteśmy w cyklu (obserwacja z danych):** rynek pozostaje w **dolnej fazie cyklu**, tuż pod średnim kosztem nabycia wszystkich monet w sieci. Posiadacze długoterminowi są średnio lekko na plusie, a krótkoterminowi wciąż na wyraźnej stracie.
- **Średnie koszty zakupu (względem zamknięcia 26.12 = 49 306,39 USD wg Explore21/BlockHorizon; zbieżne z zamknięciem Coinbase 49 303,86 USD):**
  - Monety długoterminowych posiadaczy (**LTH** — adresy trzymające BTC długo) były kupowane średnio po **46 374,83 USD** (BlockHorizon). Cena jest **powyżej** o **+6,3%**.
  - Wszystkie monety w sieci były kupowane średnio po **49 426,47 USD** (Explore21) / **49 426,58 USD** (BlockHorizon). Cena jest **poniżej** o **−0,2%**.
  - Monety krótkoterminowych posiadaczy (**STH** — nowsi kupujący) były kupowane średnio po **56 928,13 USD** (Explore21) / **56 923,63 USD** (BlockHorizon). Cena jest **poniżej** o **−13,4%**.
- **MVRV (stosunek ceny rynkowej do średniego kosztu wszystkich monet):** **0,998** (Explore21: 0,99757; BlockHorizon: 0,9976; 26.12). Wartość minimalnie poniżej 1 oznacza, że rynek jako całość wycenia BTC tuż poniżej średniej ceny zakupu wszystkich monet.
- **NUPL (łączny niezrealizowany zysk lub strata w sieci jako % wartości rynku):** **−0,002438** (BlockHorizon, 26.12). Wynik jest praktycznie na zerze z lekkim minusem (−0,2%) — sieć nie ma teraz ani euforii, ani głębokiej kapitulacji.
- **SOPR (czy sprzedawane w danym dniu monety wychodzą z zyskiem czy ze stratą):** **0,9959** (BlockHorizon, 26.12). Monety poruszające się w sieci były w piątek sprzedawane średnio z małą stratą **0,4%**.
- **Ile monet jest na plusie (Supply in profit):** **53,75%** (Explore21) / **54,18%** (BlockHorizon) — dane z 26.12. Różnica między źródłami wynosi już tylko **0,43 pkt proc.** (dzień wcześniej 0,79 pkt proc.).

*Uwaga do spójności źródeł:* Explore21 nie publikuje NUPL, SOPR ani kosztu posiadaczy długoterminowych, dlatego te trzy liczby pochodzą wyłącznie z BlockHorizon. Kontrola matematyczna (NUPL ≈ 1 − 1/MVRV = −0,002436 / −0,002406) potwierdza spójność danych BlockHorizon (−0,002438).

## 3. Kluczowe liczby
Wszystkie porównania „cena powyżej / cena poniżej” dotyczą ceny BTC z wiersza „Cena BTC” (**49 292,13 USD**, Coinbase, 27.12, 08:00 CET).

| Co | Wartość | Skąd |
|----|--------|------|
| Cena BTC | **49 292,13 USD** (24h: **+0,74%**; 7d: **+6,00%**; 27.12, 08:00 CET) | Coinbase (świece 1h) |
| Cena SOL | **60,03 USD** (24h: **+0,40%**; 7d: **+0,92%**; 27.12, 08:00 CET) | Coinbase (świece 1h) |
| Średnia cena, po której monety długoterminowych zostały kupione | **46 374,83 USD** (**cena powyżej** o +6,29%; dane z 26.12) | `on-chain.md` (BlockHorizon, odczyt 27.12, 07:32 CET) |
| Średnia cena, po której wszystkie monety w sieci zostały kupione | **49 426,47–49 426,58 USD** (**cena poniżej** o −0,27%; dane z 26.12) | `on-chain.md` (Explore21 / BlockHorizon, odczyt 27.12, 07:32 CET) |
| Średnia cena, po której monety krótkoterminowych zostały kupione | **56 923,63–56 928,13 USD** (**cena poniżej** o −13,41%; dane z 26.12) | `on-chain.md` (Explore21 / BlockHorizon, odczyt 27.12, 07:32 CET) |
| Ile pieniędzy wpłynęło do funduszy ETF na BTC lub z nich wypłynęło | **+281,71 mln USD** (sesja **24.12.2026**, dane **finalne**, starsze niż 48 h; tydzień 18–24.12: **+19,99 mln USD**, 21–24.12: **+7,44 mln USD**). ETF na SOL: **+4,11 mln USD** (24.12, finalne; tydzień: **−2,28 mln USD**) | `makro-etf.md` (SoSoValue API / Farside / TFTC) |
| Łączna wartość otwartych pozycji z dźwignią, BTC / SOL | BTC: **18,50 mld USD** (−2,6% vs poprz. pomiar; OI/MC 1,87%, **99. percentyl roku**) / SOL: **2,22 mld USD** (+2,4% vs poprz. pomiar; OI/MC 6,20%, **22. percentyl roku**) — 27.12, 07:35 CET | `dzwignia.md` (8 giełd; percentyl wg Coinalyze) |
| Ile pozycji z dźwignią może zostać przymusowo zamkniętych przy ruchu ceny o 3% w górę lub w dół, BTC / SOL (szacunek modelu) | BTC: w dół **460,5 mln USD** / w górę **413,7 mln USD** (27.12, 07:31 CET). SOL: w dół **29,8 mln USD** / w górę **29,4 mln USD** (07:31 CET, `dzwignia.md`; odczyt 07:51 CET w `sol.md`: w dół **25,2 mln USD** / w górę **34,6 mln USD**) | `dzwignia.md` / `sol.md` (ByKaranteli LiqMap) |
| Duże przelewy na giełdy i z giełd w ostatnich 24h (powyżej progu) | **Brak powyżej progu** (BTC ≥1 000 BTC lub ≥50 mln USD; SOL ≥20 mln USD) | `analitycy.md` (Whale Alert) |

## 4. Ważne poziomy
**Bitcoin** (świece dzienne i godzinowe Coinbase na 27.12, 08:00 CET + dane on-chain z 26.12)
- **Najbliższe wsparcia (miejsca, gdzie kupujący ostatnio bronili ceny):**
  - **48 620–49 100 USD** — wczorajszy dołek z 26.12 (48 619,65 USD o 11:00 CET) oraz dzisiejszy poranny dołek (49 100,04 USD). Wczoraj właśnie ta strefa zatrzymała spadek.
  - **47 500–47 813 USD** — strefa wskazywana przez analityka Ali Martineza (47 500 USD) oraz okolice −3% od obecnej ceny (~47 813 USD), gdzie kończy się najbliższe paliwo lewarowanych longów.
  - **46 850 USD** — dołek z 24.12.
  - **46 375 USD** — średnia cena, po której monety długoterminowych posiadaczy zostały kupione (BlockHorizon, 26.12). Ważna psychologiczna granica obrony trendu.
  - **46 073 USD i 44 425–44 587 USD** — dołek z 23.12 oraz dołki z 21–22.12 (okolice −10% od obecnej ceny = ~44 363 USD). Głębsze dno 30 dni to **40 788 USD** (5.12).
- **Najbliższe opory (miejsca, gdzie wcześniej pojawiała się sprzedaż):**
  - **49 426–49 433 USD** — tuż nad ceną znajduje się średni koszt wszystkich monet w sieci (**49 426–49 427 USD**, 26.12) oraz dzisiejszy szczyt (49 433 USD).
  - **49 701–50 106 USD** — wczorajszy szczyt sesji 24h (49 701 USD o 19:00 CET) i szczyt dobowy z 26.12 (50 106 USD).
  - **50 681–51 134 USD** — szczyt z 25.12 (50 681 USD) oraz szczyt z 9.12 (51 134 USD). Trwałe wybicie ponad tę strefę to główny warunek potwierdzenia ruchu w górę.
  - **53 528 USD** — szczyt z 4.12.
  - **56 924–56 928 USD** — średnia cena, po której monety krótkoterminowych posiadaczy zostały kupione (26.12). Duży opór w szerszym horyzoncie, zbieżny z celami analityków na X (55–58 tys. USD).

## 5. SOL
**Cena:** **60,03 USD** (zmiana 24h: **+0,40%** / 7d: **+0,92%**) — Coinbase SOL-USD, otwarcie świecy 1h z 27.12, 08:00 CET. Zakres ostatnich 24h: **59,37–60,43 USD**. *(Dla porównania w `sol.md`: CoinGecko ok. 07:50 CET podał 60,03 USD, 24h +0,40% / 7d +1,09%, a Coinbase 24h +0,44%.)*

**Ważne poziomy** (Coinbase, świece dzienne)  
- **Wsparcia:** **59,37 USD** (dołek 27.12) / **59,51 USD** (dołek 26.12) / **58,74 USD** (dołek 24.12) / **57,85 USD** (dołek 23.12) / **56,42–56,55 USD** (dołki 21–22.12) / **54,58–54,62 USD** (dołki 14–15.12 i 18.12). Dno 30 dni: **52,10 USD** (4.12).
- **Opory:** **60,14–60,21 USD** (szczyt poranny 27.12) / **60,43 USD** (szczyt 24h z 26.12, 19:00 CET) / **60,56 USD** (dołek 25.12) / **61,51 USD** (szczyt 26.12) / **62,19 USD** (szczyt 24.12) / **62,65 USD** (szczyt 25.12) / **63,25 USD** (szczyt 9.12). Wyżej: **69,76 USD** (szczyt 4.12).

**ETF**  
- Ostatnia sesja (**24.12.2026, czw. — dane finalne, starsze niż 48 h**): **+4,11 mln USD netto** (SoSoValue API; Farside: **+4,1 mln USD**, wszystko do GSOL, pozostałe fundusze 0,0 mln USD; poprzednia sesja 23.12: 0,0 mln USD).
- Bilans ostatnich 5 sesji (18–24.12) oraz bieżącego tygodnia (21–24.12): **−2,28 mln USD** (SoSoValue API).
- Łączny napływ od startu: **+1 389 mln USD** (SoSoValue) vs **+1 382 mln USD** (Farside) — różnica 7 mln USD między metodologiami dostawców.
- Brak nowszej sesji: 25.12 święto w USA, 26–27.12 weekend.

**Stablecoiny i sieć**  
- **Podaż stablecoinów na Solanie (DefiLlama, 27.12, 00:00 UTC / 01:00 CET):** **12,73 mld USD** (zmiana 24h: **+0,67%** / 7d: **−1,09%**). Krótkoterminowe odbicie dobowe po spadku dzień wcześniej.
- **Status sieci Solana (status.solana.com, 27.12):** **All Systems Operational** — wszystkie komponenty sprawne, brak aktywnych incydentów i zaplanowanych prac.
- **TVL (łączna wartość środków zablokowanych w aplikacjach DeFi na Solanie):** **8,13 mld USD** (1d: −1,70% / 7d: −0,61% względem 20.12; AlphaGrowth, stan na 27.12; alternatywna metryka łańcucha AlphaGrowth za 26.12: 8,27 mld USD).
- **Staking (zablokowane SOL zabezpieczające sieć):** **416,88 mln SOL** (≈24,98 mld USD, stan na 26.12, opóźnienie 1 dzień; 7d: **+0,57%** względem 19.12, Solscan).
- **Duże transfery SOL (Whale Alert, 24h):** brak powyżej progu 20 mln USD.

**Dźwignia** (szacunki modeli, nie prawdziwe zlecenia)  
- Dźwignia na SOL jest **umiarkowana, bez przegrzania**. W pobliżu ceny (±3%) obraz jest **mieszany między dwoma odczytami oddalonymi o 20 minut**: o **07:31 CET** (`dzwignia.md`, ByKaranteli) była praktycznie równowaga z minimalną przewagą longów (**29,8 mln USD** longów pod ceną vs **29,4 mln USD** shortów nad ceną, 1,01×), natomiast o **07:51 CET** (`sol.md`, ByKaranteli) przewagę miały już **shorty** (**34,6 mln USD** nad ceną vs **25,2 mln USD** longów pod ceną, ok. **1,4× więcej**; najbliższe skupisko shortów 0,93 mln USD przy 60,14 USD, longów 1,0 mln USD przy 59,37 USD).
- **OI (łączna wartość otwartych pozycji z dźwignią):** **2,22 mld USD** na 8 giełdach (+2,4% vs poprz. pomiar; OI/MC 6,20%, zaledwie **22. percentyl roku** wg Coinalyze; `dzwignia.md`, 07:35 CET). Węższy koszyk Coinalyze (Binance USDT + COIN-M, Bybit, OKX; `sol.md`, 07:51 CET): ok. **1,10 mld USD** (+0,3% w 24h).
- **Funding (koszt utrzymania pozycji z dźwignią co 8 h) i on-chain perpy:** blisko zera i mieszany — Binance USDT **+0,007%**, Binance COIN-M **−0,002%**, OKX **−0,001%**, Bybit **−0,004%**. Na zdecentralizowanym Hyperliquid OI to ok. **290 mln USD**, funding dodatni ok. **+9,9% rocznie** (AlphaGrowth).
- **Likwidacje (zrealizowane):** niskie, z przewagą longów — dzień UTC 26.12 wg Coinalyze (`dzwignia.md`): long **2,6 mln USD** / short **0,2 mln USD**; kroczące 24h (4 rynki, 26.12 08:00–27.12 07:00 CET, `sol.md`): long **0,87 mln USD** / short **0,29 mln USD** (razem 1,2 mln USD); ByKaranteli 24h: **2,0 mln USD** (long 1,6 / short 0,41 mln USD).
- **Ocena ryzyka kaskady ≥10%:** największe pasmo longów (1% szerokości) w zasięgu 7% pod ceną to **28,3 mln USD** (ok. 3,0–3,9% pod ceną — znacznie poniżej progu **60,0 mln USD**), a całe paliwo longów do −10% to **93,1 mln USD** (9,8% wolumenu 24h). Ryzyko oceniono jako **średnie (brak kaskady ≥10%)**.
- **Czy może znacząco wpłynąć na cenę?** **Nie** — paliwo likwidacji SOL jest poniżej progów głębokiej kaskady ≥10%. Możliwe są jedynie lokalne szarpnięcia ceny rzędu 2–5% (gdyby BTC mocno ruszył, SOL podąży za nim z większą zmiennością).

**Zmiany techniczne**  
Bez zmian (epoka 1126, brak incydentów i ogłoszonych prac na status.solana.com).

## 6. Dźwignia i przelewarowanie (BTC)
**Bitcoin**  
- **W pobliżu ceny (±3%) jest dziś prawie równowaga, z minimalną przewagą longów (zakładów na wzrost):** pod ceną znajduje się **460,5 mln USD** pozycji long, a nad ceną **413,7 mln USD** pozycji short (stosunek **1,11×**, ByKaranteli LiqMap, 27.12, 07:31 CET). To ogromne schłodzenie w porównaniu z wczoraj, kiedy przewaga longów sięgała **3,77×** (**1,17 mld USD** longów vs **309,9 mln USD** shortów).
- **OI (łączna wartość otwartych pozycji z dźwignią na 8 giełdach):** **18,50 mld USD** (**−2,6%** względem poprzedniego pomiaru; pobrane 27.12, 07:35 CET). Relacja OI do wartości całego rynku Bitcoina (**OI/MC**) wynosi **1,87%** i wciąż utrzymuje się na **99. percentylu roku** (wg Coinalyze dla Binance+Bybit+OKX).
- **Zrealizowane likwidacje (poprzedni dzień UTC 26.12, Coinalyze):** long **20,2 mln USD** / short **8,4 mln USD** — spokojny dzień, który jednak zdjął część przelewarowanych longów po teście 48 620 USD.
- **Paliwo do głębszego spadku (szacunek modelu ByKaranteli — nie są to prawdziwe zlecenia):** paliwo longów do **−10%** (okolice ~44 363 USD) wynosi **1,22 mld USD**. Choć w dolarach spadło z wczorajszych **2,20 mld USD**, to przy mniejszym weekendowym wolumenie handlu stanowi teraz aż **9,6% wolumenu 24h** (wczoraj było to 8,3%).
- **Czy może znacząco wpłynąć na cenę?** **Tak** — taka jest ocena źródła `dzwignia.md` (ryzyko: **dość wysokie**). Mimo że w zasięgu ±3% longi i shorty niemal się wyrównały (co zmniejsza ryzyko nagłego lokalnego zrzutu o 2–5%), połączenie **99. percentyla OI/MC**, koncentracji pozycji i niskiej weekendowej płynności (paliwo do −10% = **9,6% wolumenu 24h**) nadal podtrzymuje ryzyko głębszego ruchu lub kaskady rzędu ~10%, gdyby pękło ważne wsparcie (szczególnie 46 375 USD).

## 7. Co może pchać cenę w górę / w dół
**Za wzrostem**
- **Mocny powrót popytu na ETF-y przed świętem:** sesja 24.12 przyniosła **+281,71 mln USD** do ETF-ów BTC i **+4,11 mln USD** do ETF-ów SOL (finalne, SoSoValue API; dane >48 h).
- **Wyczyszczenie skrajnej przewagi longów tuż przy cenie:** w ciągu 24h stosunek longów do shortów w ±3% na BTC spadł z **3,77×** do **1,11×** (ByKaranteli), a w `sol.md` (07:51 CET) nad ceną SOL zebrało się więcej shortów (**34,6 mln USD** vs **25,2 mln USD** longów), co przy odbiciu może dostarczyć paliwa do wybicia w górę.
- **Spokój na sieci Solana i powolny wzrost stakingu:** brak incydentów (status.solana.com), lekki wzrost podaży stablecoinów w 24h (**+0,67%**, DefiLlama) oraz staking **+0,57%** w 7 dni (Solscan).
- **Brak dużych wpłat wielorybów na giełdy:** w ostatnich 24h brak transferów Whale Alert powyżej progu na BTC i SOL (`analitycy.md`).

**Za spadkiem**
- **Utrzymujące się przelewarowanie BTC w szerszym horyzoncie:** OI/MC na **99. percentylu roku** i paliwo longów do −10% sięgające **9,6% wolumenu 24h** przy niskiej weekendowej płynności (`dzwignia.md`).
- **Opór on-chain i psychologiczny nad samą ceną:** BTC ponownie znajduje się minimalnie **poniżej** średniego kosztu wszystkich monet w sieci (**49 426–49 427 USD**, Explore21/BlockHorizon), a wskaźniki MVRV (0,998), NUPL (−0,0024) i SOPR (0,9959) nadal pokazują dolną, niepewną fazę cyklu. Dodatkowo posiadacze krótkoterminowi wciąż są średnio **13,4% pod kreską** (56 924–56 928 USD), co przy odbiciach może zachęcać do sprzedaży „na zero”.
- **Słaby tygodniowy bilans ETF SOL i lekki spadek stablecoinów/TVL SOL w ujęciu 7d:** ETF SOL w ostatnim tygodniu **−2,28 mln USD** (SoSoValue), stablecoiny SOL **−1,09% w 7d** (DefiLlama), TVL **−1,70% w 1d / −0,61% w 7d** (AlphaGrowth).

**Kalendarz makro (najbliższe 7 dni, czasy CET — na podstawie `makro-etf.md`)**
- **28.12 (pn.), 00:50 CET — Japonia: podsumowanie opinii Banku Japonii (BoJ, posiedzenie 17–18.12) + produkcja przemysłowa i sprzedaż detaliczna (listopad, wstępne)** — **wpływ średni**. Jastrzębie sygnały z Japonii potrafią umocnić jena i uruchomić wycofywanie kapitału z ryzykownych aktywów (w tym krypto).
- **28.12 (pn.), 14:30 CET — USA: wstępne wskaźniki handlu i zapasów (Advance Economic Indicators, listopad)** — **wpływ niski**. Dane zwykle nie ruszają rynkiem krypto same z siebie, chyba że mocno zaskoczą i zmienią prognozy wzrostu gospodarki USA.
- **29.12 (wt.), 15:00 CET — USA: indeksy cen domów S&P/Case-Shiller oraz FHFA (październik)** — **wpływ niski**. Pokazują sytuację na rynku nieruchomości i pośrednio presję inflacyjną, ale z dużym opóźnieniem, więc zazwyczaj wywołują małą zmienność na BTC.
- **30.12 (śr.), 15:45 CET — USA: Chicago PMI (indeks aktywności gospodarczej regionu Chicago, grudzień)** — **wpływ średni**. Mocne odchylenie od prognoz może poruszyć rentownościami obligacji i nastrojami na giełdach tuż przed końcem roku.
- **30.12 (śr.), 20:00 CET — USA: protokół z posiedzenia FOMC (banku centralnego USA z 8–9.12.2026)** — **wpływ wysoki**. To najważniejsze wydarzenie tygodnia: bardziej „jastrzębi” ton w sprawie stóp procentowych na 2027 r. może szybko schłodzić akcje i krypto przy cienkiej końcoworocznej płynności.
- **31.12 (czw.), 02:30 CET — Chiny: oficjalne PMI (indeks koniunktury w przemyśle i usługach NBS, grudzień)** — **wpływ średni**. Słabsze dane z Chin mogą pogorszyć globalny apetyt na ryzyko podczas azjatyckiej sesji sylwestrowej.
- **31.12 (czw.), 14:30 CET — USA: tygodniowe wnioski o zasiłek dla bezrobotnych** — **wpływ średni**. Nagły wzrost lub spadek wniosków zmienia oczekiwania co do rynku pracy i przyszłych obniżek stóp w USA.
- **01.01.2027 (pt.) — Nowy Rok, giełdy w USA zamknięte (brak sesji ETF)** — **wpływ niski** (płynnościowy). Brak sesji ETF i niższa aktywność instytucji oznaczają mniejszą głębokość rynku i łatwiejsze krótkie wahania ceny.

*Zastrzeżenie: ocena poziomu wpływu wydarzeń makroekonomicznych ma charakter wyłącznie informacyjny i nie stanowi porady inwestycyjnej.*

## 8. Co mówią analitycy
Na podstawie `analitycy.md` (okno 48–72 h do 27.12, 08:00 CET):

- **Michaël van de Poppe** (25–26.12, ost. 26.12, 22:27 CET — świeże): Zwraca uwagę, że obecny test okolic 50 000 USD na BTC różni się od poprzednich — kurs pierwszy raz od października odzyskał 21-dniową średnią ruchomą na wykresie dziennym i 4h (po likwidacji 180 mln USD shortów). Według niego wybicie ponad **50,8 tys. USD** otwiera drogę do **55–58 tys. USD** (unieważnienie tezy poniżej **40,8–43,4 tys. USD**). Wspomniał też o napływie +281,7 mln USD do ETF-ów BTC (25.12) i przewadze BTC nad złotem w 2027 r. (26.12). [wpis 26.12 (11:00)](https://x.com/i/status/2136763953099510015) · [wpis 26.12 (15:00)](https://x.com/i/status/2136824368424685733) · [wpis 25.12 (13:00)](https://x.com/i/status/2136431784271515793) — **Kierunek: wzrost**.
- **Ali Martinez** (24–26.12 — analiza BTC z 24.12 jest już **starsza niż 48 h**, ok. 66 h): W ostatniej analizie BTC (24.12, 14:21 CET) wskazywał na potencjalne wybicie ponad 48 000 USD z celem **56 000 USD**, dopóki utrzymuje się wsparcie **47 500 USD**. W świeższych wpisach (25–26.12) komentował wyłącznie altcoiny (top 20 w 2026 r. oraz $VVV). [wpis 24.12](https://x.com/i/status/2136089875023528002) · [wpis 25.12](https://x.com/i/status/2136378468971548747) · [wpis 26.12](https://x.com/i/status/2136754376421298579) — **Kierunek: wzrost**.
- **Benjamin Cowen** (26–27.12, ost. 27.12, 05:31 CET — świeże): Udostępnił dwie części wywiadu z @terryharmonic o BTC i rynku (plus wcześniejsze materiały świąteczne), ale we wpisach na X nie podał jawnej tezy cenowej. [wpis 27.12 (05:31)](https://x.com/i/status/2137043601121325248) · [wpis 26.12 (20:07)](https://x.com/i/status/2136901856181801021) — **Kierunek: brak tezy**.
- **Rekt Capital** (25.12, 19:05 CET): Brak merytorycznej analizy — wyłącznie retweet własnego wpisu promocyjnego o darmowym kursie. [wpis 25.12](https://x.com/i/status/2136523705841054197) — **Kierunek: brak tezy**.
- **Checkmate** (24–25.12, ost. 25.12, 03:51 CET — **starsze niż 48 h**): Wpis fundamentalny o limicie 21 mln BTC i weryfikacji w sieci, komentarz o portfelach odpornych na komputery kwantowe oraz życzenia świąteczne — bez nowej tezy cenowej. [wpis 24.12 (09:43)](https://x.com/i/status/2136019906441408561) · [wpis 24.12 (08:40)](https://x.com/i/status/2136004144045650213) — **Kierunek: brak tezy**.
- **Bez nowych wypowiedzi w oknie 72 h:** **Willy Woo**, **PlanB** (ostatni wpis PlanB pochodzi z **14.12.2026, 12:24 CET** — **starszy niż 48 h**).

**Wniosek (1–2 zdania):** W świąteczno-weekendowym oknie aktywność analityków jest niska — jedyni z kierunkową tezą (van de Poppe i starsza analiza Martineza) patrzą w górę (cel 55–58 tys. USD na BTC). Taki optymizm stoi jednak w lekkim kontraście do danych on-chain, według których BTC nadal siedzi minimalnie pod średnim kosztem wszystkich monet i ma wysokie OI/MC.

## 9. Scenariusze
**Najbardziej prawdopodobny**  
Spokojne falowanie przed poniedziałkowym powrotem sesji w USA w zakresie **BTC 48 000–50 500 USD** / **SOL 58,7–61,5 USD**. Skrajna krótkoterminowa przewaga longów na BTC została wczoraj rozładowana (3,77× → 1,11×), brak jest też świeżych wpłat wielorybów na giełdy i danych ETF do poniedziałku. Rynek prawdopodobnie poczeka na pierwszy poniedziałkowy wynik ETF oraz środowy protokół FOMC (30.12, 20:00 CET), zanim obierze wyraźny kierunek.

**Jeśli ma iść w górę**  
BTC odzyskuje średni koszt wszystkich monet (**49 426–49 427 USD**), a przy poniedziałkowym wsparciu napływów ETF wybija ponad **50 681–51 134 USD** (po drodze usuwając część z 413,7 mln USD shortów w zasięgu +3%). Kolejne cele to **53 528 USD** (szczyt z 4.12), a następnie średni koszt zakupu krótkoterminowych posiadaczy (**56 924–56 928 USD** — zbieżne z celami 55–58 tys. USD na X). Dla SOL sygnałem siły będzie wybicie ponad **61,51–62,65 USD** i pokonanie **63,25 USD** (otwierające drogę w stronę **69,76 USD**).

**Jeśli ma iść w dół**  
Przebicie wczorajszego dołka **48 620 USD** ściąga cenę w stronę **47 500–47 813 USD** (wsparcie Martineza i okolice −3%). Jeśli przy płytkim weekendowym lub sylwestrowym handlu pęknie także średni koszt długoterminowych posiadaczy (**46 375 USD**) i dołek z 23.12 (**46 073 USD**), aktywacja głębszych pokładów z paliwa **1,22 mld USD** (do −10%) może zepchnąć BTC do strefy **44 425–44 587 USD** (ok. −9,5% do −10% od 08:00 CET). Dla SOL utrata **58,74 USD** otwiera drogę do **57,85 USD**, **56,42 USD** i **54,58 USD**.

**Scenariusz sprzeczny z nastrojami (i efekty drugiego rzędu)**  
Dominujący ton aktywnych wpisów na X (van de Poppe, Martinez) oraz pamięć czwartkowego napływu ETF (+281,71 mln USD) sugerują, że „rynek zaraz przebije 50,8 tys. USD i ruszy na 55–58 tys. USD”. Scenariusz sprzeczny to **gwałtowne, końcoworoczne wybicie w dół pod 46 375 USD** (zjazd o **~8–10%** w okolice **44 400–44 600 USD**) wywołane np. jastrzębim protokołem FOMC (30.12) albo samym brakiem płynności między świętami a Nowym Rokiem.  
*Efekty drugiego rzędu:* (1) gwałtowne pogorszenie nastrojów u kupujących na grudniowym odbiciu (zjazd SOPR głęboko poniżej 1), (2) efekt domina na altcoinach o wyższej wrażliwości — SOL mogłaby przetestować strefę **52,10–54,58 USD** mimo braku własnej kaskady dźwigni, (3) ryzyko odpływów z ETF-ów w pierwszych sesjach stycznia, ale jednocześnie (4) oczekiwane „przewietrzenie” OI/MC z 99. percentyla, które w dłuższym terminie obniżyłoby ryzyko kolejnych nagłych zjazdów.

<details>
<summary>10. Czego brakuje (kliknij, aby rozwinąć)</summary>

- **Status plików z `/workspace/krypto-raport/sekcje/2026-12-27/`:** odczytano komplet **5/5** plików (`on-chain.md`, `dzwignia.md`, `sol.md`, `analitycy.md`, `makro-etf.md`). Brakujących lub pustych plików: **0**.
- **Braki i rozbieżności w danych:**
  - Konektor **CryptoQuant MCP** nadal nie jest podłączony — danych z `on-chain.md` (Explore21 / BlockHorizon) nie zweryfikowano w CryptoQuant. Explore21 nie publikuje NUPL, SOPR ani kosztu posiadaczy długoterminowych (tylko BlockHorizon).
  - Dane dzienne on-chain za **27.12.2026** nie są jeszcze zamknięte (ostatni punkt to 26.12). Różnica Supply in profit między Explore21 (53,75%) a BlockHorizon (54,18%) wynosi 0,43 pkt proc.
  - **SOL LiqMap (ByKaranteli):** wyraźna zmiana w ciągu 20 minut między plikami — w `dzwignia.md` (07:31 CET) przewaga była minimalnie po stronie longów (29,8 mln vs 29,4 mln USD), a w `sol.md` (07:51 CET) po stronie shortów (34,6 mln vs 25,2 mln USD). Oba odczyty podano jawnie z godziną.
  - **Okna czasowe likwidacji Coinalyze:** `dzwignia.md` używa poprzedniego pełnego dnia UTC (26.12), a `sol.md` kroczących 24h na 4 rynkach (26.12 08:00–27.12 07:00 CET) — dlatego liczby dla SOL różnią się (2,6/0,2 mln USD vs 0,87/0,29 mln USD).
  - **ETF SOL (suma narastająca od startu):** różnica 7 mln USD między SoSoValue (**+1 389 mln USD**) a Farside (**+1 382 mln USD**). Wiodące dzienne przepływy: SoSoValue API (zgodne z Farside).
  - **Drobne różnice źródeł cen:** 24h SOL wg naszych świec Coinbase 1h (open 08:00 CET) to +0,40% (7d +0,92%), natomiast `sol.md` podaje CoinGecko 24h +0,40% / 7d +1,09% i Coinbase 24h +0,44%; zamknięcie BTC 26.12: Coinbase 49 303,86 USD vs on-chain 49 306,39 USD (różnica 2,53 USD).
- **Dane starsze niż 48 godzin (relative to 27.12, 08:00 CET):**
  - Przepływy ETF BTC i ETF SOL (ostatnia sesja: **24.12.2026**, czwartek — brak sesji 25.12 święto i 26–27.12 weekend).
  - Analiza BTC Ali Martineza (**24.12.2026, 14:21 CET**, ok. 66 h), wpisy Checkmate (**24–25.12, ost. 03:51 CET**, >52 h) oraz ostatni wpis PlanB (**14.12.2026, 12:24 CET**, ~13 dni).
- **Zapis:** pełny raport jest zapisany lokalnie i na GitHubie (`krausr76-tech/krypto-raport`, `raporty/btc/2026-12-27-btc-poranny.md`).

</details>

## 11. Podsumowanie
Rynek wchodzi w niedzielę **27 grudnia** w znacznie spokojniejszej równowadze krótkoterminowej niż dobę temu. Bitcoin (**49 292,13 USD**, +0,74% w 24h i +6,00% w 7d) oraz Solana (**60,03 USD**, +0,40% w 24h i +0,92% w 7d) utrzymały się w wąskich zakresach weekendowych. Wczorajsze zejście BTC do **48 620 USD** skutecznie zdjęło skrajną przewagę longów tuż przy cenie (stosunek longów do shortów w ±3% spadł z **3,77×** do **1,11×**), bez wywołania paniki ani dużych likwidacji.

Z perspektywy danych fundamentalnych obraz pozostaje jednak **mieszany**. Z jednej strony czwartkowy napływ do ETF-ów BTC (**+281,71 mln USD**) i brak dużych przelewów wielorybów na giełdy wspierają stabilizację. Z drugiej strony wszystkie kluczowe wskaźniki on-chain (MVRV **0,998**, NUPL **−0,0024**, SOPR **0,9959**) nadal plasują nas w **dolnej fazie cyklu**, minimalnie pod średnią ceną zakupu wszystkich monet w sieci (**49 426–49 427 USD**), a na BTC utrzymuje się bardzo wysoki udział dźwigni względem wartości rynku (**OI/MC na 99. percentylu roku**). Przy niższych weekendowo-świątecznych obrotach paliwo longów do −10% (**1,22 mld USD**) urosło procentowo z 8,3% do **9,6% wolumenu 24h**.

Dla długoterminowego posiadacza trzymającego BTC i SOL na Ledgerze **za spokojem i brakiem pochopnych ruchów** przemawiają: obrona strefy 48 620 USD, wyczyszczenie najbliższej przewagi longów na BTC, brak kaskadowego zagrożenia na samej Solanie, sprawna sieć Solana oraz fakt, że cena BTC wciąż jest **+6,29% powyżej** średniego kosztu długoterminowych posiadaczy (**46 375 USD**). Wąskie, mało płynne ruchy między świętami a Nowym Rokiem łatwo dają fałszywe sygnały.

Natomiast warunkami, które realnie **zmieniłyby obraz na ostrożniejszy** (i mogłyby skłonić do ponownej oceny ryzyka), byłyby: na BTC trwałe wybicie w dół poniżej **47 500 USD**, a zwłaszcza utrata **46 375 USD** (koszt długoterminowych posiadaczy) oraz **46 073 USD** (dołek 23.12), co mogłoby uruchomić głębsze paliwo do **44 400–44 600 USD**. Na SOL takim sygnałem ostrzegawczym byłoby zejście pod **58,74 USD** (z ryzykiem testu **56,42 USD** i **54,58 USD**). W drugą stronę potwierdzeniem wyjścia ze stagnacji byłoby dla BTC trwałe pokonanie **50 681–51 134 USD** (z celami **53 528** i **56 928 USD**), a dla SOL wybicie ponad **62,65–63,25 USD**. Najbliższy ważny sprawdzian makro to środowy **protokół FOMC (30.12, 20:00 CET)**.

**Postmortem**  
Wczorajszy (26.12) scenariusz bazowy sprawdził się bardzo dokładnie: BTC utrzymał się w **48 620–49 701 USD** (prognoza 47 000–50 100 USD) i przetestował górną krawędź wskazanego klastra longów (~48 200–48 640 USD), a SOL zamknęła się w **59,37–60,43 USD** (prognoza 58,0–61,6 USD). Wykryto jedną nową istotną obserwację metodologiczną: przy niższej płynności weekendowej **spadek paliwa −10% w dolarach (2,20 → 1,22 mld USD) zbiegł się ze wzrostem jego udziału w wolumenie 24h (8,3% → 9,6%)**, a na SOL 20-minutowa różnica odczytu ByKaranteli (07:31 vs 07:51 CET) odwróciła przewagę z longów na shorty — dopisano odpowiednią krótką regułę do kolejki metodologii (CryptoQuant MCP pozostaje znaną, niezmienioną luką).

---
**To nie jest rekomendacja kupna ani sprzedaży.**  
---
