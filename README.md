# APDU-Level Evaluation of Transaction Flow

## Overview

This repository contains the supplementary appendix accompanying the research paper:

**"Securing EFTPOS Transactions: A Hybrid Middleware Defence"**

The appendix provides detailed Application Protocol Data Unit (APDU) command and response sequences captured during controlled laboratory experiments. These traces support the experimental evaluation presented in the paper and illustrate the differences between a vulnerable EMV transaction flow and a protected transaction flow using the proposed hybrid mitigation framework.

---

## Appendix Contents

The supplementary appendix presents a side-by-side analysis of two experimental phases:

### Phase 1 – Vulnerable Flow

This section documents APDU exchanges captured during a successful Man-in-the-Middle (MITM) attack simulation.

The captured transaction flow includes:

* SELECT AID
* GET PROCESSING OPTIONS (GPO)
* READ RECORD
* VERIFY PIN
* GENERATE APPLICATION CRYPTOGRAM (GENERATE AC)

The traces demonstrate how sensitive cardholder information can be exposed during an unprotected transaction, including:

* Primary Account Number (PAN)
* Expiry Date
* PIN Verification Data
* Transaction Information

The transaction completes successfully despite interception.

---

### Phase 2 – Mitigated Flow

This section presents APDU exchanges generated when the proposed hybrid mitigation framework is enabled.

The framework incorporates:

* Dynamic HMAC-SHA256 token generation
* Token chaining between APDU commands
* Timestamp validation
* Relay/timing attack detection
* Stateful card locking

The protected flow allows transaction initialization but detects abnormal behaviour during the GET PROCESSING OPTIONS (GPO) stage and transitions the card into a secure locked state.

Subsequent commands are rejected, preventing disclosure of sensitive information.

---

## Key Findings

### Unprotected Flow (Phase 1)

* Transaction completes successfully.
* APDU communications can be intercepted.
* Sensitive cardholder data is exposed.
* MITM attacker gains visibility of transaction contents.

### Protected Flow (Phase 2)

* Relay/tampering activity is detected.
* Card enters a protected locked state.
* Subsequent APDU commands are rejected.
* No sensitive cardholder data is disclosed after detection.

---

## Data Notice

All APDU traces, card numbers, expiry dates, PIN blocks, and transaction data included in this appendix are synthetic and were generated solely for research and educational purposes.

No real payment cards, financial accounts, or personally identifiable information are contained within this repository.

---

## Related Research

This appendix supports the findings presented in:

**Diya and Madhavi Gupta**

*Securing EFTPOS Transactions: A Hybrid Middleware Defence*

Deakin University, Melbourne, Australia

---

## License

This material is provided for academic, educational, and research purposes only.

Unauthorized use against real-world payment systems is strictly discouraged.
