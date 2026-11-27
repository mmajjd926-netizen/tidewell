# Tidewell

A tiny interactive interference pond, published fully on chain with **ABX FS**.

Click anywhere to drop a wave source; every source radiates rings with its own wavelength, and the
canvas shows how they add up (constructive bands bright, destructive bands dark). Up to 12 sources.

- click / tap: drop a source
- shift+click or long-press: remove the nearest source
- `space`: pause · `c`: clear · `p`: cycle the palette
- the URL fragment stores the whole pond (`#palette;x,y,wavelength;...`), so any composition is a shareable link

The whole project is one self-contained `site/index.html` (~3.3 KB, no dependencies, no network
requests, no external assets). Everything is original; no templates or third-party assets.

## Reproduce

```sh
npm install -g @artblocks/abxfs-cli            # tested with 0.5.0, Node 22
abxfs upload ./site --chain base --dry-run                  # prints the root CID offline
abxfs auth login                                 # ABX creator account (email sign-in)
abxfs upload ./site --chain base-sepolia --name tidewell --embedded   # rehearsal
abxfs upload ./site --chain base --name tidewell --embedded           # mainnet
abxfs read <rootCid> --path index.html --chain base                    # read back
```

Local preview: open `site/index.html` in any browser.

## Deployments

See `DEPLOYMENTS.md`.

License: MIT
