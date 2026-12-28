# Packaging patches

Optional `NNNN-*.patch` files applied in sorted order to a pristine checkout of
`UPSTREAM_REF` by `scripts/prepare-source.sh`.

Currently empty: upstream fastfetch carries native iOS support, bootstrap path
derivation (`<bootstrap>/etc/` and `dpkg/status`), iGhostVT terminal/font
detection, SpringBoard WM, WMTheme, and PosterKit Wallpaper. Add minimal,
single-purpose patches here only when packaging needs something upstream does
not yet ship.
