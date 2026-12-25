# Przykładowe faktury FA(3) do KSeF dla małych firm

Cztery gotowe pliki XML faktur w strukturze FA(3), każdy **przyjęty przez testowe środowisko KSeF Ministerstwa Finansów** (api-test.ksef.mf.gov.pl, grudzień 2026) i zgodny ze schematem XSD FA(3) z crd.gov.pl. Dane są zmyślone (NIP-y testowe z poprawną sumę kontrolną).

Do czego się przydają:
- zobaczysz, jak wygląda prawdziwy plik FA(3) dla typowej sytuacji jednoosobowej firmy,
- możesz podmienić dane i wczytać plik do Aplikacji Podatnika KSeF („Wczytaj fakturę”),
- programista albo księgowa porówna z nimi własny plik, gdy KSeF go odrzuca.

| Plik | Sytuacja | Kwota brutto | Wynik w testowym KSeF |
|---|---|---|---|
| `przyklady/01-vat-23.xml` | zwykła faktura, VAT 23% | 984,00 zł | przyjęta, numer 1234563230-20261224-57E832800000-16 |
| `przyklady/02-zwolniony-art-113.xml` | firma zwolniona z VAT (art. 113 ust. 1), np. korepetycje | 320,00 zł | przyjęta, 1234563230-20261224-57F4B2800000-1A |
| `przyklady/03-faktura-do-paragonu-znacznik-FP.xml` | faktura do paragonu, znacznik FP (art. 109 ust. 3d) | 984,00 zł | przyjęta, 1234563230-20261224-5CD628C00000-BE |
| `przyklady/04-faktura-do-paragonu-od-brutto.xml` | faktura do paragonu liczona od cen brutto, stawki 23% i 8%, zapłacono kartą | 348,95 zł | przyjęta, 1234563230-20261225-12CDA8C00000-33 |

## Na co uważać przy podmianie danych
1. `DataWytworzeniaFa` nie może być późniejsza niż chwila wysłania, a data wystawienia nie może być w przyszłości (KSeF odrzuca plik).
2. NIP musi mieć poprawną sumę kontrolną, inaczej plik nie przejdzie walidacji.
3. Sumy `P_13_x`, `P_14_x` i `P_15` muszą zgadzać się z pozycjami co do grosza.
4. Przy zwolnieniu z VAT podaj podstawę prawną zwolnienia (w pliku 02: art. 113 ust. 1).

## Nie chcesz tego robić sam?
Przygotujemy plik FA(3) z Twoich danych i sprawdzimy go przed wysłaniem: **19 zł za plik albo 49 zł za pomoc przy pierwszej fakturze, płatne po wykonaniu.**
👉 https://ksef-dla-malych-firm.pages.dev/?utm_source=github&utm_campaign=przyklady_fa3

Poradniki: [KSeF od kiedy dla małych firm](https://ksef-dla-malych-firm.pages.dev/ksef-od-kiedy-male-firmy?utm_source=github) · [KSeF a zwolnienie z VAT](https://ksef-dla-malych-firm.pages.dev/ksef-zwolniony-z-vat?utm_source=github) · [Faktura do paragonu w KSeF](https://ksef-dla-malych-firm.pages.dev/faktura-do-paragonu-ksef?utm_source=github) · [Pierwsza faktura krok po kroku](https://ksef-dla-malych-firm.pages.dev/pierwsza-faktura-w-ksef-krok-po-kroku?utm_source=github)

Kontakt: keystonelab100@gmail.com

## Licencja
Pliki przykładowe: CC0 (domena publiczna). Używaj dowolnie. To przykłady techniczne, nie porada podatkowa.
