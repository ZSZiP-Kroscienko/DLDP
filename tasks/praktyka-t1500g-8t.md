# Praktyka – TP-Link T1500G-8T (DLDP)

> Cel: sprawdzić wykrywanie łączy jednokierunkowych między dwoma przełącznikami T1500G-8T.

## Przygotowanie
- Dwa przełączniki TP-Link T1500G-8T z dostępem admin (GUI/CLI).
- Patchcord do połączenia trunk między switchami (np. port 1↔1).
- Zsynchronizowany czas (NTP) na obu urządzeniach.
- Serwer syslog (opcjonalnie, do zbierania logów).

## Zadania
1) **Sprawdzenie aktualnych ustawień**
   - Na obu switchach sprawdź status DLDP (globalnie i per-port). Zanotuj domyślną akcję, interwał, stan portów.

2) **Włączenie DLDP**
   - Włącz DLDP globalnie na **obu** przełącznikach.
   - Aktywuj DLDP na portach trunk między switchami (np. port 1 na obu urządzeniach).
   - Ustaw akcję: *Shutdown* oraz auto-recovery na 60–120 s.
   - Ustaw interwał wykrywania (np. 5 s).

3) **Test łącza dwukierunkowego (baseline)**
   - Połącz oba switche kablem (port 1↔1).
   - Sprawdź logi/status DLDP: połączenie powinno być oznaczone jako *bidirectional* (dwukierunkowe).
   - Zanotuj wpisy w logach lokalnych i syslogu.

4) **Symulacja łącza jednokierunkowego** (wymaga zaawansowanej konfiguracji)
   - **Opcja A:** Wyłącz DLDP na jednym z portów (np. switch B port 1) i obserwuj reakcję switch A.
   - **Opcja B:** Jeśli dostępny split-cable lub fiber z jednym uszkodzonym kierunkiem – użyj do testu.
   - **Opcja C:** W CLI wymuś błędną konfigurację TX/RX (tylko dla zaawansowanych).
   - Sprawdź logi: który port wykrył problem i jaka akcja została wykonana.

5) **Parametryzacja**
   - Zmień interwał z 5 s na 1 s. Powtórz test i zanotuj czas reakcji.
   - Zmień akcję z *Shutdown* na *Alert/Trap Only* (jeśli dostępna) i oceń różnicę.
   - Przetestuj auto-recovery: przywróć DLDP na obu portach i poczekaj na automatyczne odzyskanie.

6) **Raport**
   - Zrzuty ekranu/logi: konfiguracja DLDP, status portów (bidirectional/unidirectional), wykryta anomalia, odzyskanie.
   - Krótka notatka: jakie ustawienia (interwał, akcja, auto-recovery) są bezpieczne dla sieci szkolnej.

## Podpowiedź (GUI)
- Szukaj: *L2 Features* → *DLDP* → *Global Config* / *Port Config*.
- Typowe pola: Enable, Interval (s), Recovery Time (s), Control Action (Shutdown/Alert).

## Checklist (oddaj)
- [ ] DLDP globalnie włączone na obu switchach.
- [ ] Porty trunk z aktywną ochroną.
- [ ] Udokumentowany test łącza dwukierunkowego (baseline).
- [ ] Udokumentowana symulacja/wykrycie łącza jednokierunkowego (log/zdjęcie).
- [ ] Przywrócenie portu po naprawie (auto lub ręcznie) z dowodem w logu.
