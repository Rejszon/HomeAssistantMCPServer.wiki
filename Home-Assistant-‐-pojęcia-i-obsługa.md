Poniższa dokumentacja wyjaśnia podstawowe pojęcia używane w Home Assistant i wskazuje, gdzie znaleźć urządzenia, odczytać ich stany i wykonać akcje. 

# 1. Jak działa Home Assistant

Home Assistant łączy urządzenia i usługi w jednym systemie. Komunikację z nimi zapewniają integracje, które udostępniają pomiary i funkcje jako **encje**.

Serwis przechowuje bieżące stany encji, które użytkownik może przeglądać i wykonywać akcje, np. włączyć lampę lub ustawić temperaturę. Integracja odpowiada za przekazanie polecenia do właściwego urządzenia.

Z funkcji można korzystać przez panel web [http://localhost:8123](http://localhost:8123) lub przez dostępne REST API. 

# 2. Pojęcia

**Urządzenie** - fizyczna lub logiczna całość grupująca powiązane encje, np. czujnik temperatury z baterią.

**Encja** - pojedynczy pomiar, funkcja lub element sterowania.

**Obszar** - miejsce służące do organizowania urządzeń lub encji, np. salon.

Jedno urządzenie może udostępniać wiele encji. Przykładowo czujnik może mieć osobne encje temperatury i baterii, jednak jest to jedno urządzenie fizyczne:
```
Czujnik temperatury
├── sensor.outside_temperature
└── sensor.outside_temperature_battery
```

Oficjalna dokumentacja powyższych zagadnień znajduje się na stronie [Concepts and terminology](https://www.home-assistant.io/getting-started/concepts-terminology/).

# 3. Domeny i identyfikatory encji

Każda encja ma identyfikator `entity_id` w postaci `domena.nazwa_encji`, np.:
```
light.ceiling_lights
```

W tym przypadku `light` to domena, a `ceiling_lights` to nazwa obiektu w obrębie danej domeny. Domena określa typ encji i związane z nim funkcje.

Nazwa encji nie musi być taka samo jak nazwa wyświetlana w panelu ustawiona przez użytkownika.

Oficjalna dokumentacja powyższych zagadnień znajduje się na stronie [Entities and domains](https://www.home-assistant.io/docs/configuration/entities_domains/).

# 4. Stany i atrybuty encji

Encja ma jeden główny **stan** (state) oraz dodatkowe **atrybuty** (attributes). Dla lampy stanem może być `on` lub `off`, a atrybutem jasność.

Przykładowy, skrócony zapis stanu lampy:
```json
{
  "entity_id": "light.ceiling_lights",
  "state": "on",
  "attributes": {
    "friendly_name": "Ceiling Lights",
    "brightness": 128
  }
}
```

W REST API udostępnianym przez Home Assistant pole `state` jest zawsze tekstem, nawet przy pomiarach liczbowych. 

Zestaw atrybutów zależy od konkretnej encji i jej możliwości.

Oficjalna dokumentacja powyższych zagadnień znajduje się na stronie [State and state object](https://www.home-assistant.io/docs/configuration/state_object/).

# 5. Akcje i sterowanie

Akcje zlecają usłudze Home Assistant wykonanie określonej operacji. Identyfikator akcji ma postać `domena.nazwa_akcji`, np. `light.turn_on`.

Przy wywołaniu akcji wskazujemy cel, np. encję oraz parametry, np. jasność światła.

Ta sama akcje może obsługiwać różne urządzenia, jednak dostępne parametry zależą od możliwości konkretnego urządzenia, np. nie każda lampa obsługuje zmianę koloru światła.

Pełna lista dostępnych akcji znajduje się na stronie [List of available actions](https://www.home-assistant.io/actions).