# Family Finance

This repository is the SideStore update source for Family Finance.

Add this source in SideStore:

https://raw.githubusercontent.com/coachhershey16/Family-Finance-Releases/main/source.json

It holds the SideStore manifest and the app icon, with no app code or data. Finished unsigned `.ipa` files are GitHub Release assets. `source.json` is the only manifest. `icon.png` is a 512×512 PNG, and `apps[0].iconURL` points at its raw GitHub URL. SideStore requires that `iconURL` to decode the source.

A release script prepends one object at the start of `apps[0].versions` (newest first):

```json
{
  "version": "",
  "buildVersion": "",
  "date": "",
  "size": 0,
  "downloadURL": "https://github.com/coachhershey16/Family-Finance-Releases/releases/download/<tag>/FamilyFinance.ipa",
  "minOSVersion": "17.0"
}
```

Fill in `version`, `buildVersion`, `date` (ISO 8601), `size` (the `.ipa` size in bytes), and `downloadURL` (replace `<tag>` with the GitHub release tag). Keep `minOSVersion` at `17.0`. SideStore reads that minimum from each version entry.
