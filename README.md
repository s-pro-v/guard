# 🛡️ LKS GUARD // STATIC SHA-256 AUTHENTICATION (BEZ SERWERA)

Własny, w 100% statyczny system autoryzacji dla Twoich stron internetowych (**Carrd.co**, GitHub Pages, Netlify, WordPress, własne domeny) — **zero backendu, zero Render.com, zero usypiania serwera**.

Cała weryfikacja odbywa się po stronie przeglądarki za pomocą kryptograficznego skrótu **SHA-256** oraz dziennego tokenu sesji (`SHA-256(KEY_HASH + "_" + DAY)`).

---

## 🎨 Jak to działa na chronionej stronie

Gdy użytkownik wchodzi na chronioną stronę (np. Carrd):
1. **Natychmiastowa blokada**: Cała zawartość strony jest ukryta (`visibility: hidden`).
2. **Cyberpunkowy panel weryfikacji (`LKS_GUARD`)**:
   - Wyświetla się terminal z matrycą 24 diod LED, zegarem i paskiem postępu.
3. **Autoryzacja udana (`GUARD // OK`)**:
   - Ramka i diody zmieniają kolor na zielony (`#09b83e`), pasek dobiega do 100%, a strona się odblokowuje.
4. **Brak autoryzacji (`GUARD // STOP`)**:
   - Po 1 sekundzie następuje przekierowanie do Twojego Huba (`index.html`) z parametrem `return_url`. Po wpisaniu hasła użytkownik automatycznie wraca na chronioną stronę z ważnym tokenem dziennym.

---

## 🚀 Wdrożenie (GitHub Pages / Netlify / dowolny hosting statyczny)

Nie potrzebujesz Node.js ani serwera. Wystarczy wrzucić pliki na **GitHub Pages** lub **Netlify**:

1. Wypchnij repozytorium na GitHuba.
2. Wejdź w **Settings → Pages → Source: Deploy from a branch (`main` / `root`)**.
3. Twój Hub będzie dostępny pod adresem np. `https://TWOJ-USER.github.io/guard/`.

---

## 💻 Jak chronić dowolną stronę (np. Carrd.co)

### Sposób 1: 1 linia kodu (Rekomendowany)
Wklej w `<head>` lub elemencie `Embed` na Carrd:
```html
<script src="https://TWOJ-USER.github.io/guard/guard-client.js" data-hub="https://TWOJ-USER.github.io/guard/"></script>
```
*(Skrypt sam wykrywa adres Huba nawet bez `data-hub`.)*

### Sposób 2: Pełny widżet inline lub lekki skrypt
Zaloguj się do Huba (`index.html`) i kliknij **KOD_KLIENTA_STRON**, aby skopiować gotowy kod dla wybranej opcji:
- **1 LINIA (STATIC JS)** – najprostsze wdrożenie przez `guard-client.js`
- **PEŁNY WIDŻET (INLINE)** – cały kod widżetu w jednym tagu `<script>`
- **LEKKI (MINIMAL SHA)** – minimalna blokada bez nakładki graficznej

---

## 🔑 Zmiana hasła (SHA-256)

1. Wpisz nowe hasło w polu logowania w Hubie — pod polem od razu zobaczysz jego skrót **SHA-256**.
2. Podmień hash w:
   - `index.js` (`CONFIG.ALLOWED_HASHES` i `CONFIG.DEFAULT_TARGET_HASH`)
   - `guard-client.js` (`ALLOWED_HASHES`)

---

## 📂 Struktura projektu

- `index.html`, `index.css`, `index.js` – Główny panel Hub (OXY_OS / LKS Guard)
- `guard-client.js` – Samodzielny skrypt ochronny (LKS Chassis Gate + SHA-256)
- `client-guard.html` – Przykładowa strona podglądu chroniona przez `guard-client.js`
- `assets/` – Ikony i grafiki tła
