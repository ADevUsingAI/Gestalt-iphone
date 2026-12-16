# Implementation and verification status

Last checked: 2026-12-16

## Implemented

- Windows desktop GUI for editing local XML and Binary plist files.
- Typed editing for String, Integer, Real, Boolean, Data, Date and UID.
- Dictionary and array tree navigation and mutation.
- Search, before/after diff, backup, and verified atomic file replacement.
- Read-only USB device metadata query.
- Automated plist service tests and a Windows PyInstaller build workflow.

## Verification

- Local test run: `python -m pytest -q` — 7 passed, 2 subtests passed.
- Python compile check: passed.
- Windows executable build: not yet run on a Windows runner. The repository workflow now performs this build and uploads the EXE as an Actions artifact.
- iPhone hardware verification: not performed.

## Explicitly not implemented

Writing to the protected MobileGestalt store on an iPhone is not implemented. This is not a missing button or a disabled feature that can be enabled by changing a setting. The available public reports for iOS 27.3 include access-denied reports, and no stable, independently verified compatible route is established here. This project will not ship an unverified bypass or claim a device write succeeded without reading the value back from the device.

## Release acceptance criteria

A Windows release is considered build-verified only after the Windows Actions workflow completes successfully and the artifact is inspected. A device-write feature must remain out of scope until a supported, version-compatible mechanism can be independently verified, including a safe backup and read-back check.
