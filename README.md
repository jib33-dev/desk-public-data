# desk-public-data

Data files for declared research tests. Each file is built from public sources by a script, and its SHA-256 and
row count are written into the test's declaration before any test reads it. Nothing here is a recommendation of
any kind.

## ins_events_v1.csv

Issuer-days with at least one open-market purchase reported by an officer or director on SEC Form 4.

| | |
|---|---|
| Rows | 202,696 (plus the header line) |
| Bytes | 4,703,587 |
| SHA-256 | `5d797a2a105d5e830629ab42888185e178ae7198d8affbf898f9fa8925c2bedb` |
| Filing dates | 2006-01-03 to 2026-09-03 |
| Format | ASCII, `\n` line ends, header `filing_date,ticker,cik`, rows `YYYY-MM-DD,TICKER,CIK` |
| Order | filing date, then ticker (by character code), then CIK as a number |
| Built | 2026-12-11, twice, by two scripts from two authors, to the same bytes |

**Source.** The SEC's "Insider Transactions Data Sets" (https://www.sec.gov/data-research/sec-markets-data/insider-transactions-data-sets),
the 83 quarterly files 2006 Q1 to 2026 Q3, downloaded on 2026-12-10. Tables read: `SUBMISSION`, `REPORTINGOWNER`,
`NONDERIV_TRANS`. The file holds no names, no amounts, no accession numbers and no security titles.

**Columns.** `filing_date`: the filing's date in the data set. `ticker`: the issuer's trading symbol as filed,
normalised (below). `cik`: the issuer's SEC central index key, without leading zeros.

**A row** is one (filing date, issuer) with at least one qualifying filing. A filing qualifies when all of these hold:

1. Its document type is exactly `4`.
2. It has a non-derivative transaction line on which, together: transaction code `P`; acquired/disposed code `A`;
   transaction form type `4`; the equity-swap field is not `1` or `true`; the price per share is a number above
   zero; the trade date is 0 to 7 calendar days before the filing date; the security title, in lower case, contains
   one of `common`, `ordinary`, `class a`, `class b`, `shares`, `stock` and none of `prefer`, `warrant`, `note`,
   `debenture`, `bond`, `unit`, `option`, `right`, `depositary`.
3. At least one reporting owner's relationship contains `Director` or `Officer`.
4. The issuer CIK is all digits and above zero.
5. The ticker, after normalising, is 1 to 8 characters of `A`-`Z`, `0`-`9` and `.`, and is not `NONE`.

**Ticker normalising.** Upper case; whitespace, brackets, braces and quotation marks removed; the part after the
last colon kept; `/` and `-` replaced by `.`.

**Left out.** Issuer-days dated after 2026-09-03 (468), and issuer-days whose qualifying filings carry two
different tickers (147). No dollar threshold is applied. The Rule 10b5-1 flag is not used.

**Counts of the build.** 4,496,561 submissions read; 822,366 code-`P` lines on Form 4s, of which 696,391 qualify;
274,238 qualifying filings; 203,311 issuer-days before the two exclusions above.

**Use.** The file was declared, with its hash, on 2026-12-11 as the input of one pre-registered test. A reader
should fetch it from an address pinned to a commit of this repository and compare the SHA-256 before use.
