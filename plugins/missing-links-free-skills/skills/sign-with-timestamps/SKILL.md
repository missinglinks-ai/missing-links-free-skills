---
name: sign-with-timestamps
description: "Use when you want an existing NDA or contract signed with your own proof of exactly what was signed and when, without paying a signing vendor. Fingerprints the PDF with SHA-256, gets free RFC 3161 timestamps and checks they catch tampering. Needs a terminal or Claude Code. Not legal advice, not for drafting the document, and not for documents that legally need a qualified e-signature."
---

# Sign with your own proof

A file fingerprint plus two free public timestamps prove this exact file existed at that time. The other side's signed copy or written agreement is what makes it signed. Anyone can check it later with free tools.

## When to use
- NDAs, simple agreements, approvals you want proof of.
- You want a record that does not depend on a vendor staying in business.

## Not for
- Documents your jurisdiction or counterparty requires a qualified e-signature for. Ask first.
- Legal advice.

## What you need
- A terminal (Mac or Linux has it; Windows use WSL) or Claude Code. In a normal chat Claude writes the exact commands for you to run. See [references/connectors.md](references/connectors.md).

## Steps
1. **Check the gate.** Ask whether this document type needs a qualified e-signature where you are, and whether you have a terminal. If either fails, stop and say so.
2. **Freeze the PDF.** Do not change it after this step.
3. **Fingerprint it.** Keep the hash.
4. **Request two timestamps** from independent RFC 3161 services (for example FreeTSA and DigiCert).
5. **Send it** by email and ask the other side to sign and return, or reply "I agree and sign". Timestamp their returned file the same way.
6. **Check every stamp** against the file.
7. **Prove it catches tampering.** Make a copy with one extra character (`cp contract.pdf t.pdf; echo x >> t.pdf`) and verify the copy. It must fail.
8. **Keep one folder** with the PDF, hashes, stamps and emails.

```bash
shasum -a 256 contract.pdf
openssl ts -query -data contract.pdf -sha256 -cert -out contract.tsq
curl -s -H "Content-Type: application/timestamp-query" --data-binary @contract.tsq https://freetsa.org/tsr -o freetsa.tsr
curl -s -H "Content-Type: application/timestamp-query" --data-binary @contract.tsq http://timestamp.digicert.com -o digicert.tsr
curl -sO https://freetsa.org/files/cacert.pem; curl -sO https://freetsa.org/files/tsa.crt
openssl ts -verify -in freetsa.tsr -data contract.pdf -CAfile cacert.pem -untrusted tsa.crt
```

Exact service URLs and certificate downloads are in [references/services.md](references/services.md).

## Examples
**Input:** "Help me get this NDA signed with proof, no DocuSign."
**Output:** The commands for this file, the email text to send, and a checklist of what to keep.

**Input:** "Verify this contract against the stamps from March."
**Output:** "Both stamps verify. The file hash matches. Stamped 14 Mar 09:02 UTC." Or "FAIL: the file changed after stamping."

See [references/worked-example.md](references/worked-example.md).

## Testing
Run `evals/evals.json`. Pass when the plan includes the tamper test and never claims legal validity.
