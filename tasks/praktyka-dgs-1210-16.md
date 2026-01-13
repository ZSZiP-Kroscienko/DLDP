# Praktyka – D-Link DGS-1210-16 (DLDP)

> Cel: potwierdzić działanie DLDP w wykrywaniu łączy jednokierunkowych między dwoma przełącznikami DGS-1210-16.

## Przygotowanie
- Dwa przełączniki D-Link DGS-1210-16 z dostępem admin (GUI/CLI).
- Patchcord do połączenia trunk (np. port 1↔1).
- Zsynchronizowany czas (NTP) na obu urządzeniach.
- Serwer syslog (opcjonalnie, do zbierania logów).

## Zadania
1) **Stan początkowy**
   - Sprawdź, czy DLDP jest włączone globalnie i na jakich portach. Zanotuj interwał i akcję (Shutdown/Alert/Disable).

2) **Konfiguracja**
   - Włącz DLDP globalnie na **obu** przełącznikach.
   - W sekcji portów zaznacz porty trunk (np. port 1). Ustaw akcję: *Shutdown* oraz *Recover Time* na 60–120 s.
   - Ustaw interwał wykrywania (np. 5 s).

3) **Test łącza dwukierunkowego (baseline)**
   - Połącz oba switche kablem (port 1↔1).
   - Sprawdź status DLDP: połączenie powinno być *bidirectional*.
   - Sprawdź logi/system events i zanotuj wpisy potwierdzające poprawne działanie.

4) **Symulacja łącza jednokierunkowego**
   - **Opcja A:** Wyłącz DLDP na jednym porcie (np. switch B port 1) i obserwuj reakcję switch A.
   - **Opcja B:** Jeśli dostępny kabel z uszkodzonym kierunkiem (fiber unidirectional) – użyj do testu.
   - **Opcja C:** Zaawansowana: wymuszenie błędu TX/RX w CLI.
   - Obserwuj log/zdarzenia: który port zgłosił problem i jaka akcja została wykonana.

5) **Modyfikacja parametrów**
   - Zmień interwał z 5 s na 1 s i powtórz test. Zanotuj czas reakcji.
   - Zmień akcję z *Shutdown* na *Alert Only* (jeśli dostępna) i zaobserwuj różnicę w zachowaniu portu.
   - Przetestuj auto-recovery: przywróć DLDP na obu portach i zweryfikuj automatyczne odzyskanie.

6) **Raport**
   - Zrzuty ekranu/logi: konfiguracja, status portów (bidirectional/unidirectional), wykryta anomalia, stan po odzyskaniu.
   - Wnioski: jak ustawiłbyś interwał i akcję w szkolnej sieci trunk.

## Podpowiedź (GUI)
- Szukaj: *L2 Features* → *DLDP* → *Global Settings* / *Port Settings*.
- Pola: Enable, Interval (s), Control Action (Shutdown/Alert/Disable), Recovery Time.

## Checklist (oddaj)
- [ ] Globalne włączenie DLDP na obu switchach.
- [ ] Porty trunk zabezpieczone.
- [ ] Udokumentowany baseline (łącze dwukierunkowe).
- [ ] Udokumentowana symulacja łącza jednokierunkowego (log/zdjęcie) i reakcja portu.
- [ ] Przywrócenie portu po naprawie.
