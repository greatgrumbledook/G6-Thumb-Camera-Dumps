# G6 Thumb Camera · Original SPI dumps

Two unmodified reads from a single G6 Thumb Camera, acquired on 15 December 2026. Both files are byte-for-byte identical. Their separate filenames preserve the acquisition record.

| Read | Size | File |
|---|---:|---|
| 1 | 1,048,576 bytes | [G6_dump1.bin](firmware/E08-5295G/G6_dump1.bin) |
| 2 | 1,048,576 bytes | [G6_dump2.bin](firmware/E08-5295G/G6_dump2.bin) |

## SHA-256

Both files have the same digest.

```
f37910b7a6393680be7b0a04de23f1a62edfd1213db9ae9da6c555647f8cd118
```

## Sample identification

| Field | Observed value |
|---|---|
| Camera | G6 Thumb Camera |
| Processor marking | JT5295 |
| Firmware identifiers | E08-5295G · 260513 V1.1 |
| Flash | Zbit ZB25D80B · SOP-8 · 8 Mbit |
| JEDEC / REMS | 5E 32 14 / 5E 13 |
| Acquisition | WCH CH347T · 468.75 kHz · modified flashrom 1.6.0 · Ubuntu |

These files contain the complete main flash array of the sampled unit. A matching model name or version string does not establish compatibility. Restoration has not been tested. Neither file is a validated update package.

This independent archive is limited to original G6 dumps and identification data. Firmware rights remain with their respective owners.
