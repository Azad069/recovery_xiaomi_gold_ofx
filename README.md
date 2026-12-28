# OrangeFox Recovery Device Tree for Redmi Note 13 5G (gold)

Device tree for building OrangeFox Recovery for the Redmi Note 13 5G (`gold`),
MediaTek Dimensity 6080 (MT6833).

## Building

The GitHub Actions workflow in `.github/workflows/` builds this tree.
Open the **Actions** tab and run it manually.

## Flashing

Recovery lives in `vendor_boot` on this device. Back up your current
`vendor_boot.img` before flashing anything.

## Credits

- [namakunegro](mailto:namakunegro@proton.me): original device tree and most of the bring-up
- [linastorvaldz](mailto:creamylofly@gmail.com): boot control fixes, kernel module updates, Goodix touch support
- bintang_rakagooning: OrangeFox maintainer as listed in `fox_gold.mk`
- [Azad069](https://github.com/Azad069): GitHub Actions build and release workflow
- [OrangeFox Recovery Project](https://gitlab.com/OrangeFox)
- [TeamWin Recovery Project](https://github.com/TeamWin)
- The Android Open Source Project and LineageOS, for the code their file headers name

## License

Azad069's contributions are released under the
[GNU General Public License v3.0](LICENSE).

Work by other authors stays under their copyright and under the license named
in each file header (for example Apache-2.0). Prebuilt binaries, kernel modules
and firmware belong to their respective vendors and are not covered by the GPL.
