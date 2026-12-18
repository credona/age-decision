# Security policy

Report issues affecting image handling, inference metadata, public contracts, dependency security, authorization, logging, runtime configuration or release integrity.

## Reporting

Use a private GitHub security advisory in the affected component repository when available. For cross-component issues, use this repository's private reporting channel. Include the affected version, a minimal safe reproduction, impact and any suggested mitigation. Do not post real user images, credentials, private policy material or exploit details in public issues.

## Security and privacy requirements

Uploaded images must not be retained by Age Decision inference services or exposed through logs, errors or downstream responses. Public filters must exclude raw inference outputs, private calibration details, image data and internal exceptions. Privacy protection is not a runtime option. Deployers must also protect proxies, storage, logs and other operational systems; source-code safeguards alone do not establish production security.

Follow the [privacy requirements](docs/privacy.md) and the applicable component security guidance. Dependency scanning and artifact checks support review but do not establish that a release has no vulnerabilities. Security fixes are qualified in the owning repository; reported vulnerabilities and publication decisions remain separate from scientific benchmark certification.
