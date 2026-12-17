# User guide

## Choose your edition

The Windows Desktop edition provides the full Modelarium experience. The Web edition runs in a supported desktop browser and provides the core catalogue without installing Modelarium. Print Analysis and Windows Explorer integration are desktop features.

## Windows installation

The [public v0.4.4 Windows distribution](https://github.com/BruceVFS/Modelarium/releases/download/v0.4.4/Modelarium-v0.4.4-Windows-x64.zip) is available now.

1. Open the [Releases page](https://github.com/BruceVFS/Modelarium/releases).
2. Read the release notes and download the Windows x64 distribution for the chosen release. If it is supplied as a ZIP, extract it and retain the accompanying licence and notice files.
3. Run the installer and follow its instructions. The v0.4.4 installer is unsigned and Windows may warn about an unknown publisher. Verify the official download origin and the published SHA-256 checksum; a matching hash checks integrity, not publisher identity. Do not disable security protection. Windows may need to obtain Microsoft Edge WebView2 during setup.
4. Open Modelarium.

## Web edition

1. Open [Modelarium Web](https://www.faceless.co.za/modelarium/) in desktop Chrome or Edge.
2. Select a local library folder and grant access when requested.
3. If the browser does not support the required folder access, use a supported browser or the Desktop edition.

## Build your catalogue

Select the root of your existing collection. Modelarium scans the hierarchy for supported files and creates a visual catalogue. Initial scanning and preview generation may take longer for large collections. Start with a smaller folder to get familiar with the workflow.

Supported file types include STL, 3MF, ZIP, JPG/JPEG, PNG and WEBP. ZIP packages are listed as associated files; their contents are not inspected in this version. Not every supported model is guaranteed to provide a usable preview.

## Browse and rediscover

- Use the gallery to recognise models visually.
- Navigate the existing folder hierarchy to narrow the collection.
- Search by model, folder or file name and use file-type filters where available.
- Select a model to view associated files. Open or expand a supported model to inspect its geometry in the interactive preview.
- Use duplicate detection as an aid to review your collection. Do not interpret a match as an instruction to delete anything.

## Refresh and local storage

Re-scan or refresh the selected library when its contents change. Browser permissions can need to be granted again, particularly after closing the browser or clearing site data. Persistent catalogue and thumbnail caching are not implemented in v0.4.4. Expect to rescan in a new session.

## Print Analysis (optional)

Available in the Windows Desktop edition. See [Print Analysis setup and interpretation](PRINT-ANALYSIS.md).

## Troubleshooting

- **Cannot select a folder:** check browser support, folder permissions and whether the folder is available.
- **Preview unavailable:** the file may be unsupported, damaged or too complex; try another known-good model.
- **Slow scan or preview:** allow processing to complete, or test a smaller folder.
- **Missing files:** verify the source folder is still available and refresh the library.
- **Print Analysis fails:** check the PrusaSlicer executable, exported profile, bed size and geometry. See the dedicated guide.

Report reproducible problems through [GitHub Issues](https://github.com/BruceVFS/Modelarium/issues). Include your Modelarium version, edition, operating system/browser, steps to reproduce and an appropriately redacted error message.
