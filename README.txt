Alle Dateien gemeinsam in dasselbe Verzeichnis eines statischen HTTPS-Hosts hochladen. index.html öffnen; in Chrome Android über Menü > App installieren. Offline ist die Oberfläche verfügbar; Habitica-Synchronisation und Wertungen benötigen Internet. Keine Offline-Warteschlange. Lokales Öffnen per file:// ermöglicht keine Service-Worker-Installation.

Version 0.4: Habit Review – Prompt kopieren, JSON-Handoff einfügen, Vorschau bestätigen. Review-Zeiträume sind zusätzliche Konfiguration, keine Habitica-Wertungen. Nach Änderungen des Aufgabenbestands zuerst synchronisieren und den Prompt erneut kopieren. Altimporte ohne belegte Reset-Frequenz können bei Frequenzwechsel weiterhin als unsicher markiert werden; neu importierte Tageszähler behalten ihre Herkunft. Keine Zugangsdaten in Prompt/JSON.

Version 0.4.1: Unveränderte ältere Daily-Zielversionen bleiben importierbar; neue oder geänderte Ziele unterliegen weiterhin der aktuellen typabhängigen Validierung.

Version 0.4.2: Aktuelle Wochen-/Monatszähler werden für passende Ziele (einzelne Ausführungen, alle Wochentage) direkt verwendet. Kein Addieren lokaler Tageswerte zum API-Zähler; keine erfundene Tagesverteilung. Bei abweichenden Zeiträumen oder eingeschränkten Wochentagen bleiben nur belegte Tageswerte verfügbar.

Version 0.4.3: Optionaler Ansichtsfilter für heute abgeschlossene Dailies, unabhängig von Zielquoten. Wiederholbare Habits bleiben sichtbar. Einstellung bleibt lokal gespeichert; bei unbestätigtem Tagesstand wird nichts aufgrund veralteter Abschlussdaten ausgeblendet. In „Ausgeblendet“ bleibt die bisherige Ansicht unverändert.

Version 0.4.4: Bestätigte Habit-Wertungen aktualisieren Wochen-/Monatszähler aus dem unmittelbar vor der Aktion abgefragten Stand, auch wenn der Nachabgleich fehlschlägt. Ohne gültigen Ausgangszähler wird der alte Periodenzähler verworfen. Keine erneute automatische Wertung.

Version 0.4.5: Historische Daily-Wertanstiege werden bei zeitnaher Vergleichsbasis als wahrscheinliche Abschlüsse angezeigt (≈✓), nicht als endgültig bestätigte Streaks. Explizite Cron-Abschlüsse haben Vorrang. Keine Rekonstruktion von Habit-Wiederholungen aus Wertanstiegen.

Version 0.4.6: Explizite individuelle Daily-Abschlüsse werden nicht mehr verworfen. Positive rekonstruierte Daily-Abschlüsse zählen für Anzeige und Zielerfüllung wie reguläre Abschlüsse; Herkunft bleibt intern erhalten. Echte Datenlücken bleiben unbekannt. Review-Prompt nutzt diese Arbeitsregel.

Version 0.4.7: Explizite spätere Daily-Rücknahmen überschreiben frühere Abschlüsse. Ältere individuelle Historieneinträge überschreiben keine neueren expliziten Einträge oder lokalen Snapshots. Cron-Priorität und wertbasierte Rekonstruktion bleiben erhalten.

Version 0.4.8: Neuere lokale Daily-Snapshots (auch completed:false) bleiben vor älteren wertbasierten Abschlüssen geschützt.

Version 0.5.0: Zwei kopierbare Review-Prompts (Start und Abschluss). Optionale, lokal kontobezogene Notion-Zielseite im Review-Dialog; standardmäßig deaktiviert und im Demo-Modus gesperrt. Keine direkte Notion-API-Verbindung. Der Review-Chat darf erst nach ausdrücklicher Freigabe auf der konfigurierten Seite speichern und muss zurücklesen. Eine bereits erhöhte Importrevision bleibt erhalten; unveränderte Revisionen werden wie bisher erhöht.
