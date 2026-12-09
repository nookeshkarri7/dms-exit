# DMS Exit: export a CPA firm's documents to verified folders

DMS Exit copies an accounting firm's document store into plain Windows folders (Client \ Year \ Category \ file) and proves every copy with a SHA-256 checksum. It runs on the firm's own PC, and nothing is uploaded.

**[Get it from Microsoft](https://apps.microsoft.com/detail/9NJSKGHFFQZN)** · [Website](https://nktools.qranalytica.com/dmsexit/) · [Privacy policy](https://nktools.qranalytica.com/dmsexit/privacy/)

## Why it exists

Firms leaving an old document management system are often quoted thousands of dollars for a migration, or told to keep paying for the old system just to read their own files. DMS Exit gets the documents out into ordinary folders that any program can open, and gives you a manifest showing that nothing was lost.

## What it does

- Reads a local folder or a network share (`\\server\share`), including folders nested deeper than Windows' 260-character limit
- Read-only on the source: never changes or deletes anything
- Free scan: document count, total size, clients, a preview and the licence size you need
- Copies every document, reads it back and checks its SHA-256 before keeping it, then writes a `manifest-<time>.csv`
- Resumes after a dropped network: finished files are skipped
- Stores with coded file names: export the system's index to `dms-index.csv` (columns `file, client, year, category, name`) and each document is exported under its real name and folder

| Scan | Licence | Export |
|---|---|---|
| ![Free scan with preview](docs/assets/1-scan.jpg) | ![Licence sized to your data](docs/assets/2-licence.jpg) | ![Every document verified](docs/assets/3-export.jpg) |

## Pricing

Scanning and preview are free. Exporting needs a one-time licence sized to the document store: under 25 GB $299, up to 250 GB $599, unlimited $999. No subscription. IT providers can get offline keys for clients without internet access.

Prefer not to do it yourself? We run the export on your PC over a screen share: [ask for a quote](https://nktools.qranalytica.com/dmsexit/#service).

## Support

Email anithabheesetty@gmail.com.

DMS Exit is an independent app by Nookesh Karri. All client names in the screenshots are invented demo data.
