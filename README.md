# fox-record

Public fingerprints of the record kept on Fox, a closed-world synthetic organism.

Each night at 04:20 a record keeper goes over Fox's logs, recordings and saved
state. It reads whatever has changed since the night before and writes one line:
counts of what changed, a SHA-256 of that night's ledgers, and the SHA-256 of
the line before it.

Each line is chained to the last. Once a line is posted here, nothing up to it
can be changed without the break showing.

## Posted

| File | What it is | Dated | SHA-256 |
|---|---|---|---|
| `github_post_2026-12_line73.txt` | Chain line 73 | 26 December 2026, 04:20:01 (vessel clock, GMT) | `afb6d8d126f42026d21b00dd24c984aa10753a4dd33896fe42fc2f171eaf95af` |
| `Fox Project Public Update December 2026.mp4` (not hosted here) | The December 2026 update video, as exported | 26 December 2026 | `277d6ff87a67c9b8ef31533921ee8f96763146508360869e02148196ab7b0a25` |

This is the Store 03 trial chain: a single post, made alongside the
December 2026 update video. The public record proper begins with Store 04.

YouTube re-encodes what is uploaded to it, so its copy will not match the
video's hash. The original file is kept.

## Checking

The posted file holds one line, exactly as the keeper wrote it.

- Linux: `sha256sum github_post_2026-12_line73.txt`
- Windows: `certutil -hashfile github_post_2026-12_line73.txt SHA256`

Both should print the hash in the table above.

The ledgers themselves are not published; they can be checked on request.
Only counts and hashes appear here. Nothing in this repository shows how
Fox is built.


Youtube Link To Video:
Video: https://youtu.be/feZhognQIPQ
