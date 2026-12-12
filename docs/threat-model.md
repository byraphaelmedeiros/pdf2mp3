# Security boundaries of pdf2mp3

The library and CLI run with the user's local permissions. Review changes to
the following boundaries against the [processing contracts](contracts.md).
Protect the source PDF, extracted text, existing output, provider credentials
and the identity of files users install from PyPI.

| Boundary | What a change must protect |
| --- | --- |
| PDF and CLI input → local processing | Treat document contents, paths and options as untrusted data. Preserve the source PDF and existing output across failures and interruptions. Honor explicit overwrite and collision checks. |
| Extracted text → speech provider | Edge, gTTS and OpenAI receive extracted text. Keep preflight local, preserve the user's choice of provider, and keep credentials and document text out of diagnostics. Use synthetic content and controlled provider responses in tests. |
| Provider audio → FFmpeg and output files | Treat returned media as untrusted input. Keep subprocess arguments separate, check outcomes, clean temporary files and verify successful output before replacement. |
| Proposed dependency or workflow → CI | A PR may change executable code, installation scripts and action references. Keep validation isolated from release credentials. Check action pins, dependency resolution and the permissions of each job. |
| CI artifacts → public distributions | Bind the wheel and sdist to the tested commit and retain the artifact ID and hashes. Verify the downloaded files before publishing those same bytes. Publication requires a maintainer-authorized tag and the protected PyPI environment. |

The filesystem contract assumes other processes do not maliciously switch
links during a conversion. Large documents may exhaust local resources. Offline
provider tests cover local behavior and cannot verify a remote service's
handling of the transmitted text. Review [provider requirements](support.md) when a
change adds a data destination. Review [release controls](releasing.md) when
a change affects artifact identity, workflow permissions or publisher identity.
For confidential findings use the [security policy](../SECURITY.md).
