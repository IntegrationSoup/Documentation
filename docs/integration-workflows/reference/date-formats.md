# Dates and times from JSON, XML, and CSV

This page says what Integration Soup writes when a value in a JSON, XML, or CSV message is a date or a time, and which date format to choose.

The examples are from a server in New York.

## With a date format

Choose the format on the binding, on a parameter, or in the text: `${VisitTime:yyyyMMddHHmmss}`.

| Received | Format | Written |
| --- | --- | --- |
| `2026-11-02T14:30:00Z` | `yyyyMMddHHmmss` | `20261102093000` |
| `2026-11-02T14:30:00-05:00` | `yyyyMMddHHmmss` | `20261102143000` |
| `2026-11-02T14:30:00Z` | HL7 Date Time with Zone | `20261102093000-0500` |
| `1980-03-22T00:00:00Z` | `yyyyMMdd` | `19800322` |

- **A format with a time in it** gives the time in the time zone of the server. That is so for a time that ends in `Z` (UTC) and for a time with an offset, such as `-05:00`.
- **A format with only a date** gives the date as it was written, whatever its time zone. A date of birth stays the same on every server.

When daylight saving time ends, one hour comes twice. In New York, `2026-11-01T05:30:00Z` and `2026-11-01T06:30:00Z` both give `20261101013000`. Use **HL7 Date Time with Zone** where that matters: it gives `20261101013000-0400` and `20261101013000-0500`.

## Without a date format

A date in a JSON message is written the way it was received, such as `2026-11-02T14:30:00Z`. A filter, a lookup, or a script that compares the value sees that same text.

## Write a date to a database

SQL Server takes a date that ends in `Z` into a `datetime` or `smalldatetime` column. It refuses a date with an offset, such as `-05:00`, and a date with more than three decimals in its seconds. Choose the format `yyyy-MM-ddTHH:mm:ss` on that parameter.

A `datetime2` column accepts an offset, but SQL Server drops it and keeps the time as it was written.

## Related pages

- [Variables](../variables.md)
- [Dates and times in FHIR messages](../fhir/fields-and-codes.md#dates-and-times)
