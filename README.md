# pd4988-projekt-CONT

# Projekt
---

## 1. Opis projektu

Projekt przedstawia kompletne środowisko kontenerowe umożliwiające:
- analizę danych sekwencyjnych w formacie FASTQ przy użyciu narzędzia **FastQC**,
- trwałe przechowywanie wyników analizy przy użyciu wolumenów Dockera,
- udostępnienie raportów HTML poprzez serwer WWW **NGINX**,
- zarządzanie wszystkimi komponentami projektu za pomocą **Docker Compose**.

---

## 2. Architektura rozwiązania

Projekt składa się z dwóch kontenerów działających w jednej sieci Dockera:

### FastQC
Kontener odpowiedzialny za:
- analizę pliku FASTQ,
- generowanie raportu jakości sekwencji DNA/RNA,
- zapis wyników analizy w wolumenie Dockera.

### NGINX
Kontener odpowiedzialny za:
- serwowanie raportu HTML wygenerowanego przez FastQC,
- udostępnienie wyników użytkownikowi poprzez przeglądarkę internetową.

Kontenery komunikują się pośrednio przez **wspólny wolumen**, a nie bezpośrednio przez sieć aplikacyjną, co jest zgodne z dobrymi praktykami separacji odpowiedzialności.

---

## 3. Struktura katalogów projektu

- pd1234-projekt-CONT/
- ├── Dockerfile
- ├── docker-compose.yml
- ├── nginx.conf
- ├── README.md
- └── input/
-     └── SRR8786200_1.fastq.gz

---

### Opis elementów:
- `Dockerfile` – definicja obrazu FastQC budowanego od podstaw
- `docker-compose.yml` – definicja usług, sieci i wolumenów
- `nginx.conf` – konfiguracja serwera WWW
- `input/` – katalog z danymi wejściowymi FASTQ

---

## 4. Budowa obrazu FastQC (Dockerfile)

Obraz FastQC jest budowany od podstaw na bazie systemu `ubuntu:22.04`.

### Kroki realizowane w Dockerfile:
1. Instalacja wymaganych zależności:
   - Java (FastQC jest aplikacją Java),
   - Perl, wget, unzip.
2. Pobranie oficjalnej wersji FastQC 0.12.1.
3. Rozpakowanie narzędzia i nadanie praw do uruchamiania.
4. Dodanie FastQC do zmiennej `PATH`, aby było dostępne globalnie.
5. Ustawienie zmiennych środowiskowych Java.
6. Zdefiniowanie `ENTRYPOINT`, dzięki któremu kontener zawsze uruchamia FastQC.

Dzięki temu kontener pełni rolę narzędzia analitycznego, które po uruchomieniu automatycznie wykonuje analizę danych.

---

## 5. Konfiguracja serwera NGINX

Serwer NGINX został skonfigurowany do:
- nasłuchiwania na porcie 80,
- serwowania plików z katalogu `/usr/share/nginx/html`,
- automatycznego wyświetlania raportu `SRR8786200_1_fastqc.html`.

Plik `nginx.conf` wskazuje katalog z wynikami analizy FastQC jako katalog główny serwera WWW.

---

## 6. Wolumen Dockera

Projekt wykorzystuje nazwany wolumen: fastqc_results


### Rola wolumenu:
- przechowuje wyniki analizy FastQC,
- zapewnia trwałość danych niezależnie od cyklu życia kontenerów,
- umożliwia współdzielenie wyników pomiędzy kontenerem FastQC i NGINX.

FastQC zapisuje wyniki do wolumenu, natomiast NGINX montuje go tylko do odczytu.

---

## 7. Sieć Dockera

Oba kontenery działają w sieci: fastqc_network

Sieć ta umożliwia logiczne powiązanie kontenerów w jednym projekcie oraz spełnia wymagania zadania dotyczące konfiguracji sieci Docker.

---
