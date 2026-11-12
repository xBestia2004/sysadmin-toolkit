# sysadmin-toolkit

[![CI](https://github.com/xBestia2004/sysadmin-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/xBestia2004/sysadmin-toolkit/actions/workflows/ci.yml)
[![Bash](https://img.shields.io/badge/Bash-4%2B-4EAA25?logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Platforma](https://img.shields.io/badge/Platforma-Linux-FCC624?logo=linux&logoColor=black)](https://kernel.org)
[![Licencja: MIT](https://img.shields.io/github/license/xBestia2004/sysadmin-toolkit)](LICENSE)

Zestaw produkcyjnych skryptów administracyjnych, diagnostycznych i bezpieczeństwa dla systemów Linux (Bash i Python).

Pakiet jest zaprojektowany tak, żeby dało się go uruchomić od razu na typowym serwerze:

- **Bez pakietów z PyPI** — skrypty Pythona korzystają wyłącznie z biblioteki standardowej.
- **Komunikaty po polsku** — w tym menu pomocy (`--help`).
- **Tryb podglądu (`--dry-run`)** — tam, gdzie skrypt coś zmienia (kopie zapasowe, czyszczenie Dockera, utwardzanie SSH).
- **Jedno menu** — `./zarzadzaj.sh` uruchamia każde narzędzie z interaktywnego centrum dowodzenia.

---

## Centrum dowodzenia

```bash
git clone https://github.com/xBestia2004/sysadmin-toolkit.git
cd sysadmin-toolkit
./zarzadzaj.sh
```

Menu w terminalu:

```text
  [1] Sprawdź stan serwera i telemetrię    (01_system_health_reporter.sh)
  [2] Wykonaj bezpieczną kopię (Backup)    (02_backup_rotator.sh)
  [3] Audyt bezpieczeństwa usługi SSH       (03_ssh_security_audit.sh)
  [4] Wykryj próby włamań SSH (brute-force) (04_auth_log_sentinel.py)
  [5] Posprzątaj i zoptymalizuj Dockera     (05_docker_host_cleaner.sh)
  [6] Sprawdź certyfikaty domen (SSL)       (06_ssl_domain_inspector.py)
  [7] Pokaż kalendarz publikacji na ten tydzień
  [0] Wyjście z programu
```

Każdy skrypt można też wywołać niezależnie z katalogu `scripts/`.

---

## Struktura / skrypty

| Plik | Opis |
| :--- | :--- |
| `zarzadzaj.sh` | Interaktywne menu do uruchamiania narzędzi. |
| `automatyzacja_testow.sh` | Lokalne testy jakości: składnia Basha i Pythona, uprawnienia, próbny przebieg raportu stanu. |
| `scripts/01_system_health_reporter.sh` | Raport stanu hosta: CPU, RAM, dyski, usługi systemd, otwarte porty, sesje użytkowników. Wyjście tekstowe, JSON albo HTML. |
| `scripts/02_backup_rotator.sh` | Kopia katalogu do `tar.gz` lub `tar.zst`, suma SHA-256, rotacja najstarszych archiwów, `--dry-run`. |
| `scripts/03_ssh_security_audit.sh` | Audyt konfiguracji OpenSSH (wskaźnik 0–100%), opcjonalne utwardzanie z testem `sshd -t` i `--dry-run`. |
| `scripts/04_auth_log_sentinel.py` | Analiza logów SSH (`/var/log/auth.log` lub `journalctl`), próg nieudanych logowań, opcjonalna geolokalizacja IP i skrypt blokad UFW/iptables. |
| `scripts/05_docker_host_cleaner.sh` | Przegląd i czyszczenie zatrzymanych kontenerów, wiszących obrazów, cache'u budowania; opcjonalnie osierocone wolumeny. |
| `scripts/06_ssl_domain_inspector.py` | Kontrola certyfikatów TLS: data ważności, wystawca, wersja protokołu, progi ostrzeżeń. |
| `PUBLICATION_CALENDAR.md` | Harmonogram publikacji skryptów (portfolio). |
| `.github/workflows/ci.yml` | GitHub Actions: weryfikacja składni i testy automatyczne. |

---

## Wymagania

- System **Linux** z powłoką **Bash** (4+).
- **Python 3** — tylko biblioteka standardowa (bez `pip install`).
- Uprawnienia **root/sudo** do pełnego audytu i utwardzania SSH oraz do odczytu niektórych logów uwierzytelniania.
- **Opcjonalnie:**
  - `docker` — do skryptu czyszczenia hosta Dockera,
  - `zstd` — jeśli wybierzesz kompresję `.tar.zst` w rotatorze kopii,
  - `sshd` / OpenSSH — do audytu konfiguracji,
  - dostęp do internetu — przy `--geoip` (wyszukiwanie kraju IP) i przy badaniu zdalnych certyfikatów TLS.

---

## Przykłady użycia

### 1. Raport stanu serwera

```bash
./scripts/01_system_health_reporter.sh
./scripts/01_system_health_reporter.sh --warn 75 --crit 85 --html raport.html
./scripts/01_system_health_reporter.sh --json
```

### 2. Kopia zapasowa z rotacją

```bash
# Podgląd (nic nie zapisuje i nic nie usuwa)
./scripts/02_backup_rotator.sh -s /var/www/html -d /kopie --dry-run

# Prawdziwa kopia: 14 ostatnich archiwów, prefiks nazwy, wykluczenia
./scripts/02_backup_rotator.sh -s /opt/aplikacja -d /kopie -p app -k 14 -e "cache" -e ".git"
```

### 3. Audyt i utwardzanie SSH

```bash
sudo ./scripts/03_ssh_security_audit.sh
./scripts/03_ssh_security_audit.sh --harden --dry-run
sudo ./scripts/03_ssh_security_audit.sh --harden
```

### 4. Analiza nieudanych logowań SSH

```bash
./scripts/04_auth_log_sentinel.py --threshold 5
./scripts/04_auth_log_sentinel.py --geoip --block-script zablokuj_atakujacych.sh
```

Skrypt `--block-script` **tylko zapisuje** gotowe polecenia `ufw` / `iptables`. Sam ich nie wykonuje — uruchom wygenerowany plik dopiero po własnej weryfikacji.

### 5. Czyszczenie Dockera

```bash
./scripts/05_docker_host_cleaner.sh --dry-run
./scripts/05_docker_host_cleaner.sh
./scripts/05_docker_host_cleaner.sh --force
```

Dodatkowe opcje: `--volumes` (osierocone wolumeny — trwałe usunięcie danych) oraz `--all-images` (wszystkie nieużywane obrazy, nie tylko `<none>`).

### 6. Certyfikaty SSL/TLS

```bash
./scripts/06_ssl_domain_inspector.py google.com github.com
./scripts/06_ssl_domain_inspector.py -f lista_domen.txt --warn-days 20
```

Domyślne progi to 14 dni (`--warn-days`) i 7 dni (`--crit-days`).

---

## Testy

Lokalnie:

```bash
./automatyzacja_testow.sh
```

Skrypt sprawdza składnię (`bash -n`, `python3 -m py_compile`), nadaje uprawnienia wykonywalne i uruchamia próbny przebieg `01_system_health_reporter.sh --json`. Na GitHubie ten sam pakiet waliduje workflow CI.

---

## Licencja i autor

**MIT** — szczegóły w pliku [LICENSE](LICENSE).

**Dariusz Kisiel** ([@xBestia2004](https://github.com/xBestia2004))  
Portfolio: [dariuszkisiel.pl](https://dariuszkisiel.pl/)
