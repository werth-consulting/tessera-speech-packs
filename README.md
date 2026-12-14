# Tessera Keyboard speech packs

Speech packs for **Tessera Keyboard**'s on-phone speak to type. The keyboard has no internet permission, so it can't download anything by itself. You download a pack here in your browser, then add it in the keyboard: **Settings → Speech engine → Add a speech pack**, and pick the file.

Everything runs on your phone. Nothing you say leaves it.

## Which pack?

Most people need only the **small pack**.

| Pack | File | Size | What it is for |
|---|---|---|---|
| **Small (start here)** | `TesseraSpeechPack-en-4-small.zip` | 137 MB | English. Live words and the tidy, in one download. Works by itself. |
| Big | `TesseraSpeechPack-en-3-tidy.zip` | 661 MB | English. The most exact tidy. Needs a phone with lots of memory. Add pack 1 too. |
| Pack 1 | `TesseraSpeechPack-en-1.zip` | 52 MB | English. Fast live words, punctuation, voice detector. |
| Pack 2 | `TesseraSpeechPack-en-2-second-pass.zip` | 132 MB | English. An older second pass. Most people can skip it. |

Download them from the [latest release](../../releases/latest).

## Check the file (optional)

The keyboard checks a pack when you add it. To check it yourself, compare the file's SHA-256 with this list:

```
addf44b8b3c6223ccbf40ed02bd136c777037468a974b94b7da58612fb2bfd80  TesseraSpeechPack-en-4-small.zip
975529803e39e8204412a6740e765d9a904e01a196c5b0e2ed0dc4f2f6006ea0  TesseraSpeechPack-en-3-tidy.zip
c4ba4d857c6e8325a223a88aba3ac0bbd6f01600f1f4e8b72785af8e8149a170  TesseraSpeechPack-en-1.zip
6565eebb344d36398d6846343b9b3062364d7b25814c42374dda48d26f953c35  TesseraSpeechPack-en-2-second-pass.zip
```

## Credits and licenses

These packs hold models made by others, unchanged apart from file names. Each zip has a `LICENSES.txt` with the same notes.

- **NVIDIA Parakeet TDT-CTC 110M** (small pack, pack 2) and **NVIDIA Parakeet TDT 0.6B v2** (big pack): © NVIDIA, [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Sources: [parakeet-tdt_ctc-110m](https://huggingface.co/nvidia/parakeet-tdt_ctc-110m), [parakeet-tdt-0.6b-v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2). Converted to ONNX (8-bit) by the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) project.
- **Streaming Zipformer English 20M** (pack 1): from [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) / icefall, [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
- **Punctuation model** (pack 1): from [Edge-Punct-Casing](https://github.com/frankyoujian/Edge-Punct-Casing) via sherpa-onnx, Apache License 2.0.
- **Silero VAD** voice detector (small pack, pack 1): [silero-vad](https://github.com/snakers4/silero-vad), MIT License, Copyright (c) 2020-present Silero Team.

Tessera is not affiliated with NVIDIA, Silero or the sherpa-onnx project.
