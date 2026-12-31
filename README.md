<p align="center"><img src="https://moby1971.github.io/MRI-apps/images/banner.png?v=9" alt="MRI apps: Retrospective, P2ROUD, MAPapp, DSCmapp, SHIMapp and DATAapp" width="100%"></p>

Stand-alone applications with a graphical user interface for the reconstruction and analysis of
preclinical MRI data, in particular data acquired with MR Solutions systems.
Gustav Strijkers, Amsterdam UMC, Biomedical Engineering and Physics.

Each app installs with everything it needs: nothing else has to be installed.
These are beta versions.

## Downloads

| App | What it does | macOS (Apple silicon) | Windows (64-bit) | Updated | Manual |
|:---:|---|---|---|:---:|---|
| <img src="https://moby1971.github.io/MRI-apps/images/icons/retrospective.png?v=2" width="40" height="40" alt=""><br>**Retrospective** | Reconstruction of self-gated cardiac and respiratory CINE MRI, with automatic LV segmentation | [1.0.1 (437 MB)](https://github.com/Moby1971/MRI-apps/releases/download/retrospective-v1.0.1/Retrospective-1.0.1-macOS-arm64.dmg) | [1.0.1 (361 MB)](https://github.com/Moby1971/MRI-apps/releases/download/retrospective-v1.0.1/Retrospective-1.0.1-setup.exe) | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/manuals/retrospective-manual.pdf) |
| <img src="https://moby1971.github.io/MRI-apps/images/icons/p2roud.png?v=2" width="40" height="40" alt=""><br>**P2ROUD** | Reconstruction of (undersampled) Cartesian, radial, UTE, ZTE and EPI data | [1.0.4 (141 MB)](https://github.com/Moby1971/MRI-apps/releases/download/p2roud-v1.0.4/P2ROUD-1.0.4-macOS-arm64.dmg) | [1.0.4 (114 MB)](https://github.com/Moby1971/MRI-apps/releases/download/p2roud-v1.0.4/P2ROUD-1.0.4-setup.exe) | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/manuals/p2roud-manual.pdf) |
| | TRAJapp: k-space trajectories (phase-encoding LUTs) for P2ROUD's undersampled scans | [0.4.2 (74 MB)](https://github.com/Moby1971/MRI-apps/releases/download/trajapp-v0.4.2/TRAJapp-0.4.2-macOS-arm64.dmg) | [0.4.2 (67 MB)](https://github.com/Moby1971/MRI-apps/releases/download/trajapp-v0.4.2/TRAJapp-0.4.2-setup.exe) | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/manuals/trajapp-manual.pdf) |
| <img src="https://moby1971.github.io/MRI-apps/images/icons/mapapp.png" width="40" height="40" alt=""><br>**MAPapp** | T₁, T₂ and T₂* mapping, MT, CEST, diffusion (ADC, IVIM), Dixon fat fraction, QSM and ORACLE | [0.6.4 (174 MB)](https://github.com/Moby1971/MRI-apps/releases/download/mapapp-v0.6.4/MAPapp-0.6.4-macOS-arm64.dmg) | [0.6.4 (126 MB)](https://github.com/Moby1971/MRI-apps/releases/download/mapapp-v0.6.4/MAPapp-0.6.4-setup.exe) | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/manuals/mapapp-manual.pdf) |
| <img src="https://moby1971.github.io/MRI-apps/images/icons/dscmapp.png" width="40" height="40" alt=""><br>**DSCmapp** | Hemodynamic and vascular maps of the brain from dynamic susceptibility contrast (DSC) MRI | [0.4.6 (98 MB)](https://github.com/Moby1971/MRI-apps/releases/download/dscmapp-v0.4.6/DSCmapp-0.4.6-macOS-arm64.dmg) | [0.4.6 (75 MB)](https://github.com/Moby1971/MRI-apps/releases/download/dscmapp-v0.4.6/DSCmapp-0.4.6-setup.exe) | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/manuals/dscmapp-manual.pdf) |
| <img src="https://moby1971.github.io/MRI-apps/images/icons/shimapp.png" width="40" height="40" alt=""><br>**SHIMapp** | Image-based B₀ shimming | [0.7.6 (126 MB)](https://github.com/Moby1971/MRI-apps/releases/download/shimapp-v0.7.6/SHIMapp-0.7.6-macOS-arm64.dmg) | [0.7.6 (103 MB)](https://github.com/Moby1971/MRI-apps/releases/download/shimapp-v0.7.6/SHIMapp-0.7.6-setup.exe) | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/manuals/shimapp-manual.pdf) |
| <img src="https://moby1971.github.io/MRI-apps/images/icons/dataapp.png" width="40" height="40" alt=""><br>**DATAapp** | Searchable database of the scans in the MRD and Data folders and your own folders, with a quick image viewer | [0.5.9 (84 MB)](https://github.com/Moby1971/MRI-apps/releases/download/dataapp-v0.5.9/DATAapp-0.5.9-macOS-arm64.dmg) | [0.5.9 (77 MB)](https://github.com/Moby1971/MRI-apps/releases/download/dataapp-v0.5.9/DATAapp-0.5.9-setup.exe) | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/manuals/dataapp-manual.pdf) |

## Installing on macOS

Requirements: a Mac with Apple silicon (M1 or later) and macOS 26 or later.

1. Open the downloaded `.dmg` and drag the app onto the Applications folder.
2. Open it from Applications. The apps are not signed with an Apple Developer ID, so the first
   time macOS refuses a downloaded app ("Apple could not verify ..."). Click **Done**, open
   **System Settings > Privacy & Security**, scroll down to the line saying the app was blocked,
   click **Open Anyway** and confirm. From then on it opens as any other app.

   Or, instead, once in Terminal (with the app's name):

   ```
   xattr -dr com.apple.quarantine /Applications/MAPapp.app
   ```

"Read me first.txt" inside each disk image has the details for that app, such as the optional
BART toolbox.

## Installing on Windows

Requirements: a PC with 64-bit Windows 10 or 11.

1. Run the downloaded installer. The installers are not signed, so Windows may stop it the first
   time ("Windows protected your PC"): click **More info** and then **Run anyway**.
2. The app installs for your own account, without administrator rights, with a Start menu entry, an
   optional desktop shortcut and an uninstaller. Nothing else has to be installed.

The manuals have the details for each app, such as the optional BART toolbox, which on Windows runs
inside the Windows Subsystem for Linux (WSL).

## MRI sequences

Pulse sequences for MR Solutions preclinical systems (EVO console, Preclinical Scan), developed in
our lab from the MR Solutions sequences. They are not posted here: MR Solutions users can obtain
them by email from Gustav Strijkers (g.j.strijkers@amsterdamumc.nl). Each package holds the
sequence, its parameter template, installation instructions and a user guide. The user guides in the table
show what each sequence does and how it is set up.

| Sequence | Version | What it does | Apps | Updated | User guide |
|---|:---:|---|---|:---:|---|
| **aumc_flash** (radial FLASH) | 014 | RF-spoiled FLASH with golden-angle radial (2D) and stack of stars (3D), short-TE center-out spokes and slice-interleaved multislice for navigator cine; measures its own readout gradient at the start of each radial scan; an inversion-recovery mode for radial T₁ maps, with or without cardiac sorting | P2ROUD, Retrospective, MAPapp | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_flash-user-guide.pdf) |
| **aumc_mp2rage** (MP2RAGE) | 001 | T₁ maps and T₁-weighted images without coil shading, from two gradient echo images after every inversion; 3D and multi-slice 2D, optional undersampling with sampling tables, optional navigator | MAPapp, P2ROUD, Retrospective, TRAJapp | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_mp2rage-user-guide.pdf) |
| **aumc_mrf3d** (3D fingerprinting) | 002 | T₁, T₂ and flip-angle (B₁) maps from one 3D scan, by a repeated series of different preparations (MR fingerprinting); sampling tables for scans of 8.5 to 25 minutes; tested on a phantom only | MAPapp | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_mrf3d-user-guide.pdf) |
| **aumc_ute3d** (3D UTE) | 004 | RF-spoiled 3D ultrashort echo time imaging, with its own readout gradient calibration in the scan; also fast scans for self-gated heart movies | P2ROUD, Retrospective, TRAJapp | 30 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_ute-user-guide.pdf) |
| **aumc_zte** (ZTE) | 005 | Zero echo time 3D radial imaging, flip angle from the session's RF calibration, optional T₂ preparation, optional WASPI spokes that fill the k-space center for a more uniform image, and a fast mode for time series (fMRI) | P2ROUD, Retrospective, TRAJapp | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_zte-user-guide.pdf) |
| **aumc_epi3d** (diffusion EPI) | 002 | Diffusion-weighted EPI with all volumes read at the spin echo; existing EPI protocols apply unchanged | P2ROUD, MAPapp | 30 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_epi3d-user-guide.pdf) |
| **aumc_fse3d** (3D FSE VFA) | 006 | 3D fast spin echo with variable refocusing flip angles, calculated at the start of the scan so that a long echo train keeps a high signal; optional acceleration up to 4 times, reconstructed with compressed sensing in P2ROUD; the scan reports its real echo time and its T₂-equivalent echo time | P2ROUD, DATAapp | 30 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_fse3d-user-guide.pdf) |
| **aumc_flow4d** (phase-contrast flow) | 003 | Velocity-encoded (phase-contrast) gradient echo with a navigator, 2D and 3D, for retrospectively gated flow cines | Retrospective | 30 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_flow4d-user-guide.pdf) |
| **aumc_afi** (B₁ map) | 003 | B₁ (flip-angle) map by actual flip-angle imaging (AFI), for MAPapp's flip-angle correction | MAPapp | 31 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_afi-user-guide.pdf) |
| **aumc_girf** (gradient response) | 006 | Measures how the gradient system follows its commands, once per RF coil on a phantom. P2ROUD turns the scan into a GIRF calibration file, which P2ROUD, Retrospective and MAPapp can use to correct 3D UTE, 2D radial FLASH and EPI readouts. | P2ROUD, Retrospective, MAPapp | 30 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_girf-user-guide.pdf) |
| **aumc_eddy** (eddy currents) | 002 | Measures the eddy currents a test gradient leaves on every axis (self and cross terms) and the B₀ shift, from a few milliseconds to about 1 s after it; a Python script in the package turns a scan into a short report with plots | None (own report script) | 30 Dec 2026 | [PDF](https://moby1971.github.io/MRI-apps/sequences/aumc_eddy-user-guide.pdf) |

## Contact

Gustav Strijkers, Amsterdam UMC, g.j.strijkers@amsterdamumc.nl

## License

The apps are free for noncommercial use under the
[PolyForm Noncommercial License 1.0.0](https://github.com/Moby1971/MRI-apps/blob/main/LICENSE.md),
for example research and teaching at universities, research institutes and hospitals. Parts made
by others keep their own licenses.

The apps are not for clinical use. They have been tested with mouse data acquired with an MR
Solutions preclinical 7.0T system, but this does not warrant that they meet your requirements or
work without error. If you use the apps in a publication, please cite them as the manuals describe.
