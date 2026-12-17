# Privacy and file safety

Modelarium is designed as a local-first catalogue. The existing folder structure and source files are the source of truth.

## Model files

The catalogue reads the library you select. Modelarium does not intentionally rename, move, overwrite, extract into or delete source model files as part of scanning, browsing or Print Analysis. It does not upload your STL, 3MF, ZIP or image files as part of those workflows.

## Catalogue information

Catalogue metadata and generated previews are processed locally. No Modelarium account or cloud database is required for the catalogue workflow. Browser settings and access permissions are managed by your browser. Persistent catalogue and thumbnail caching are not implemented in v0.4.4.

## Print Analysis

The Windows Desktop edition can run a locally installed PrusaSlicer executable with a user-selected profile. Analysis generates temporary files outside the source library. These are intended to be removed following analysis; interruption or cleanup errors may leave temporary files behind. Original model files are not modified by the analysis workflow.

## Website and distribution

Opening the hosted web application or downloading a release involves normal internet requests. Desktop setup may obtain the WebView2 Runtime from Microsoft if needed. Website hosting, GitHub and Printables have their own privacy policies and may log ordinary requests. This is distinct from uploading your selected model library. Links to external services and any information you voluntarily submit to them are subject to their respective policies.

## Support

GitHub Issues are public. Do not post private model files, credentials, personal paths or confidential designs. Redact screenshots and diagnostic messages before sharing.
