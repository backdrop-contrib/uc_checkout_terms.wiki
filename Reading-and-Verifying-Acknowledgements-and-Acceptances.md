This guide explains how to export, inspect, and document the confirmations stored by `uc_checkout_terms` for an order using read-only database queries.

> **Limits of audit-proof storage:** The module stores traceable order records, not an immutable archive. Database administrators can change these records and the hashes stored alongside them. This procedure makes an existing record inspectable and preserves an exported state; it does not establish that the record has remained unchanged since checkout or independently guarantee its legal validity or evidential weight. An audit-proof solution requires additional technical and organizational measures.

## 1. Prerequisites and safeguards

- Authorized access to the correct database and shop instance.
- Preferably a database account with read-only permissions for the required tables.
- PHP CLI version 7 or later for the helper script below.
- A protected working directory outside the publicly accessible web directory, or one with verified access protection. A directory named `private` is not automatically protected.
- A trusted export from your own database. Do not process serialized files from untrusted sources.

This guide uses order `126` as an example. Replace it with the order being inspected. If your database tables have a prefix, include that prefix. The queries are intended for phpMyAdmin or a MySQL/MariaDB client and use actual table names without Drupal/Backdrop curly-brace placeholders.

Where possible, use a consistent database snapshot or documented backup for the inspection. Separate queries executed while other processes are writing to the database may represent different points in time.

## 2. Where the data is stored

| Location | Contents |
|---|---|
| `uc_order_admin_comments` | A readable summary stored as an internal order comment |
| `uc_orders.data` | A PHP-serialized array of additional order data |
| `uc_checkout_terms_log` inside `data` | Confirmation events, including document snapshots |
| `uc_checkout_terms_latest` inside `data` | A reference to the most recently associated log entry |

This guide describes snapshot schema `schema_version = 2` used by the extended repeatable-document implementation. Earlier module versions may contain different or fewer fields.

The administrative comment is a summary. Inspect the structured snapshot for a complete review. Do not retrospectively edit existing comments or snapshots to correct wording or remove quotation marks.

## 3. Inspect the internal order comment

```sql
SELECT comment_id, order_id, uid, message, created
FROM uc_order_admin_comments
WHERE order_id = 126
ORDER BY created, comment_id;
```

In this version, the module's comment starts with:

```text
Legal confirmations recorded.
```

Distinguish this entry from other comments, such as the notification that an order was received. The presence of the comment alone does not establish that a complete snapshot exists.

## 4. Check for structured confirmation data

```sql
SELECT
  order_id,
  OCTET_LENGTH(data) AS data_bytes,
  LOCATE('uc_checkout_terms_log', data) > 0 AS has_legal_log,
  LOCATE('uc_checkout_terms_latest', data) > 0 AS has_latest_reference
FROM uc_orders
WHERE order_id = 126;
```

For a recorded event in this module version, both `has_...` columns normally return `1`. This query only searches for key names; it does not validate the structure, completeness, or authenticity of the contents.

The `data` column contains PHP serialization, not JSON. `JSON_EXTRACT()` is therefore not suitable. Never edit the field using a text editor or SQL search-and-replace: serialized strings include byte-length information that can become invalid.

## 5. Export the complete database value

```sql
SELECT
  HEX(data) AS data_hex,
  LENGTH(HEX(data)) AS hex_characters
FROM uc_orders
WHERE order_id = 126;
```

`HEX()` represents each byte as two hexadecimal characters. This SELECT query does not automatically create an export file.

### Export using phpMyAdmin

1. Enable the full display of cell contents. Depending on the version, this may be available under “Extra options” and “Full texts”.
2. Copy the entire `data_hex` value, not the truncated preview.
3. Save only that value as `order-126-data.hex`: no column heading, quotation marks, SQL statement, or ellipsis.
4. If you saved the file on your workstation, transfer it to the server before running the inspection over SSH.

Alternatively, run the following command in a protected working directory in your SSH session:

```bash
umask 077
cat > order-126-data.hex
```

Paste the complete hexadecimal value, press Enter, and then press Ctrl+D to finish. Note that `>` overwrites an existing file with the same name.

### Check completeness

The number of hexadecimal characters, excluding whitespace, must match `hex_characters` from the same SQL query. For example, a field containing 1,201 bytes produces 2,402 hexadecimal characters. This example is not a fixed length for other orders or later database states.

## 6. Read the snapshot using a CLI helper script

Save the following helper as `inspect-checkout-terms.php` in your protected working directory. It is not automatically provided by the module and does not generate a database export.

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

Even with `allowed_classes = FALSE`, `unserialize()` must not be treated as a safe way to process arbitrary third-party files. Use only controlled exports from your own trusted database.

Check the syntax and run the helper:

```bash
php -l inspect-checkout-terms.php
php inspect-checkout-terms.php order-126-data.hex
```

Use absolute paths if the files are in different directories. A relative input path is resolved against the current working directory, not automatically against the script's directory.

To save a readable inspection export:

```bash
umask 077
php inspect-checkout-terms.php order-126-data.hex > order-126-legal-log.json
```

The output is complete only if the program exits successfully. Error messages are written to STDERR. Retain the original HEX file unchanged as well: JSON is a derived representation, not a byte-identical replacement for the database source.

## 7. Review the contents

| Field | Review question |
|---|---|
| `latest` | Does an entry with exactly this key exist under `log`? |
| `schema_version` | Which snapshot structure is present? |
| `order_id` | Does the ID match the queried order? |
| `uid` | Which account was associated with the event? `0` denotes a guest, not a verified identity. |
| `timestamp`, `datetime_utc` | Are the Unix timestamp and UTC representation consistent? |
| `event` | Which processing step was recorded? |
| `documents` | Are the legal documents expected for this event present? |
| `label`, `version` | Which label and version were associated with the document? |
| `parts` | Are source text, text format, and applicable node/revision metadata present? |
| `html` | Is the filtered representation stored for the event present? |
| `confirmation_text` | What exact confirmation wording was displayed? |
| `confirmations` | Which state was recorded for the same document ID? |

In this implementation, values under `confirmations` mean:

| Value | Meaning |
|---|---|
| `true` | The checkbox was recorded as selected |
| `false` | An optional checkbox was not selected |
| `null` | An information-only entry had no checkbox |

A required confirmation recorded as `false`, missing document IDs, or an invalid `latest` reference must be investigated. Review all relevant entries under `log`, not only the one referenced by `latest`. Identical payloads may be deduplicated by the module, so the number of log entries does not necessarily equal the number of form submissions.

The snapshot alone cannot prove that the expected document set was complete. That requires the configuration applicable at the time, or a documented historical configuration state.

## 8. Limits of what the record establishes

`event = checkout_form_submitted` records submission or processing of the checkout form. On its own, it does not establish:

- final contract formation or successful payment;
- actual reading or understanding;
- a verified natural person or their age;
- that the database has remained unchanged since the event;
- the legal effectiveness of the wording or its presentation.

`format_sha256` refers to the text-format configuration hashed by the module. It is neither an electronic signature nor an independent timestamp, and it does not archive the executable code of all filters. Do not display stored snapshot HTML in a browser without appropriate safeguards. Linked images and other external resources are not automatically archived.

## 9. Preserve the export and document the inspection

After successful inspection, run the following commands in your protected working directory:

```bash
sha256sum order-126-data.hex order-126-legal-log.json > order-126-SHA256SUMS.txt
sha256sum -c order-126-SHA256SUMS.txt
```

Checksums document the exported files from this preservation point onward. They do not establish that the source data was unchanged before export. A checksum file that can be freely changed alongside the files is not independent tamper protection.

An inspection record should include at least:

- the person performing the inspection and its date/time, including timezone;
- the shop instance, database identification, and order ID;
- the module version, helper script used, and executed queries;
- the export's origin or backup/snapshot identifier;
- the export size and checksums;
- the inspected log/document IDs and recorded confirmation states;
- discrepancies, limitations, and the inspection outcome;
- the protected storage location and applicable retention rules.

Do not include passwords in the inspection record. Never upload real exports, order contents, or personal data to a public GitHub wiki or public repository.

## 10. Additional measures for an audit-proof overall solution

Depending on legal and organizational requirements, assess the need for:

- separation of roles, minimal write permissions, and traceable administrative access;
- independent change logging from the time evidence is created;
- versioned or immutable archival storage with controlled retention and deletion;
- a reliable time source and documented system configuration;
- independent integrity protection, potentially including signatures, seals, or trusted timestamps;
- preservation of historical legal texts and relevant configuration states;
- tested backups and restoration procedures;
- documented operating procedures and regular reviews.

BSI TR-03125/TR-ESOR addresses the long-term preservation of evidence for cryptographically signed documents. It can serve as a technical reference, but compliance with it is neither a feature nor a certification of this module. This guide does not imply that every acknowledgement requires a qualified electronic timestamp.

## References and further reading

- [PHP manual: unserialize() and its security warning](https://www.php.net/manual/en/function.unserialize.php)
- [MariaDB documentation: HEX()](https://mariadb.com/docs/server/reference/sql-functions/string-functions/hex)
- [BSI: TR-03125 — Preservation of evidence for cryptographically signed documents](https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr03125/TR-03125_node.html)