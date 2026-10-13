# Moonbase Control: Inputs i kompozycja komponentów

Zadanie z modułu Angular. Repozytorium zawiera kod startowy aplikacji Moonbase Control dla tej lekcji.

## Zadanie

- Generate a new Card component inside the shared folder using Angular CLI.
- Replace generic template in Card with the recurring html from Dashboard.
- Import Card into Dashboard.
- Replace all recurring html with separate instances of Card component
- Inside CardComponent, create two input signals:
  - title — required input
  - quantity — input with a default value of 0
- Display both input values inside card.component.html.
Remember to read input signals by calling them with parentheses:

```
{{ title() }}
{{ quantity() }}
```

- Pass values from DashboardComponent to CardComponent using property binding.
For example:

```
<app-card
   [title]="'Active Missions'"
   [quantity]="12"
 />
```

Each card should receive different values for title and quantity.

💡 Required inputs must always receive a value. Inputs with default values can be omitted, and Angular will use the default instead.

## Jak zacząć

1. Zrób fork tego repozytorium na swoje konto GitHub.
2. Sklonuj swój fork na komputer.
3. Zainstaluj zależności: `npm install`.
4. Uruchom aplikację: `npm start`.
5. Jeśli zadanie korzysta z danych z API, uruchom w drugim terminalu mock API: `npm run api`.

## Jak oddać zadanie

1. Zapisz zmiany w commicie i wypchnij je do swojego forka.
2. Otwórz Pull Request z forka do repozytorium `mate-academy/angular_inputs`, do brancha `main`.
3. Platforma uruchomi review Twojego Pull Requesta.
