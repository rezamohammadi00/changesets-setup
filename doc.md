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
    "changeset": "changeset",         // when merge
    "version": "changeset version",  // to update the package versions and changelogs
    "release": "changeset release"  // after version and commit
  },
```
