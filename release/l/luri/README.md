# Luri Keyboard

A Keyman keyboard for Southern Luri (ISO 639-3: `luz`, BCP 47: `luz-Latn`).

Supports desktop (Windows, macOS, Linux) and mobile (Android, iOS) platforms.

## Layout

- **Desktop**: Standard QWERTY + RALT combinations for Luri-specific characters. `RALT+E` produces `ė`; `RALT+Shift+E` produces `Ė`.
- **Touch**: Mobile character row includes `â`, `ä`, `ė`, `ž`, `š`, `đ`, `ǧ`, `ṅ`, `ü`, and `ö`.
- **Mobile lowercase third row**: `Shift  z  x  c  v  b  n  m  ,`
- **Mobile Caps/Shift third row**: `Shift  Z  X  C  V  B  N  M  "`
- **Bottom row**: The Backspace key has the same width as Shift, the point key keeps its fixed width, and the Space key is slightly wider.

## Building

```sh
kmc build luri.kpj
```

Output is written to the `build/` directory.

## License

MIT
