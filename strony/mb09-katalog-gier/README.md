# Klub gier planszowych – katalog

Prosta aplikacja webowa prezentująca katalog gier planszowych z podziałem na kategorie oraz podglądem szczegółowych opisów w oknie modalnym, zbudowana przy użyciu Express.js i Bootstrap 5.

## Uruchomienie

Aby uruchomić projekt lokalnie, zainstaluj zależności (folder `node_modules` nie znajduje się w repozytorium), a następnie wystartuj serwer:

```bash
npm install
npm start
```

Po uruchomieniu aplikacja jest dostępna w przeglądarce pod adresem: [http://localhost:3000](http://localhost:3000)

## Struktura projektu

```text
mb09-katalog-gier/
├── docs/
│   └── zrzuty/
│       ├── szeroki.png
│       ├── menu.png
│       └── okno.png
├── public/
│   ├── index.html
│   └── skrypt.js
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── serwer.js
```

## Interfejs

| Element strony | Komponent | Klasy |
|---|---|---|
| menu u góry | navbar | `navbar navbar-expand-lg` |
| komunikat | alert | `alert alert-info alert-dismissible` |
| lista kategorii | list-group | `list-group list-group-item list-group-item-action` |
| karta pojedynczej gry | card | `card h-100 card-body card-footer` |
| etykieta kategorii / promocji | badge | `badge text-bg-secondary rounded-pill` |
| przycisk szczegółów | button | `btn btn-primary btn-sm` |
| okno ze szczegółami gry | modal | `modal fade modal-dialog modal-content` |

## Zrzuty ekranu

### Widok na szerokim ekranie (1400 px)
![Widok całej strony na szerokości 1400 px](docs/zrzuty/szeroki.png)

### Widok mobilny z rozwiniętym menu (400 px)
![Wąski ekran 400 px z rozwiniętym menu nawigacji](docs/zrzuty/menu.png)

### Okno szczegółów wybranej gry
![Otwarte okno modalne ze szczegółami gry](docs/zrzuty/okno.png)
