# Sonoff MINIR4 IoT Security Assessment & VAPT Portfolio

A research-led portfolio project exploring the security assessment of the ESP32-based Sonoff MINIR4 smart switch. This repository includes two browser-based educational tools: a 27-case VAPT launcher and a phased IoT VAPT simulator.

> **Important:** The included web tools are educational interfaces. Their presence does not establish that every displayed test was executed against a physical device, that a vulnerability was independently reproduced, or that a generated command is safe to run in every environment. Treat research claims as provisional until supported by dated evidence, device/firmware details, reproducible steps, and validated CVSS vectors.

## Project overview

The accompanying research materials describe an assessment organized around four broad areas:

- Network and wireless exposure
- Communication protocols, including MQTT, HTTP and WebSocket
- Firmware and physical/debug interfaces
- Mobile application, local API and cloud-facing interfaces

The research document describes a PTES-aligned workflow, OWASP IoT Top 10 mapping, and CVSS v3.1 risk assessment. The web tools provide a way to explore the test-plan concepts and phases.

## Included applications

| Application | Description | Launch |
|---|---|---|
| VAPT Launcher | Browse/filter the test-case interface and review its command-generation workflow. | [Open VAPT Launcher]([demos/27-cases.html](https://6c98f5cd-8902-47d1-9d00-5f90a497e49b--4173.northcentralus.adcproxy.io/)) |
| IoT VAPT Simulator | Explore the phased educational VAPT simulation. | [Open Simulator](demos/iot-vapt-simulator.html) |

## Run locally

No build step is required. Clone or download this repository, then open `index.html` in a modern browser. You can also serve the folder with a local static web server:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. After deployment, open the published Pages URL. The landing page links to both applications.

## Suggested research evidence package

Before publishing a final research-results release, add a sanitized and reviewed evidence set, for example:

- Device model, hardware revision and firmware version
- Lab topology and authorization/scope statement
- Test-case ID, date, tester, prerequisites and exact outcome
- Redacted screenshots, packet captures and logs
- Reproduction steps and remediation validation
- CVSS v3.1 vector strings and OWASP mapping rationale

Do not upload credentials, bearer tokens, private keys, personal data, unredacted packet captures, or firmware you do not have permission to redistribute.

## Responsible-use notice

Use these materials only for learning and security testing on devices, accounts, networks and applications that you own or are explicitly authorized to assess. Do not use generated commands against third-party systems. Review every command and target value before execution. The project authors and maintainers are not responsible for unauthorized use or damage resulting from misuse.

## Limitations and publication status

This repository currently publishes the two HTML applications and project documentation. The original editable report, slide decks and roadmap spreadsheet have **not** been copied into the public repository because they require a final privacy, source-attribution, evidence and consistency review. In particular, reconcile the test-case layer counts and severity totals across the launcher, report and presentations before publishing definitive metrics.

## Acknowledgements

Research topic: *Security Assessment of ESP32-Based IoT Devices: A VAPT Study on the Sonoff MINIR4 Smart Switch.*

Academic context: MSc Cyber Security, Lok Jagruti Kendra University. Verify institutional naming and obtain any required approval before using university branding or implying institutional endorsement.

## License

The standalone project code is provided under the MIT License in `LICENSE`. Third-party trademarks, product names, external libraries, research sources and any material added later remain subject to their respective owners' terms. The MIT license does not grant rights to redistribute third-party content.

## Author

[Author](https://github.com/zakariyamalek)
