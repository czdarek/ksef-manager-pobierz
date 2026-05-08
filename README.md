# KSeF Manager — pobieranie

Desktopowa aplikacja Windows do zarządzania polskimi e-fakturami przez **Krajowy System e-Faktur (KSeF)**.

## ⬇️ Pobierz najnowszą wersję

👉 **[Pobierz najnowszy MSI](../../releases/latest)** 👈

Otwórz powyższy link, znajdź sekcję **"Assets"** i kliknij plik `KSeF_Manager_Setup.msi`.

## 🚀 Instalacja

1. Pobrany `.msi` dwuklikiem otwórz
2. Kliknij **"Dalej"** w instalatorze
3. Po zakończeniu — uruchom aplikację z menu Start lub skrótu na pulpicie

## 🔄 Aktualizacja

**Aplikacja sama informuje o nowych wersjach.**

Gdy uruchomisz program i pojawi się nowsza wersja, na górze okna zobaczysz **niebieski banner**:

> 🔵 *Dostępna nowa wersja v1.x.x (62.4 MB) — kliknij aby zaktualizować.* **[Pobierz i zainstaluj]**

Wystarczy kliknąć przycisk — program sam pobierze, zamknie się i zainstaluje aktualizację. Twoje dane (faktury, sekrety, ustawienia) **zostaną zachowane** — nie ma potrzeby odinstalowywania starej wersji.

## 📋 Wymagania systemowe

- **Windows 10** (64-bit) lub nowszy
- **.NET 10 Desktop Runtime** — instalator MSI jest self-contained, więc Runtime nie jest wymagany osobno
- **~150 MB** wolnego miejsca na dysku
- **Certyfikat kwalifikowany** lub osobisty z dostępem do KSeF (sprzedawca/nabywca)
- **Połączenie internetowe** — wymagane do synchronizacji z KSeF API

## ✨ Funkcje

- 🔐 **Synchronizacja KSeF** — automatyczne pobieranie faktur zakupowych i sprzedażowych przez API KSeF (XAdES-BES, certyfikaty kwalifikowane)
- 📊 **Dashboard** — agregaty per sprzedawca, statusy płatności, terminy
- 🏦 **Wyciągi bankowe** — import CSV (PKO, mBank, ING…), auto-dopasowanie do faktur
- 📄 **Generator PDF** — faktury PDF z QR ZBP, wsparcie FA(2) i FA(3), tryby "od netto" i "od brutto"
- 📈 **Eksport JPK_V7M** — Excel
- ✅ **Google Tasks** — terminy płatności jako zadania w Google Tasks
- 🔒 **DPAPI** — bezpieczne przechowywanie certyfikatu i tokenów

## 📞 Kontakt / wsparcie

W razie problemów: **dariusz.czopinski@gmail.com**

## 📜 Historia wersji

Pełna lista zmian dla każdej wersji znajduje się w sekcji [Releases](../../releases).
