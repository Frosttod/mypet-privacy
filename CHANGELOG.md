# MyPet — Changelog & Roadmap

Aplikacja do zarządzania zdrowiem i codziennym życiem zwierząt domowych.
Pakiet: `com.raidodevelopment.mypet` | Deweloper: Raidó Development

---

## [Unreleased] — w przygotowaniu do v1.0.0

### Planowane
- Przesyłanie do Google Play (testy wewnętrzne → wersja produkcyjna)
- Onboarding screen przy pierwszym uruchomieniu
- Widget na ekran główny z listą nadchodzących szczepień
- Eksport PDF na iOS
- Testy integracyjne

---

## [0.8.0] — 2026-06-14

### Dodano
- Eksport PDF z danymi zwierzaka (zdjęcie, chip, opiekun, zdrowie, karmienie, notatki)
- PDF generowany w języku wybranym w ustawieniach (Noto Sans — pełna obsługa PL znaków)
- Zastąpiono QR eksportem PDF
- Edycja per sekcja w panelu zwierzaka
- Zakładka Zdrowie: pełna edycja inline (alergie, leki, szczepienia, weterynarz)
- Notatki — zakładka z listą notatek ze znacznikami czasu
- Zakładka Opiekun z opiekunami zastępczymi
- Dynamiczne menu dolne — osobny przycisk dla każdego zwierzaka
- Przycisk "+" do dodania nowego zwierzaka w menu dolnym
- Konfigurowalne powiadomienia w Ustawieniach:
  - Szczepienia: 1–30 dni przed terminem (domyślnie 14)
  - Karmienie: 0/15/30/60/120/180 min przed posiłkiem (domyślnie 120)
- Rozbudowany Changelog w Ustawieniach z historią wersji
- Zmiana nazwy pakietu na com.raidodevelopment.mypet
- Konfiguracja podpisywania release (key.properties)

---

## [0.7.0] — 2026-05

### Dodano
- Obsługa 5 języków: PL, EN, DE, FR, ES
- Wybór języka w Ustawieniach
- PetDetailScreen — zunifikowany panel z 5 zakładkami
- Udostępnianie danych via kod QR (zastąpione PDF w 0.8.0)

---

## [0.6.0] — 2026-04

### Dodano
- Eksport / import danych JSON
- Motyw jasny / ciemny / systemowy
- Wersja aplikacji w Ustawieniach
- Model Pet: ownerData, caregivers, petHelpInfo, PetNote

---

## [0.5.0] — 2026-03

### Dodano
- Powiadomienia lokalne (flutter_local_notifications)
- Przypomnienia o szczepieniach i karmieniu
- Wznowienie powiadomień po restarcie urządzenia

---

## [0.4.0] — 2026-02

### Dodano
- Historia szczepień z datami i numerem seryjnym
- Weterynarz z linkiem do mapy i telefonu
- Chip z bazą danych i datą ważności opłaty

---

## [0.3.0] — 2026-01

### Dodano
- Dziennik odchodów (konsystencja, kolor, zapach, uwagi)
- Alert dla alarmowych kolorów stolca
- Edycja i usuwanie wpisów dziennika

---

## [0.2.0] — 2025-12

### Dodano
- Profil zwierzaka: gatunek, rasa, płeć, data urodzenia, zdjęcie
- Leki i karmienie z harmonogramem godzinowym
- Awatar ze zdjęciem lub inicjałem

---

## [0.1.0] — 2025-11

### Dodano
- Pierwsze uruchomienie aplikacji MyPet
- Baza danych offline Isar (NoSQL)
- Architektura: Flutter + Riverpod + Material 3
- Struktura feature-first

---

## Roadmap

### v0.9.0
- Historia wagi z wykresem
- Zdjęcia w wpisach dziennika
- Eksport dziennika do PDF
- Tryb tablet

### v1.0.0 — Pierwsze wydanie w Google Play
- Stabilizacja i testy na urządzeniach fizycznych
- Pełny onboarding
- Polityka prywatności
- Grafiki i opisy do Google Play (PL + EN)

### v1.1.0+
- Synchronizacja przez Google Drive (opcjonalna)
- Widget ekranu głównego z nadchodzącymi terminami
- Wielozwierzaki w widoku kalendarza
