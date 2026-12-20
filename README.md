# trainer-releases

Wydania APK aplikacji Trainer dla wbudowanego aktualizatora. Kod źródłowy jest w prywatnym repozytorium; tutaj trafiają tylko gotowe pliki, publikowane automatycznie przez GitHub Actions.

Każde wydanie (`v<wersja>-<build>`) zawiera:

- `Trainer-<wersja>-<build>.apk` – pełny APK (Android, arm64),
- `Trainer-<z>-to-<build>.patch` – łatki bsdiff od kilku poprzednich wydań (aplikacja pobiera tylko zmiany),
- `latest.json` – opis wydania czytany przez aplikację z `releases/latest/download/latest.json`.

Format `latest.json`:

```json
{
  "build": 108,
  "version": "1.7.0",
  "notes": "Co nowego, linia po linii",
  "apk": "https://github.com/Nozdromus-Protein/trainer-releases/releases/download/v1.7.0-108/Trainer-1.7.0-108.apk",
  "sha256": "…",
  "size": 116907612,
  "patches": [{ "from": 107, "url": "…", "sha256": "…", "size": 0 }]
}
```

Nie wgrywaj tu plików ręcznie: aplikacja sprawdza sumy SHA-256 i rozmiary z `latest.json`.
