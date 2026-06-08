# http://83.168.107.97:5001/login
# hasło TAJNE więc damy na karteczce po kryjomu

# OLX-SCRAPER-
# OLX Scraper — pobieranie, selekcja i składowanie danych ofertowych z OLX.pl

Projekt zaliczeniowy: aplikacja pobiera, selekcjonuje i składuje dane o
narzuconym profilu z witryny internetowej (OLX.pl), wykorzystując
wielowątkowość/wieloprocesowość (`multiprocessing` + `asyncio`), parsowanie
treści przez `BeautifulSoup`, składowanie w `MongoDB` oraz graficzny interfejs
użytkownika w `Flask`. Docelowo aplikacja jest rozproszona na trzy moduły
uruchamiane jako osobne kontenery Dockera: **interfejs**, **silnik** i **baza danych**.

## 1. Profil danych

Źródłem danych jest serwis [olx.pl](https://www.olx.pl) — strony kategorii
(np. `/motoryzacja/samochody/`, `/sport-hobby/militaria/`) oraz strony
pojedynczych ofert. Z każdej oferty wyciągane są dane podzielone na **5 grup**
(projekt wymaga minimum 4):

| # | Grupa | Pola |
|---|-------|------|
| 1 | **Identyfikacja oferty** | `offer_id`, `title`, `url`, `category_path` (ścieżka okruszkowa kategorii) |
| 2 | **Cena i warunki transakcji** | `price.amount`, `price.currency`, `price.raw`, `price.negotiable` |
| 3 | **Lokalizacja i daty** | `location.city`, `location.posted_raw` (data dodania/odświeżenia) |
| 4 | **Sprzedawca / dane kontaktowe** | `seller.name`, `seller.account_type` (prywatne/firma), `seller.member_since`, `seller.phone_available` |
| 5 | **Treść i metadane** | `content.description`, `content.parameters` (słownik cech szczegółowych, np. marka/model/rok), `content.photos` (adresy URL zdjęć) |

Pełny dokument w bazie wygląda np. tak:

```json
{
  "offer_id": "1aYELl",
  "title": "Citroen Jumpy ... 2.0HDI long",
  "url": "https://www.olx.pl/d/oferta/...html",
  "category_path": ["Motoryzacja", "Samochody osobowe", "Citroen"],
  "price": {"amount": 73000.0, "currency": "PLN", "raw": "73 000 zł", "negotiable": false},
  "location": {"city": "Serock", "posted_raw": "Dodane 07 czerwca 2026"},
  "seller": {"name": "rafał", "account_type": "Prywatne", "member_since": "Na OLX od styczeń 2012", "phone_available": true},
  "content": {"description": "...", "parameters": {"Model": "Jumpy Combi", "Rok produkcji": "2023"}, "photos": ["https://..."], "photos_count": 8},
  "job_id": "ObjectId(...)"
}
```

> Uwaga dot. selektorów: OLX generuje warstwę CSS dynamicznie (Emotion / CSS-in-JS,
> losowe nazwy klas), dlatego parser (`engine/scraper.py`) celowo opiera się na
> stabilnych atrybutach `data-cy` / `data-testid`, a każde pojedyncze pole jest
> wyciągane w sposób odporny na jego brak (zwraca `None` zamiast wyjątku). To
> typowa charakterystyka scrapingu realnych witryn — strony bywają zmieniane, więc
> selektory mogą wymagać okresowej konserwacji.

## 2. Architektura — trzy moduły / trzy kontenery

```
                ┌────────────────────┐
   przeglądarka │   interfejs (web)   │  Flask + Gunicorn, port 5000
  ─────────────▶│  - formularz zleceń │
                │  - pasek postępu    │──────┐
                │  - przegląd ofert   │      │ odczyt/zapis (pymongo)
                └────────────────────┘      │
                                             ▼
                ┌────────────────────┐  ┌──────────────┐
                │   silnik (engine)   │  │   MongoDB    │
                │ - planowanie zlecen │─▶│ jobs / tasks │
                │ - multiprocessing   │  │   / offers   │
                │ - asyncio + aiohttp │  └──────────────┘
                │ - BeautifulSoup     │◀──────┘ (kolejka zadań + wyniki)
                └────────────────────┘
                          │
                          ▼
                      olx.pl (HTTP)
```

* **interfejs** (`webapp/`, `Dockerfile.web`) — wyłącznie prezentacja i
  zlecanie pracy: tworzy dokument `jobs` w MongoDB i odczytuje jego status
  oraz zebrane `offers`. Nie wykonuje żadnego scrapowania — dzięki temu proces
  obsługujący żądania HTTP użytkownika nigdy nie blokuje się na operacjach
  sieciowych do OLX, a frontend można swobodnie skalować (kilka replik za
  load-balancerem) niezależnie od silnika.
* **silnik** (`engine/`, `Dockerfile.engine`) — jedyny komponent, który łączy
  się z OLX. Odbiera zlecenia (`jobs.status == "pending"`), planuje je, a
  następnie wykonuje rzeczywiste pobieranie i parsowanie (patrz pkt 3).
* **baza danych** — oficjalny obraz `mongo:7` z wolumenem na dane. MongoDB
  pełni tu podwójną rolę: trwałego magazynu wynikowych danych **oraz**
  współdzielonej kolejki zadań (`tasks`) i tablicy stanu zleceń (`jobs`),
  dzięki czemu nie trzeba dokładać osobnej infrastruktury (np. brokera
  komunikatów) — atomowa operacja `find_one_and_update` na kolekcji `tasks`
  wystarcza, by bezpiecznie rozdzielać pracę między dowolną liczbę procesów.

Każdy moduł ma osobny `Dockerfile` i własny zestaw zależności doinstalowywanych
w obrazie; całość spinana jest przez `docker-compose.yml` (3 usługi + osobny
wolumen na dane Mongo). Taki podział pozwala:
- skalować silnik niezależnie od GUI (`docker compose up --scale engine=3`),
- wymieniać/aktualizować obrazy modułów osobno,
- w razie potrzeby uruchomić każdy moduł na osobnym hoście — wystarczy zmienić
  `MONGO_URI` na adres współdzielonej, zewnętrznej instancji MongoDB.

## 3. Silnik — wielowątkowość/wieloprocesowość "własnej roboty"

Silnik łączy **dwa poziomy współbieżności**, zgodnie z wymaganiem projektu:

1. **`multiprocessing`** — `engine/main.py` uruchamia `multiprocessing.Pool`
   z `ENGINE_PROCESSES` procesami systemowymi (domyślnie = liczba rdzeni CPU
   kontenera). To realne zrównoleglenie na wielu rdzeniach, niezależne od GIL-a
   Pythona.
2. **`asyncio` + `aiohttp`** — wewnątrz **każdego** procesu (`engine/worker.py`)
   działa pętla zdarzeń, która współbieżnie obsługuje wiele żądań HTTP w
   ramach jednej sesji `aiohttp` (ograniczone semaforem `ENGINE_CONCURRENCY`).
   Scraping jest zdominowany przez oczekiwanie na sieć (I/O-bound), więc
   `asyncio` pozwala wykorzystać czas oczekiwania bez kosztu tworzenia setek
   wątków systemowych.

### Kolejka zadań i skalowanie (rdzenie → kontenery → klaster)

Zlecenie z GUI (`jobs`, jeden dokument = "zescrapuj te kategorie") jest w fazie
**planowania** rozbijane na drobne, niezależne **zadania** (`tasks`, jedno
zadanie = jedna strona wyników danej kategorii):

1. Silnik asynchronicznie pobiera pierwszą stronę każdej kategorii i odczytuje
   z paginacji rzeczywistą liczbę stron (ograniczoną limitem ustawionym przez
   użytkownika w formularzu) — dzięki temu **całkowita liczba zadań jest znana
   z góry**, co daje stabilny, przewidywalny pasek postępu.
2. Wszystkie zadania (`status: "pending"`) trafiają od razu do kolekcji `tasks`.
3. Każdy proces roboczy w pętli wywołuje `claim_next_task()`, czyli atomowe
   `find_one_and_update({status: "pending"} → {status: "in_progress"})`.
   Atomowość na poziomie dokumentu w MongoDB gwarantuje, że dwa procesy nigdy
   nie pobiorą tej samej strony — **bez żadnej dodatkowej koordynacji**.
4. Po pobraniu strony listingu proces asynchronicznie pobiera i parsuje
   wszystkie oferty z tej strony, zapisuje je (`upsert` po `offer_id`,
   więc ponowne uruchomienie tego samego zlecenia nie tworzy duplikatów) i
   aktualizuje liczniki postępu w dokumencie `jobs` (`$inc`).

Taki model skaluje się "naturalnie" w trzech wymiarach, bo jedynym punktem
synchronizacji jest atomowa operacja na współdzielonej bazie:

* **rdzenie CPU** — zwiększ `ENGINE_PROCESSES` (więcej procesów w puli),
* **komputery/kontenery** — uruchom więcej replik usługi `engine`
  (`docker compose up --scale engine=N`); każda replika odpytuje tę samą
  kolejkę `tasks`,
* **klaster** — uruchom kontenery `engine` na wielu hostach wskazując ten sam
  `MONGO_URI` (np. replika MongoDB lub MongoDB Atlas) — z punktu widzenia
  kolejki nie ma znaczenia, gdzie fizycznie działa proces roboczy.

## 4. Interfejs — Flask

GUI (`webapp/app.py`) udostępnia trzy widoki:

* **`/`** — formularz nowego zlecenia (lista adresów kategorii OLX + limit
  liczby stron na kategorię) oraz lista ostatnich zleceń wraz ze
  skróconym paskiem postępu,
* **`/jobs/<id>`** — szczegóły zlecenia z **paskiem postępu odświeżanym przez
  AJAX co 2 sekundy** (endpoint JSON `/jobs/<id>/status` zwraca m.in.
  `tasks_done`/`tasks_total`/`offers_found`/`percent`) — użytkownik widzi na
  bieżąco, ile jeszcze zostało do pełnego zescrapowania zadanych kategorii,
* **`/offers`** — przeglądanie i filtrowanie zebranych danych według profilu
  (miejscowość, fragment ścieżki kategorii, zakres ceny, zlecenie) wraz z
  paginacją oraz **`/offers/<offer_id>`** — szczegółowy widok pojedynczej
  oferty pogrupowany dokładnie według 5 grup profilu danych.

GUI komunikuje się z silnikiem **wyłącznie przez MongoDB** (zapisuje dokument
`jobs`, odczytuje jego status i wyniki) — nie ma bezpośredniego API
silnik↔interfejs, co utrzymuje moduły w pełni od siebie niezależnymi.

## 5. Uruchomienie

### Cała aplikacja (docker-compose)

```bash
docker compose up --build
# GUI: http://localhost:5000
# (opcjonalnie) skalowanie silnika na wiele kontenerów:
docker compose up --build --scale engine=3
```

### Lokalnie, bez Dockera (np. do programistycznego debugowania)

```bash
pip install -r requirements.txt
export MONGO_URI=mongodb://localhost:27017      # wymaga lokalnie/dockerem uruchomionego MongoDB
python -m engine.main          # terminal 1: silnik
python -m webapp.app           # terminal 2: GUI -> http://localhost:5000
```

## 6. Struktura repozytorium

```
common/            wspólny kod: konfiguracja (zmienne środowiskowe), warstwa MongoDB
engine/            moduł "silnik": scraper (asyncio+BeautifulSoup), kolejka zadań
                   (multiprocessing), punkt wejścia kontenera
webapp/            moduł "interfejs": aplikacja Flask, szablony Jinja2, statyki
Dockerfile.engine  obraz kontenera silnika
Dockerfile.web     obraz kontenera interfejsu (Gunicorn)
docker-compose.yml definicja trzech usług: mongo / engine / web
requirements.txt   wspólne zależności Python
```

## 7. Aspekty etyczne / zgodność z regulaminem serwisu

Scraper ogranicza obciążenie serwera docelowego (`REQUEST_DELAY_SECONDS`
między żądaniami, limit liczby równoległych połączeń `ENGINE_CONCURRENCY`,
ponawianie z odczekaniem przy odpowiedziach `429/503`) i pobiera wyłącznie
dane jawnie publikowane na publicznych stronach z ofertami (bez numerów
telefonów ukrytych za żądaniami JS — odnotowywana jest jedynie ich
*dostępność* poprzez pole `seller.phone_available`). Projekt ma charakter
edukacyjny — przed wykorzystaniem produkcyjnym należy zapoznać się z
regulaminem i plikiem `robots.txt` serwisu OLX.
