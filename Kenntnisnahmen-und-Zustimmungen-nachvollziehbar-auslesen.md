Diese Anleitung beschreibt, wie die von `uc_checkout_terms` gespeicherten Bestätigungen einer Bestellung ausschließlich lesend aus der Datenbank exportiert, geprüft und dokumentiert werden können.

> **Grenze der Revisionssicherheit:** Das Modul speichert nachvollziehbare Bestelldaten, aber kein unveränderliches Archiv. Datenbankadministratoren können diese Daten und die daneben gespeicherten Hashwerte ändern. Die folgende Anleitung macht einen vorhandenen Datensatz prüfbar und sichert einen Exportstand; sie bestätigt weder die Unverändertheit seit der Bestellung noch allein dessen Rechts- oder Beweissicherheit. Für eine revisionssichere Gesamtlösung sind zusätzliche technische und organisatorische Maßnahmen erforderlich.

## 1. Voraussetzungen und Schutzmaßnahmen

- Berechtigter Zugriff auf die richtige Datenbank und die richtige Shop-Instanz.
- Möglichst ein Datenbankkonto mit ausschließlich lesenden Berechtigungen für die benötigten Tabellen.
- PHP CLI ab Version 7 für das unten stehende Hilfsskript.
- Ein geschütztes Arbeitsverzeichnis außerhalb des öffentlich erreichbaren Webbereichs oder mit nachweislich wirksamem Zugriffsschutz. Ein Ordner namens `private` ist nicht automatisch geschützt.
- Ein vertrauenswürdiger Export aus der eigenen Datenbank. Keine fremden serialisierten Dateien verarbeiten.

Die Anleitung verwendet Bestellung `126` als Beispiel. Ersetzen Sie diese ID durch die zu prüfende Bestellung. Haben die Datenbanktabellen ein Präfix, muss dieses ergänzt werden. Die Abfragen sind für phpMyAdmin beziehungsweise einen MySQL-/MariaDB-Client bestimmt; dort werden echte Tabellennamen ohne Drupal-/Backdrop-Klammern verwendet.

Den Datenbestand während der Auswertung möglichst über einen konsistenten Datenbankstand beziehungsweise ein dokumentiertes Backup sichern. Mehrere einzeln ausgeführte Abfragen können bei parallelen Schreibzugriffen unterschiedliche Zeitpunkte abbilden.

## 2. Welche Daten gespeichert werden

| Speicherort | Inhalt |
|---|---|
| `uc_order_admin_comments` | Lesbare Zusammenfassung als interner Bestellkommentar |
| `uc_orders.data` | PHP-serialisiertes Array zusätzlicher Bestelldaten |
| `uc_checkout_terms_log` innerhalb von `data` | Bestätigungsereignisse einschließlich Dokument-Snapshots |
| `uc_checkout_terms_latest` innerhalb von `data` | Verweis auf den zuletzt zugeordneten Eintrag |

Diese Anleitung beschreibt das Snapshot-Schema `schema_version = 2` der erweiterten Listenversion. Frühere Modulstände können andere beziehungsweise weniger Felder enthalten.

Der administrative Kommentar ist eine Zusammenfassung. Für die vollständige Prüfung ist der strukturierte Snapshot maßgeblich. Bestehende Kommentare und Snapshots nicht nachträglich ändern, um beispielsweise Schreibweisen oder Anführungszeichen zu korrigieren.

## 3. Internen Kommentar prüfen

```sql
SELECT comment_id, order_id, uid, message, created
FROM uc_order_admin_comments
WHERE order_id = 126
ORDER BY created, comment_id;
```

Der Modulkommentar beginnt in dieser Version mit:

```text
Legal confirmations recorded.
```

Weitere Kommentare, etwa zum Eingang der Bestellung, sind davon zu unterscheiden. Das Vorhandensein des Kommentars allein beweist nicht, dass ein vollständiger Snapshot vorliegt.

## 4. Vorhandensein der strukturierten Daten prüfen

```sql
SELECT
  order_id,
  OCTET_LENGTH(data) AS data_bytes,
  LOCATE('uc_checkout_terms_log', data) > 0 AS has_legal_log,
  LOCATE('uc_checkout_terms_latest', data) > 0 AS has_latest_reference
FROM uc_orders
WHERE order_id = 126;
```

Bei einem protokollierten Vorgang dieser Modulversion werden für die beiden `has_...`-Spalten normalerweise `1` erwartet. Die Abfrage sucht nur Schlüsselnamen; sie prüft noch nicht Struktur, Vollständigkeit oder Echtheit der Inhalte.

`data` enthält PHP-Serialisierung, kein JSON. `JSON_EXTRACT()` ist hierfür nicht geeignet. Das Datenfeld niemals mit Texteditor oder SQL-Suchen/Ersetzen bearbeiten: Serialisierte Strings enthalten Byte-Längenangaben, die sonst ungültig werden können.

## 5. Vollständigen Datenbankwert exportieren

```sql
SELECT
  HEX(data) AS data_hex,
  LENGTH(HEX(data)) AS hex_characters
FROM uc_orders
WHERE order_id = 126;
```

`HEX()` bildet jedes Byte durch zwei Hexzeichen ab. Die Exportdatei wird durch diese SELECT-Abfrage nicht automatisch erzeugt.

### Export über phpMyAdmin

1. Die vollständige Anzeige des Zellinhalts aktivieren, je nach Version beispielsweise über „Zusätzliche Optionen“ und „Vollständige Texte“.
2. Den vollständigen Wert aus `data_hex` kopieren, nicht den gekürzten sichtbaren Anfang.
3. Nur diesen Wert als `order-126-data.hex` speichern: keine Überschrift, keine Anführungszeichen, keine SQL-Anweisung, keine Auslassungspunkte.
4. Falls die Datei zunächst auf dem Arbeitsplatzrechner gespeichert wurde, muss sie für einen SSH-Test auf den Server übertragen werden.

Alternativ im geschützten Arbeitsverzeichnis der SSH-Sitzung:

```bash
umask 077
cat > order-126-data.hex
```

Anschließend den vollständigen Hexwert einfügen, Enter drücken und mit Strg+D abschließen. Achtung: `>` überschreibt eine bereits bestehende Datei dieses Namens.

### Vollständigkeit kontrollieren

Die Anzahl der Hexzeichen ohne Leerraum muss `hex_characters` aus derselben SQL-Abfrage entsprechen. Ein Datenfeld von beispielsweise 1.201 Bytes ergibt 2.402 Hexzeichen. Diese Beispielzahl gilt nicht allgemein für andere Bestellungen oder spätere Datenstände.

## 6. Snapshot mit einem CLI-Hilfsskript auslesen

Das folgende Hilfsskript als `inspect-checkout-terms.php` im geschützten Arbeitsbereich speichern. Es gehört nicht automatisch zum Modul und erzeugt auch keinen Datenbankexport. Kommentare und Programmmeldungen sind auf Englisch gehalten.

```php
<?php

/**
 * Read legal confirmation snapshots from a trusted hexadecimal DB export.
 * Usage: php inspect-checkout-terms.php <hex-export-file>
 */

if (PHP_SAPI !== 'cli') {
  exit("This script must be run from the command line.\n");
}

if ($argc !== 2) {
  fwrite(STDERR, "Usage: php inspect-checkout-terms.php <hex-export-file>\n");
  exit(1);
}

if (!is_file($argv[1]) || !is_readable($argv[1])) {
  fwrite(STDERR, "Export file not found or not readable: " . $argv[1] . "\n");
  fwrite(STDERR, "Working directory: " . getcwd() . "\n");
  exit(1);
}

$input = file_get_contents($argv[1]);
if ($input === FALSE) {
  fwrite(STDERR, "Could not read the export file.\n");
  exit(1);
}

$hex = preg_replace('/\s+/', '', $input);
if ($hex === '' || strlen($hex) % 2 !== 0 || !ctype_xdigit($hex)) {
  fwrite(STDERR, "Expected a complete hexadecimal field value without headers.\n");
  exit(1);
}

$serialized = hex2bin($hex);
if ($serialized === FALSE) {
  fwrite(STDERR, "Hexadecimal decoding failed.\n");
  exit(1);
}

// Accept only exports from the trusted database, never untrusted input.
// Disabling object instantiation is an additional precaution, not a trust check.
$data = unserialize($serialized, array('allowed_classes' => FALSE));
if (!is_array($data)) {
  fwrite(STDERR, "The decoded order data is not a PHP array.\n");
  exit(1);
}

$result = array(
  'latest' => isset($data['uc_checkout_terms_latest'])
    ? $data['uc_checkout_terms_latest'] : NULL,
  'log' => isset($data['uc_checkout_terms_log'])
    ? $data['uc_checkout_terms_log'] : array(),
);

if (!is_array($result['log']) || !$result['log']) {
  fwrite(STDERR, "No legal confirmation log was found in this export.\n");
  exit(1);
}

$json = json_encode(
  $result,
  JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES
);
if ($json === FALSE) {
  fwrite(STDERR, "JSON encoding failed: " . json_last_error_msg() . "\n");
  exit(1);
}

echo $json . PHP_EOL;
```

`unserialize()` darf auch mit `allowed_classes = FALSE` nicht als sichere Verarbeitung beliebiger fremder Dateien verstanden werden. Nur kontrollierte Exporte der eigenen vertrauenswürdigen Datenbank verwenden.

Syntax und Aufruf:

```bash
php -l inspect-checkout-terms.php
php inspect-checkout-terms.php order-126-data.hex
```

Bei abweichenden Arbeitsverzeichnissen absolute Pfade verwenden. Die Datei wird relativ zum aktuellen Arbeitsverzeichnis gesucht, nicht automatisch relativ zum Skript.

Für einen lesbaren Auswertungsexport:

```bash
umask 077
php inspect-checkout-terms.php order-126-data.hex > order-126-legal-log.json
```

Nur bei erfolgreichem Programmende ist diese Ausgabe vollständig; Fehlermeldungen werden auf STDERR geschrieben. Die HEX-Datei zusätzlich unverändert aufbewahren. JSON ist eine abgeleitete Darstellung, kein byteidentischer Ersatz für die Datenbankquelle.

## 7. Inhalt fachlich und technisch prüfen

| Feld | Prüffrage |
|---|---|
| `latest` | Existiert ein Eintrag mit genau diesem Schlüssel unter `log`? |
| `schema_version` | Welche Snapshot-Struktur liegt vor? |
| `order_id` | Stimmt die ID mit dem abgefragten Datensatz überein? |
| `uid` | Welches Konto wurde zugeordnet? `0` kennzeichnet einen Gast, nicht eine verifizierte Identität. |
| `timestamp`, `datetime_utc` | Stimmen Unix-Zeit und UTC-Darstellung zusammen? |
| `event` | Welcher Verarbeitungsschritt wurde protokolliert? |
| `documents` | Sind die für diesen Vorgang erwarteten Rechtstexte enthalten? |
| `label`, `version` | Welche Bezeichnung und Fassung waren zugeordnet? |
| `parts` | Sind Quelltext, Textformat und gegebenenfalls Node-/Revisionsdaten enthalten? |
| `html` | Ist die beim Vorgang gespeicherte gefilterte Darstellung vorhanden? |
| `confirmation_text` | Welcher konkrete Bestätigungstext wurde angezeigt? |
| `confirmations` | Welcher Zustand wurde für dieselbe Dokumentkennung gespeichert? |

Die Zustände unter `confirmations` bedeuten in dieser Implementierung:

| Wert | Bedeutung |
|---|---|
| `true` | Checkbox als aktiviert protokolliert |
| `false` | Optionale Checkbox nicht aktiviert |
| `null` | Informationseintrag ohne Checkbox |

Eine verpflichtende Bestätigung mit `false`, fehlende Dokumentkennungen oder ein ungültiger `latest`-Verweis müssen untersucht werden. Immer alle relevanten Einträge unter `log` prüfen, nicht ausschließlich den von `latest` referenzierten Eintrag. Gleiche Payloads können vom Modul dedupliziert werden; die Anzahl der Logeinträge entspricht daher nicht zwingend der Anzahl der Formularübermittlungen.

Die tatsächlich erwartete Dokumentmenge lässt sich nicht allein aus dem Snapshot beweisen: Dafür muss auch die für diesen Zeitpunkt gültige Konfiguration beziehungsweise deren dokumentierter Stand vorliegen.

## 8. Aussagegrenzen des Nachweises

`event = checkout_form_submitted` dokumentiert das Absenden beziehungsweise die Verarbeitung des Checkout-Formulars. Daraus folgt allein kein Nachweis für:

- endgültigen Vertragsabschluss oder erfolgreiche Zahlung;
- tatsächliches Lesen oder Verstehen;
- eine verifizierte natürliche Person oder deren Alter;
- Unverändertheit der Datenbank seit dem Ereignis;
- die rechtliche Wirksamkeit des Textes und seiner Einbindung.

`format_sha256` bezieht sich auf die im Modul gehashte Textformatkonfiguration. Er ist weder eine elektronische Signatur noch ein unabhängiger Zeitstempel und archiviert auch nicht den Programmcode aller Filter. In Snapshots gespeicherte HTML-Texte nicht ungeprüft im Browser ausgeben. Verlinkte Bilder und sonstige externe Ressourcen sind nicht automatisch mitarchiviert.

## 9. Exportstand sichern und Auswertung dokumentieren

Nach erfolgreicher Auswertung im geschützten Arbeitsverzeichnis:

```bash
sha256sum order-126-data.hex order-126-legal-log.json > order-126-SHA256SUMS.txt
sha256sum -c order-126-SHA256SUMS.txt
```

Prüfsummen dokumentieren die exportierten Dateien ab diesem Sicherungszeitpunkt. Sie beweisen nicht, dass die Quelldaten zuvor unverändert waren. Eine gemeinsam mit den Dateien beliebig änderbare Prüfsummendatei ist kein unabhängiger Manipulationsschutz.

Ein Prüfvermerk sollte mindestens enthalten:

- bearbeitende Person und Auswertungszeitpunkt einschließlich Zeitzone;
- Shop-Instanz, Datenbankzuordnung und Bestellnummer;
- Modulstand, verwendetes Hilfsskript und ausgeführte Abfragen;
- Herkunft des Exports beziehungsweise Backup-/Snapshot-Kennung;
- Exportgröße und Prüfsummen;
- geprüfte Log-/Dokumentkennungen und festgestellte Bestätigungszustände;
- Plausibilitätsabweichungen, Aussagegrenzen und Prüfergebnis;
- geschützter Ablageort und maßgebliche Aufbewahrungsregelung.

Keine Passwörter in den Prüfvermerk übernehmen. Reale Exporte, Bestellinhalte und personenbezogene Daten nicht in ein öffentliches GitHub-Wiki oder ein öffentliches Repository hochladen.

## 10. Zusätzliche Maßnahmen für eine revisionssichere Gesamtlösung

Je nach rechtlichem und organisatorischem Bedarf sind insbesondere zu bewerten:

- getrennte Rollen, minimale Schreibrechte und nachvollziehbare administrative Zugriffe;
- unabhängige Änderungsprotokollierung bereits ab der Entstehung der Nachweise;
- versionierte beziehungsweise unveränderbare Archivierung mit kontrollierten Aufbewahrungs- und Löschregeln;
- gesicherte Zeitbasis und dokumentierte Systemkonfiguration;
- unabhängige Integritätssicherung, gegebenenfalls Signaturen, Siegel oder vertrauenswürdige Zeitstempel;
- Sicherung der historischen Rechtstexte und relevanten Konfigurationsstände;
- geprüfte Backups und Wiederherstellungsverfahren;
- dokumentierte Verfahrensbeschreibung und regelmäßige Kontrollen.

BSI TR-03125/TR-ESOR behandelt die langfristige Beweiswerterhaltung kryptographisch signierter Dokumente. Sie ist ein möglicher fachlicher Bezugspunkt, aber weder ein Funktionsmerkmal noch eine Zertifizierung dieses Moduls. Aus dieser Anleitung folgt nicht, dass für jede Kenntnisnahme zwingend ein qualifizierter Zeitstempel erforderlich wäre.

## Quellen und weiterführende Hinweise

- [PHP-Handbuch: unserialize() und Sicherheitswarnung](https://www.php.net/manual/en/function.unserialize.php)
- [MariaDB-Dokumentation: HEX()](https://mariadb.com/docs/server/reference/sql-functions/string-functions/hex)
- [BSI: TR-03125 – Beweiswerterhaltung kryptographisch signierter Dokumente](https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr03125/TR-03125_node.html)