# Stainless Steel Sanitary, Thread & Vacuum Flange Reference Tables

Open engineering dimension and compatibility reference tables (CSV + Markdown) for **SS304 (EN 1.4301)** and **SS316L (EN 1.4404)** sanitary fittings, pipe threads, sanitary unions, and vacuum flanges.

Maintained by the engineering documentation team at [Chelsey](https://chelseytr.com/en) (`Wenzhou Chengxi Trading Co., Ltd.`) for process, brewery, biopharma, semiconductor, and data center liquid cooling engineers.

> **Engineering Notice:** Nominal dimensions below are compiled for field identification and preliminary selection. Final mating compatibility, pressure/temperature ratings, and material certificates (such as EN 10204 3.1 MTC) must always be verified against project drawings and governing standards prior to fabrication or installation.

---

## Included Machine-Readable Datasets (`data/`)

| Dataset | Scope & Key Field Traps | Printable A4 PDF / Interactive Tool |
|---|---|---|
| [tri-clamp-ferrule-gasket-dimensions.csv](data/tri-clamp-ferrule-gasket-dimensions.csv) | 1/2" to 6" Tri-Clamp tube OD, ferrule OD, and standard gasket ID; flags the **25.2 mm (1/2" & 3/4")** and **50.5 mm (1" & 1.5")** shared-flange traps | [Tri-Clamp Size Guide](https://chelseytr.com/en/resources/blog/tri-clamp-size-guide) · [A4 PDF](https://chelseytr.com/downloads/specs/chelsey-tri-clamp-size-and-gasket-spec-sheet.pdf) |
| [bspp-bspt-npt-thread-comparison.csv](data/bspp-bspt-npt-thread-comparison.csv) | 1/8" to 2" BSPP (G, ISO 228-1), BSPT (R/Rc, ISO 7-1 / KS B 0222 MOD field PT cue), and NPT (ASME B1.20.1); flags the **1/2" & 3/4" 14 TPI 55° vs 60° non-interchangeable trap** | [Interactive Thread Lookup](https://chelseytr.com/en/resources/knowledge/bsp-npt-threads) · [A4 PDF](https://chelseytr.com/downloads/specs/chelsey-bspp-bspt-pt-vs-npt-thread-identification-spec-sheet.pdf) |
| [din-sms-rjt-bsm-idf-sanitary-unions.csv](data/din-sms-rjt-bsm-idf-sanitary-unions.csv) | Side-by-side comparison of DIN 11851, DIN 32676 (2025-09), DIN 11864-2, SMS 1145, RJT/BSM (BS 4825-5 Whitworth), Flat-Face CIP, and IDF (ISO 2853 ACME) | [DIN 11851 Reference](https://chelseytr.com/en/resources/knowledge/din-11851) · [SMS/RJT/IDF Reference](https://chelseytr.com/en/resources/knowledge/sms-idf-unions) · [A4 PDF](https://chelseytr.com/downloads/specs/chelsey-sms-1145-rjt-bs4825-idf-union-spec-sheet.pdf) |
| [kf-iso-cf-vacuum-flange-dimensions.csv](data/kf-iso-cf-vacuum-flange-dimensions.csv) | KF/NW (10–50, incl. shared 30.0 mm KF10/KF16 flange OD), ISO-K vs ISO-F (DN63–250), and CF ConFlat UHV flanges | [KF/ISO/CF Selection Guide](https://chelseytr.com/en/resources/blog/kf-iso-cf-vacuum-fittings-selection-guide) · [A4 PDF](https://chelseytr.com/downloads/specs/chelsey-kf-iso-cf-vacuum-flange-dimensions-spec-sheet.pdf) |

---

## Quick Engineering Guardrails (Shop-Floor Pitfalls)

1. **50.5 mm Tri-Clamp Flanges Are Shared by 1" and 1.5" Tubes:** The clamp fits both, but the gasket inner diameter differs (`~22.1 mm` vs `~34.8 mm`). Mixing them creates a CIP dead-leg step or flow obstruction.
2. **Never Mix 1/2" or 3/4" BSP and NPT Threads:** Both measure **14 TPI** and start ~3 turns by hand, but 55° rounded BSP and 60° flat NPT bind on the thread crests (triggering stainless galling) and leave a helical leak path at the roots.
3. **BSM / RJT (BS 4825-5) Use Whitworth Coarse Threads (Not ACME):** RJT uses a bull-nose liner with an O-ring; BSM uses a stepped liner with a stepped gasket; Flat-Face CIP is a distinct flat-seal geometry. SMS 1145 uses DIN 405 Rd round threads with a flat square-section seal.
4. **KF Vacuum Flanges (15° Bevel) Cannot Mate with Sanitary Tri-Clamp (20° Bevel):** Even where diameters look close, the bevel angle and sealing mechanism (centering ring + O-ring vs grooved ferrule + beaded gasket) are incompatible.
5. **Single-Pin Clamps vs Multi-Point Flanges:** Standard single-pin Tri-Clamp and KF clamps tighten from one wing nut opposite a hinge (align faces first, then tighten evenly). Alternating/cross-pattern tightening applies to double-pin/bolted heavy clamps, ISO-K multi-claw clamps, and ISO-F bolted flanges.

---

## Full Engineering Downloads & Product Catalogs

All 7 two-page printable A4 engineering spec sheets and 15 PDF product catalogs are freely accessible without login at:
- **English Hub:** https://chelseytr.com/en/resources/downloads
- **Korean Hub:** https://chelseytr.com/ko/resources/downloads
- **Japanese Hub:** https://chelseytr.com/ja/resources/downloads
- **German Hub:** https://chelseytr.com/de/resources/downloads

## License

Reference tables are released under CC BY 4.0 (attribution to `chelseytr.com`).
