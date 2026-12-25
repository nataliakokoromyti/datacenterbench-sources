# How to read the archive in code

[Back to the archive](../README.md) · [Source catalog](sources.csv) · [File inventory](files.csv)

Run the examples from the root of this repository, where you see `tickets/`, `manuals/` and `index/`.

## Find a ticket and its files

The catalog has one row per public source. The inventory has one row for each link between a source and a file. Join the two on `id`. Read it as text to preserve leading zeros in IDs such as `009`.

This example uses only the Python standard library. It looks up the drive failure from the README and checks the saved page against its recorded checksum.

```python
import csv
import hashlib
from pathlib import Path

def read_index(name):
    with (Path("index") / name).open(encoding="utf-8-sig", newline="") as f:
        return list(csv.DictReader(f))

sources = {row["id"]: row for row in read_index("sources.csv")}
files = read_index("files.csv")

source = sources["223"]
print(source["title"])
for row in files:
    if row["id"] == source["id"]:
        path = Path(row["path"])
        assert hashlib.sha256(path.read_bytes()).hexdigest() == row["sha256"]
        print(path.as_posix())
```

You should see `T205253 db1069 has errored disk in slot 7` and `tickets/hardware/T205253.html`. This is the drive failure in slot 7 from the [overview](../README.md). The [ticket guide](repair-and-follow-up.md) summarizes the replacement and completed rebuild. The original HTML contains the operator’s comments and the controller output. The CSV files describe the documents.

## How the rows fit together

| Field | How to use it |
| --- | --- |
| `id` | Identifies a source. Several IDs can refer to the same outage. The [related records](related-records.md) page shows examples. |
| `file` in the catalog | Starting point for one source. Use the inventory to find every attachment. |
| `path` in the inventory | Location of the saved file relative to the archive directory. Use this path after restoring the large files below. |
| `locator` | Where to look within a shared file, such as an incident ID in a JSON feed or page numbers in a PDF. A blank value means no extra location is specified. |
| `source_url` and `download_url` | The publisher's original page and the address of the saved copy. They can differ for attachments and archived editions. |
| `copy` | Tells you whether you have a publisher page, archived report, dataset, alternative edition or other type of record. |
| `bytes` and `sha256` | Expected size and checksum of the saved file after any decompression. |
| `download_bytes` and `download_sha256` | Size and checksum of the original download, before any changes described under [Coverage](#coverage). |

Of the 424 catalog entries, 406 map to 467 distinct files through 478 inventory rows. The other 18 have `copy` set to `Publisher link` and an empty `file` field. See [publisher links](publisher-links.md) or join [publisher-links.csv](publisher-links.csv) on `id` for their download URLs and checksums. Some sources include multiple attachments. Some Google Cloud incidents share a feed. To read each file once, group by `path` and keep every associated `id` and `locator`.

## Opening the three compressed files

In a Git checkout, 464 files open directly. The inventory column `stored_as` gives the checked-in name or the pattern matching the numbered parts. Run the commands below once from the root of a fresh checkout with XZ installed. They restore the three compressed files to the locations in `path`.

```sh
xz -dk security/physical-access/378-*full-report.pdf.xz
cd datasets/191-files
cat AAU_air_speed.csv.xz.part-* | xz -dc > AAU_air_speed.csv
cat AAU_temperature_and_power_use.csv.xz.part-* | xz -dc > AAU_temperature_and_power_use.csv
cd ../..
```

[Stored checksums](SHA256SUMS) cover the files in Git before extraction. To verify a restored file, use its `sha256` in the inventory.

## Coverage

- [Five unavailable records](unavailable.csv) have publisher links only. They are separate from the 424 catalog entries. We have no file checksum for these five records.
- Eight reports are archived PDF captures. For 21 Google Cloud incidents, use `locator` to find the entry within one of ten complete JSON feeds.
- Sources `133` and `154` use other editions. Source `153` contains only [Eaton’s three-page maintenance procedure](../manuals/power/153-Eaton-UPS-preventive-maintenance-R2.pdf), reproduced from pages 29–31 of the cited PDF. All other pages in that packet are unrelated to the procedure and have been omitted.
- Sources `191`–`199` and `202` have limited coverage. Source `191` includes the full measurement series and omits duplicate exports for individual periods. Some repositories have only a landing page, a schema or a subset of files.
- We removed temporary form values, search tokens or signed asset parameters from 166 HTML pages. The text of each page was checked against the original download. The file inventory records both checksums.
- Saved HTML pages may run publisher scripts or load external resources when opened in a browser. Read them as text for offline processing. Only the files listed in the inventory are included. See the [dataset credits](Dataset-credits.txt) and [Zenodo credits](Zenodo-credits.txt) for attribution. Publisher terms apply.
