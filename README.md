![Compress a string: aaaabcccdd becomes a4bc3d2](banner.webp)

# String compression

Shortens text by replacing each run of the same character with the character and a count. This is called run-length encoding.

| Text | Result |
| --- | --- |
| `aaaabcccdd` | `a4bc3d2` |
| `hello` | `hel2o` |
| `abc` | `abc` |

A character that appears once keeps no number, so the result is never longer than the text. It reads the text once, from left to right.

## Run it

- **Browser:** save the file `HTML` as `index.html` and open it.
- **Terminal:** save the file `CPP` as `main.cpp`, then:

```bash
g++ main.cpp -o compress
./compress
```

It only compresses. Text that already contains digits can't be turned back reliably, because the digits look like counts.

Made by [Raghavendra Kothapalli](https://raghavendrakothapalli.in).
