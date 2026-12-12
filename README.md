# Phainora · Coastal bathymetry

[Download Coastal.depth (v1)](https://github.com/AlmostSensible/Phainora-Data/releases/download/v1/Coastal.depth) · 144,338,050 bytes  
SHA-256: `1939193374990946626835dc3411dc8f1ef1bdf54422916a2b3b727e4d0d24cd`

An independently processed grid for regional wave experiments. Not for navigation, emergency warnings or inundation forecasting.

## Sources and processing

- NOAA National Centers for Environmental Information (2022), [ETOPO 2022 15 Arc-Second Global Relief Model](https://doi.org/10.25921/fd45-gt74). This derivative uses the **60 arc-second surface** grid, not the native 15″ resolution. [Product documentation](https://www.ncei.noaa.gov/products/etopo-global-relief-model).
- Made with [Natural Earth](https://www.naturalearthdata.com/downloads/10m-physical-vectors/), 1:10m land and minor islands ([public domain](https://www.naturalearthdata.com/about/terms-of-use/)). The rasterized mask excludes cells with at least half land coverage.

Depths are positive integer meters, rounded from negative elevations. Dry or excluded cells are zero. The 21,600 × 10,800 grid starts at the northwest corner (180° W, 90° N) and runs east then south. Grid spacing is not local survey accuracy. Small islands and channels can be unresolved.

The file begins with 2,593 little-endian UInt32 byte offsets including the end of file. Each of the 72 × 36 tiles contains 300 × 300 little-endian UInt16 values, delta-encoded along each row (modulo 65,536, reset to zero at row start) and LZFSE compressed.

### Input SHA-256 checksums

```
9d27d4b8ea8e76977e2988bca667d7c8fa68b927355feffcddd6b4875a7fd08e  ETOPO_2022_v1_60s_N90W180_surface.tif
4cad3a49bc75c1a4c2f3d7efae04f2f8e63151c96764b2658effabf524331fa6  ne_10m_land.shp
efc446b18c3496c88ccec8cfe937f1af3f3f8c2dd1b63d9722a153b0744f0b48  ne_10m_minor_islands.shp
```
