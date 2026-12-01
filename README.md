# Changesets is a release-management tool

## setup tip

By default, Changesets does not version private packages ("private": true). If you want to version private packages, update `.changeset/config.json`:

```
{
// keep the generated fields, set this one
"privatePackages": { "version": true, "tag": true }
}
```

## scripts

```
  "scripts": {
    //...
    "changeset": "changeset",  // every PR
    "version": "changeset version",  // at release time
    "publish": "changeset publish && git push --follow-tags" // after executing the version command and committing the changes.
  },
```

## tip

Make sure to push the tags to your git remote after creating(changeset publish) them(git push --follow-tags).
