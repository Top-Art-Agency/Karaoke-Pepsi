# Świąteczne karaoke – zapisy (Firebase)

Cztery ekrany w jednej stronie:

| Ekran | Adres |
|---|---|
| 1. Zaproszenie z kodem QR | `https://karaoke-pepsi.web.app/#zaproszenie` |
| 2. Formularz (tu prowadzi kod QR) | `https://karaoke-pepsi.web.app/#zapisy` |
| 3. Podgląd zapisów – panel prowadzącego | `https://karaoke-pepsi.web.app/` |
| 4. Widok TV | `https://karaoke-pepsi.web.app/#tv` |

Wszystko odświeża się na żywo (Firestore). Nikt nie musi się logować – wersja bez zabezpieczeń:
każdy, kto zna adres, może też zmieniać kolejkę w panelu.

## Uruchomienie (ok. 10 minut)

1. **Projekt** – wejdź na https://console.firebase.google.com, utwórz projekt.
2. **Firestore** – Build → Firestore Database → Create database (lokalizacja np. `eur3`, tryb produkcyjny).
3. **Aplikacja web** – Project settings → Your apps → ikona `</>` → zarejestruj aplikację.
   (Już uzupełnione dla projektu `karaoke-pepsi`.)
4. **Wdrożenie** (potrzebny Node.js):
   ```
   npm install -g firebase-tools
   firebase login
   firebase deploy
   ```
   Na końcu dostaniesz adres `https://karaoke-pepsi.web.app`.
5. **Kod QR** – otwórz panel (adres bez `#`) i kliknij **Pobierz kod QR (PNG)**.
   Kod zawsze prowadzi do `…/#zapisy` na adresie, na którym strona działa. Ten sam kod jest na zaproszeniu i na TV.

## Dobrze wiedzieć

- **Nowa impreza / czysta lista** – zmień `EVENT_ID` w `public/index.html` i wdroż ponownie.
- **Inny hosting** – plik `public/index.html` działa na dowolnym serwerze HTTPS.
- **Klucz `apiKey` w pliku jest jawny** – to normalne w Firebase; w tej wersji reguły pozwalają każdemu czytać i zapisywać listę karaoke.
- Zapisy możesz też przejrzeć w konsoli: Firestore → `events` → `swieta-2026` → `entries`.
