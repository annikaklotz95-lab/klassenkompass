KLASSENKOMPASS – Prototyp
Alle Dateien gemeinsam auf einem statischen HTTPS-Webserver bereitstellen (keine Schülerdaten hochladen; nur Programmdateien). Auf Android in Chrome die URL öffnen und im Menü „App installieren“ bzw. „Zum Startbildschirm hinzufügen“ wählen. Auf Desktop Chrome/Edge das Installationssymbol nutzen. Nach dem ersten vollständigen Laden offline nutzbar.
Lokal testen am Computer: im Ordner python -m http.server 8000 ausführen und http://localhost:8000 öffnen.
Passwort mindestens 12 Zeichen. AES-GCM-256, PBKDF2-SHA256 600000 Iterationen. Verschlüsselte Backups regelmäßig extern sichern. Kein Passwort-Reset. Import ersetzt alle Daten und übernimmt das Backup-Passwort. Kein automatischer Geräteabgleich. Druck/PDF unverschlüsselt. Kein Sicherheits-Audit; vor Nutzung mit realen Schülerdaten dienstliche Freigabe und Datenschutzprüfung erforderlich. Zunächst ausschließlich Testdaten verwenden.

Version 4.0: Geräteentsperrung unter Mehr einrichten; benötigt WebAuthn PRF. Hauptpasswort bleibt erforderlich für Backups. Import entfernt lokale Geräteentsperrung. Vor Update Backup erstellen. Kein Gerätetest oder Sicherheits-Audit.
