# Szablon raportu – DLDP (T1500G-8T / DGS-1210-16)

Uzupełnij krótko, dołącz zrzuty/eksport logów.

## 1. Informacje ogólne
- Autor / grupa: 
- Data testu: 
- Urządzenia / model / wersja FW: 
- Dostęp (GUI/CLI) i adresy IP zarządzania: 

## 2. Konfiguracja wstępna
- NTP: (serwer, status synchronizacji na obu switchach)
- DLDP: status globalny, interwał (s), akcja (Shutdown/Alert), auto-recovery (s): 
- Porty objęte ochroną: 
- STP/RSTP: (włączone/wyłączone, rola portów)

## 3. Scenariusze testowe (odnieś do zadań)
- [ ] Łącze dwukierunkowe (baseline) – status bidirectional
- [ ] Symulacja łącza jednokierunkowego (wyłączenie DLDP na jednym porcie / kabel uszkodzony)
- [ ] Zmiana interwału (np. 5 s → 1 s) i ponowny test
- [ ] Zmiana akcji (Shutdown ↔ Alert) i ponowny test
- [ ] Inne: 

## 4. Wyniki
- Status łącza dwukierunkowego (baseline): 
- Czas do wykrycia łącza jednokierunkowego: 
- Który port został zablokowany/oznaczony: 
- Auto-recovery: czy zadziałał? po ilu sekundach? 
- Log lokalny/syslog: przykładowe wpisy (timestamp, severity, treść):
  - 
  - 

## 5. Obserwacje
- Różnice między akcjami (Shutdown vs Alert): 
- Wpływ krótszego interwału na czas reakcji: 
- Zachowanie przy włączonym STP/RSTP (jeśli testowane): 
- Czy DLDP zadziałał, gdy jeden switch nie miał włączonego protokołu? 

## 6. Wnioski
- Jakie ustawienia (interwał, akcja, auto-recovery) zostawić w sieci szkolnej trunk? 
- Czy włączyć DLDP na portach access czy tylko trunk? Uzasadnij. 
- Kiedy DLDP jest lepszy od samego STP lub Loopback Detection? 
- Rekomendacje dot. logowania (severity, syslog) dla zdarzeń DLDP: 

## 7. Załączniki
- Zrzuty ekranu / eksport logów (konfiguracja, wykrycie, przywrócenie)
- Schemat topologii testowej (dwa switche, porty, połączenia)
