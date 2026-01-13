# DLDP (Device Link Detection Protocol) – zadania

Repozytorium z zadaniami teoretycznymi i praktycznymi dotyczącymi **DLDP** – protokołu wykrywania łączy jednokierunkowych na przełącznikach szkolnych TP-Link T1500G-8T oraz D-Link DGS-1210-16.

## Cel
- Zrozumieć, czym jest łącze jednokierunkowe i dlaczego jest problematyczne.
- Nauczyć się różnicy między DLDP, Loopback Detection i STP/RSTP.
- Bezpiecznie przetestować wykrywanie łączy jednokierunkowych w laboratorium.
- Skonfigurować DLDP z odpowiednimi akcjami (Shutdown, Alert) i czasami odzyskiwania.

## Struktura
- `tasks/teoria.md` – pytania i scenariusze dotyczące DLDP.
- `tasks/praktyka-t1500g-8t.md` – laboratorium na TP-Link T1500G-8T.
- `tasks/praktyka-dgs-1210-16.md` – laboratorium na D-Link DGS-1210-16.
- `tasks/szablon-raport.md` – szablon raportu z testów.
- `tasks/checklista-ocena.md` – kryteria oceny.

## Wymagania
- Minimum dwa przełączniki tego samego typu (DLDP wymaga współpracy po obu stronach łącza).
- Patchcord do połączeń trunk między switchami.
- Dostęp zarządczy (konsola/SSH/WWW) oraz konto z uprawnieniami admin.
- Zsynchronizowany czas (NTP) dla spójności logów.

## Co oddać
- Odpowiedzi na pytania z części teoretycznej.
- Zrzuty ekranu/logi z konfiguracji i testów praktycznych (wykrycie łącza jednokierunkowego, akcja, odzyskanie).
- Krótki wniosek: kiedy włączać DLDP, a kiedy wystarczy STP lub Loopback Detection.
