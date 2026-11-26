# Moje przepisy — aplikacja na Androida

Zapisuj przepisy z TikToka i Instagrama, podzielone na śniadania, obiady, kolacje i słodkie przekąski.
Pod filmem kliknij **Udostępnij → Moje przepisy**, a link od razu trafi do nowego przepisu.

## Jak zbudować APK na GitHubie (bez instalowania niczego)

1. Załóż konto na github.com (jeśli nie masz).
2. Kliknij **+ → New repository**, nazwa np. `moje-przepisy`, zostaw **Public** albo wybierz **Private**, kliknij **Create repository**.
3. Kliknij **uploading an existing file** i przeciągnij **całą zawartość** rozpakowanego folderu `moje-przepisy`
   (foldery `.github`, `app`, oraz pliki `build.gradle`, `settings.gradle`, `gradle.properties`, `README.md`, `.gitignore`). Kliknij **Commit changes**.
4. Wejdź w zakładkę **Actions** — budowanie startuje samo (ok. 3–5 minut). Zielony ptaszek = gotowe.
5. Na stronie głównej repozytorium po prawej kliknij **Releases** → najnowsza wersja → pobierz **MojePrzepisy.apk** (najlepiej od razu na telefonie).
6. Otwórz plik na telefonie i zezwól na instalację z tego źródła („Nieznane aplikacje”).

### Gdy w zakładce Actions nic się nie dzieje
Czasem folder `.github` (ukryty) nie wgrywa się przy przeciąganiu. Wtedy:
**Add file → Create new file**, w nazwie wpisz `.github/workflows/build.yml`, wklej zawartość tego pliku z paczki i kliknij **Commit changes**.

## Aktualizacje
Każda zmiana w repozytorium buduje nową wersję w Releases. Instaluje się ona jako aktualizacja — przepisy zostają.

## Ważne
- Przepisy są zapisane tylko w telefonie. Używaj **Kopia zapasowa → Zapisz kopię** (np. na Dysk Google).
  Odinstalowanie aplikacji usuwa przepisy.
- Wymagany Android 8.0 lub nowszy.
