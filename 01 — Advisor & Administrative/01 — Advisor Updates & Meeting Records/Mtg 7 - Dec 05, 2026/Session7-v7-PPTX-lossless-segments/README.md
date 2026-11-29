# Session 7 — December 5, 2026 — Advisor Update v7

This directory stores a **lossless** representation of the original PowerPoint from the Google Praxis Meeting 7 folder. It is divided into 29 Base64 text segments because the connected uploader could not transfer the 33.9 MB binary in one request. This follows the existing GitHub Praxis mirror convention for large PPTX files.

Original filename: `GWU Dr Hao - Session 7 - Dec 05, 2026 - v7 Advisor Update.pptx`
Original size: **33,909,941 bytes**
SHA-256: `bc011d9ccc8b3ecb847c53af93cf5034ee7d78ef44ab930e00ec0cdd08f2ea00`
Source: Google Drive Meeting 7 / file ID `1qTeAqXt9Yh4m4yCjncnvhnNuelPjznzV`

## Restore original PowerPoint

From this directory after cloning/downloading the repository, run:

```python
from pathlib import Path
import base64, hashlib
parts = sorted(Path('.').glob('s7_v7.pptx.part*.b64'))
assert len(parts) == 29, f'Expected 29 parts, got {len(parts)}'
b64 = ''.join(p.read_text(encoding='ascii') for p in parts)
raw = base64.b64decode(b64, validate=True)
assert len(raw) == 33909941
assert hashlib.sha256(raw).hexdigest() == 'bc011d9ccc8b3ecb847c53af93cf5034ee7d78ef44ab930e00ec0cdd08f2ea00'
Path('GWU Dr Hao - Session 7 - Dec 05, 2026 - v7 Advisor Update.pptx').write_bytes(raw)
print('Restored and checksum verified')
```

**Status:** Mirror of the document bytes; no presentation content modified. Existing Meeting 7 documents and historical Git records remain preserved.
