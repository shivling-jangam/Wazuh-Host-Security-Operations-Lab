# File Integrity Monitoring (FIM) Investigation Report

## 1. Objective
Verify whether a file modification can be identified through SHA-256 hash comparison.

## 2. Test Environment
- Device: macOS on Apple M3
- Tool: macOS shasum utility
- Test file: monitored_file.txt
- Test type: Manual integrity verification

## 3. Investigation Evidence

### Original File
Original SHA-256:
00d451533f1991d5b4db4176d5620720e42c9e037749eb028318f8b172c83085

### Modified File
Modified SHA-256:
97ba687f2970defad7f9d2a5a47c5a041459ec69b763a28f68e9038d41d11f5e

## 4. Observation
The SHA-256 hash changed after the file contents were modified.

## 5. Analyst Conclusion
The hash comparison confirms that the file contents changed between the two measurements.

A production FIM solution such as Wazuh can monitor configured files and generate alerts when monitored file attributes or contents change.

## 6. Limitations
This was a manual SHA-256 experiment. No native Wazuh alert was generated, and no Wazuh agent was running on this Mac.

## 7. Evidence
See evidence/fim/fim-results.txt.
