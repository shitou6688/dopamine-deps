# Dopamine Essential Deps

A flat apt repo for Dopamine / Dopamine-roothide containing ElleKit 1.2, PreferenceLoader 2.2.6-1 and libiosexec1 1.3.1.

Add this source URL in Sileo / Zebra:

```
https://raw.githubusercontent.com/shitou6688/dopamine-deps/main/
```

Alternate (usually faster in mainland China):

```
https://cdn.jsdelivr.net/gh/shitou6688/dopamine-deps@main/
```

Both `iphoneos-arm64` and `iphoneos-arm64e` variants are provided so the same source works on official Dopamine and RootHide builds. The repo is unsigned; add it with `[trusted=yes]` (the provided .list/.sources files already do).
