# to-blob-sample
Small browser benchmark comparing canvas export performance across toBlob, getImageData, and toDataURL-to-Blob.

## Local run
Open index.html directly in a browser, or serve with a local static server:

```bash
python3 -m http.server 8123
```

Then open http://127.0.0.1:8123.

## GitHub Pages
This repository is configured to deploy from the main branch.

Live site: https://rcosta-daon.github.io/to-blob-sample/

In GitHub Settings > Pages, set:

- Source: Deploy from a branch
- Branch: main
- Folder: / (root)
