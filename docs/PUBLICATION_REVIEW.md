# Public release review checklist

This first public package deliberately includes the two HTML applications and a neutral portfolio site, not the original DOCX/PPTX/XLSX research artifacts.

## Items to resolve before publishing research results

1. **Test-case layer totals:** the launcher displays Network 7, Protocol 6, Firmware 8, Web/API 6 (27 total). One presentation describes Application/API as 7, which makes the four listed layer counts total 28. Confirm the canonical test-case register and update every artifact.
2. **Severity totals:** the launcher UI displays Critical 8, High 7, Medium 9, Low 3. The detailed presentation's consolidated summary states Critical 2, High 15, Medium 8, Low 2. These are materially different distributions. Reconcile against individual finding records and evidence before publishing a severity chart or headline claim.
3. **CVE-2025-27840 validation:** separate background vulnerability research, theoretical applicability, attempted validation, and a confirmed device-specific reproduction. Do not claim production-device exploitability unless the test evidence, hardware/firmware version, exact method, result and authorization are documented and independently reviewed.
4. **Evidence traceability:** for each finding, include test ID, date, device and firmware revision, environment, expected result, observed result, redacted evidence, reproduction notes, remediation and retest status.
5. **Personal information:** the source presentation contains a student email address. Remove email addresses, student identifiers, signatures, private contact details and any personal account data from public PDFs and screenshots.
6. **Secrets and device identifiers:** remove API tokens, passwords, Wi-Fi credentials, private keys, personal email addresses, serial numbers, MAC addresses, device IDs, public IPs and unredacted packet captures.
7. **Third-party content:** verify permission and attribution for diagrams, screenshots, icons, fonts, libraries, product imagery and quoted research. The MIT license in this repository applies only to the standalone project code, not third-party assets or research content.
8. **Institutional branding:** verify the official university name and obtain approval before using logos or suggesting institutional endorsement.

## Before making the repository public

- Review both HTML files for hardcoded secrets and personal identifiers.
- Open both apps locally and test all controls in a current browser.
- Inspect generated commands and ensure examples cannot accidentally target an unintended network.
- Confirm that the project description accurately distinguishes the interactive simulator from real device testing.
- Add a dated changelog and version tag for each reviewed release.
