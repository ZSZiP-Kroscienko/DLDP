# Checklista oceniania – DLDP (T1500G-8T / DGS-1210-16)

## Oddawane materiały
- [ ] Odpowiedzi na pytania teoretyczne (teoria.md) – kompletne, 1–3 zdania na pytanie.
- [ ] Raport z testów (szablon-raport.md) uzupełniony.
- [ ] Zrzuty/eksport logów z wykrycia łącza jednokierunkowego i przywrócenia portu.

## Konfiguracja
- [ ] NTP ustawione i potwierdzone na obu switchach (czas w logach spójny).
- [ ] DLDP: włączone globalnie na **obu** przełącznikach, podany interwał i akcja (Shutdown/Alert).
- [ ] Auto-recovery: podany czas (lub informacja, że brak) i sposób przywrócenia portu.
- [ ] Porty trunk objęte ochroną wyszczególnione.
- [ ] (Opcjonalnie) STP/RSTP – zaznaczono, czy było włączone podczas testu.

## Scenariusze testowe (min. 2)
- [ ] Łącze dwukierunkowe (baseline) – pokazano status *bidirectional* w logach/GUI.
- [ ] Symulacja łącza jednokierunkowego – wykryta i zarejestrowana anomalia.
- [ ] Zmiana interwału (np. 5 s → 1 s) – porównanie czasu reakcji.
- [ ] Zmiana akcji (Shutdown ↔ Alert) – opis różnic w zachowaniu i logach.

## Jakość raportu
- [ ] Podano czas do wykrycia łącza jednokierunkowego i porty zablokowane/oznaczone.
- [ ] Pokazano logi lokalne/syslog z timestampami i severity.
- [ ] Wnioski: rekomendowane ustawienia (interwał, akcja, auto-recovery) dla sieci szkolnej trunk.
- [ ] Ocena, kiedy stosować DLDP zamiast/oprócz STP i Loopback Detection.
- [ ] Odpowiedź na pytanie: czy DLDP działa, gdy jeden switch go nie obsługuje? (NIE – wymaga obsługi po obu stronach)
