# setup tip

By default, Changesets does not version private packages ("private": true). If you want to version private packages, update `.changeset/config.json`:

```
{
//...
"privatePackages": { "version": true, "tag": true }
}
```

# scripts

```
  "scripts": {
    //...
    "changeset": "changeset",                                 // after merging changes
    "version": "changeset version",                           // to update the package versions and changelogs
    "publish": "changeset publish && git push --follow-tags"  // after <pnpm run version> and <git commit>
  },
```
