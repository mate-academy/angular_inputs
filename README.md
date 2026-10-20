# Moonbase Control: Inputs i kompozycja komponentów

Zadanie z modułu Angular. Repozytorium zawiera kod startowy aplikacji Moonbase Control dla tej lekcji.

## Zadanie

Wydziel powtarzającą się kartę statusową z Dashboardu do osobnego, reużywalnego komponentu.

💡 W `dashboard.html` znajdują się cztery karty statusowe: Total Missions, Active Missions, Open Incidents oraz Critical Incidents. Wszystkie mają dokładnie tę samą strukturę, a różnią się jedynie danymi. To dobry moment, aby rozpoznać powtarzalny fragment UI, który powinien stać się osobnym komponentem.

1. Wygeneruj nowy komponent `Card` w folderze `src/app/shared` przy pomocy Angular CLI.
2. Zastąp wygenerowany szablon komponentu `Card` powtarzającym się fragmentem HTML z Dashboardu.
3. Zaimportuj `Card` do komponentu `Dashboard`.
4. Zastąp powtarzający się HTML osobnymi instancjami komponentu `Card`.
5. W pliku `dashboard.ts` utwórz interfejs `StatusCard` z polami `id`, `title` oraz `value`, a następnie przygotuj osobny obiekt `StatusCard` dla każdej z czterech kart.
6. W komponencie `Card` utwórz wymagany input signal `card` typu `StatusCard`.
7. Wyświetl tytuł i wartość karty w `card.html`. Pamiętaj, że input signal odczytujesz, wywołując go z nawiasami:

```
{{ card().title }}
{{ card().value }}
```

8. Przekaż odpowiedni obiekt z Dashboardu do każdej instancji `Card` za pomocą property bindingu, na przykład:

```
<app-card [card]="totalMissions"></app-card>
```

💡 Wymagany input musi zawsze otrzymać wartość. Każda karta powinna otrzymać inny obiekt, dzięki czemu jeden komponent wyświetli różne dane.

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
