Instrukcja opisuje uruchomienie Home Assistant w kontenerze Docker, dodanie wirtualnych encji urządzeń demo oraz korzystanie z dostępnego REST API usługi. Wymagany jest zainstalowany i uruchomiony Docker.

# 1. Pobranie obrazu i uruchomienie kontenera

Wykonaj poniższą komendę, aby pobrać obraz Home Assistant:
```bash
docker pull ghcr.io/home-assistant/home-assistant:stable
```

Wykonaj poniższą komendę, aby uruchomić usługę Home Assistant:
```bash
docker run -d --name homeassistant --restart unless-stopped --stop-timeout 60 -e TZ=Europe/Warsaw -p 127.0.0.1:8123:8123 -v homeassistant_config:/config ghcr.io/home-assistant/home-assistant:stable
```

Sprawdź działanie uruchomionego kontenera poniższą komendą:
```bash
docker ps --filter name=homeassistant
```

Jeżeli kontener posiada status `Up`, usługa Home Assistant została poprawnie włączona i jest dostępna pod url [http://localhost:8123](http://localhost:8123). Otwórz ten link w przeglądarce, aby przejść do panelu Home Assistant.

Przy pierwszym uruchomieniu przejdź kreator konfiguracji: utwórz konto użytkownika i ustaw podstawowe dane domu. Na potrzeby demonstracji możesz pominąć dodawanie urządzeń fizycznych.

# 2. Dodanie wirtualnych encji demo

Konfiguracja usługi Home Assistant znajduje się w pliku `/config/configuration.yaml`. 

Skopiuj plik konfiguracji z kontenera na swoje urządzenie:
```bash
docker cp homeassistant:/config/configuration.yaml ./configuration.yaml
```

W pliku konfiguracyjnym dodaj poniższy wpis na głównym poziomie struktury. Zachowaj istniejącą konfigurację. Jeżeli wpis już istnieje, nie dodawaj go ponownie:
```yaml
demo:
```

Po edycji i zapisaniu pliku wywołaj poniższe komendy, aby przekopiować plik do kontenera Docker oraz ponownie uruchomić usługę:
```bash
docker cp ./configuration.yaml homeassistant:/config/configuration.yaml
docker restart homeassistant
```

Po ponownym uruchomieniu, w panelu dostępnym pod linkiem [http://localhost:8123](http://localhost:8123) powinieneś zobaczyć dodane urządzenia oraz encje wirtualne.

# 3. Utworzenie tokena dostępu do API

W panelu Home Assistant przejdź do zakładki [Profil -> Bezpieczeństwo](http://localhost:8123/profile/security) i odszukaj na dole sekcję **Długoterminowe tokeny dostępu**. Wygeneruj token oraz zapisz go w bezpiecznym miejscu. Jego wartość pokazywana jest tylko raz.

Token jest przekazywany w nagłówku komunikacji z REST API
```http
Authorization: Bearer TWOJ_TOKEN
```

# 4. Testowanie API

Bazowy adres API działającej usługi Home Assistant to [http://localhost:8123/api/](http://localhost:8123/api/). W celu przetestowania działania REST API usługi Home Assistant skorzystaj z np. programu Postman.

W Postman utwórz nowy Request, w zakładce **Authorization** wybierz **Bearer Token** i podaj wcześniej utworzony token z panelu Home Assistant.

Wybierz metodę GET i wyślij request na adres [http://localhost:8123/api/](http://localhost:8123/api/). API powinno zwrócić poniższą informacje, jeżeli wszystko zostało skonfigurowane poprawnie:
```json
{
  "message": "API running."
}
```

Pełna dokumentacja dostępnych endpointów w REST API Home Assistant znajduje się na stronie [REST API](https://contributors.home-assistant.io/core/internals/rest-api/).