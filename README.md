# PanoOne Plugin Index

[Plugin marketplace](https://github.com/fanrj3/PanoOne) catalog. PanoOne loads [index.json](index.json) from the main branch and falls back to its bundled copy offline. Browsing does not install or execute plugins.

| Plugin | Repository | Distribution |
| --- | --- | --- |
| AutoRemote | [the-bluespace/panoone.autoremote](https://github.com/the-bluespace/panoone.autoremote) | Optional |
| Google Street View | [the-bluespace/panoone.gsv](https://github.com/the-bluespace/panoone.gsv) | Recommended download |
| Street View depth | [the-bluespace/panoone.gsv-depth](https://github.com/the-bluespace/panoone.gsv-depth) | Optional |
| Mapillary | [the-bluespace/panoone.mapillary](https://github.com/the-bluespace/panoone.mapillary) | Bundled source |
| Core operations | [the-bluespace/panoone.ops-core](https://github.com/the-bluespace/panoone.ops-core) | Data engine component |

## Submit a plugin or update

Open a pull request changing `index.json`. Give the release URL, supported platforms, permissions, data handling and test results in the PR. Use a unique lowercase plugin id, a public GitHub `owner/repository`, a stable `x.y.z` version matching tag `vx.y.z`, category (`source`, `processing`, `transfer` or `other`), and localized name and description with an English fallback.

Publish the portable `.panoplugin` and its `.sha256` sidecar. Set `packageHash` to the lowercase SHA-256 of the **uncompressed plugin.json bytes in the published package**, not the archive checksum. Do not replace an existing release in place.

Maintainers should verify the package, permissions, publisher and source before merging. Listing does not constitute signing. PanoOne checks the package identity before showing its normal permission dialog.
