# translatelive-models

Converted model artifacts for TranslateLive, distributed only as **GitHub Release assets**. This repository holds no code.

Each release is one immutable artifact set. Its assets are the files of a single adapter directory: download all of them into one folder. A release's `CONVERSION.json` records the upstream repository and commit, converter versions and arguments, and every file's size and SHA256. `<tag>.SHA256SUMS` lists the hashes of all assets.

| Release | Upstream | Licence |
| --- | --- | --- |
| `v1.0.0-opus-en-ct2-int8` | [Helsinki-NLP/opus-mt-tc-bible-big-bat-en](https://huggingface.co/Helsinki-NLP/opus-mt-tc-bible-big-bat-en) | Apache-2.0 |
| `v1.0.0-opus-ru-ct2-int8` | [Helsinki-NLP/opus-mt-tc-base-bat-zle](https://huggingface.co/Helsinki-NLP/opus-mt-tc-base-bat-zle) | CC BY 4.0 |

The models are by Helsinki-NLP / OPUS-MT (Tiedemann et al.), University of Helsinki. They have been converted to CTranslate2 int8 without retraining. Each release includes its upstream licence text and model card.

Published releases are never replaced. A changed artifact gets a new tag.
