# Texas History

Per-app notes for the entry in `/app-ads.txt`.

| Field | Value |
|---|---|
| Display name | Texas History |
| Bundle ID | `com.defnota.TexasHistory` |
| Widget bundle ID | `com.defnota.TexasHistory.widget` |
| Source repo | <https://github.com/defnotallc/texashistory> (private) |
| Public privacy & support page | <https://defnotallc.github.io/texashistory/> |
| App Store team | Definitely Not A LLC |
| AdMob publisher ID | `pub-1306237465756584` |
| AdMob app ID | `ca-app-pub-1306237465756584~3147890162` |

## `app-ads.txt` entry

The single authorized-seller line below lives in `/app-ads.txt` under
this app's section comment. Do not duplicate it elsewhere — the file
must remain a single shared file at the host root per IAB spec.

```
google.com, pub-1306237465756584, DIRECT, f08c47fec0942fa0
```

## Notes

- The privacy / support / terms page (`index.html`) is served from this same
  repo at `/texashistory/`, following the `huntforge` and `sourdoughcraft`
  pattern rather than the separate-project-repo pattern used by
  `western-dance-studio`.
- The app links to that page by anchor: `#privacy`, `#terms`, `#support`
  (see `AppLinks.swift` in the app repo). Renaming those anchors breaks
  the in-app Settings links.
- This directory holds metadata only and is not served as a web page.
