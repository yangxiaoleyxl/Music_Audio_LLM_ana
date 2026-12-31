# Music / Audio Foundation Model Research Radar — 2026-12-31

> Lookback window: 2026-12-24 to 2026-12-31 · New papers: 14 · New models: 30 · relevant papers/models in window: 38/93 · raw papers/models: 139/374

Sources: arxiv=71 · semantic_scholar=68 · huggingface_models=374

## Hugging Face model signals

> Activity is not research quality; downloads/likes are adoption signals only — model cards, licenses, benchmarks, and linked papers still need manual review.

| # | Model family | Updated | Task | Score | Variants | Downloads | Likes | License |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | [goldhub/Ruach_Studio_Models_v2](https://huggingface.co/goldhub/Ruach_Studio_Models_v2) | 2026-12-31 | text-to-audio | 45 | 6 | 234863 | 537 | other |
| 2 | [inclusionAI/GroovaMusic](https://huggingface.co/inclusionAI/GroovaMusic) | 2026-12-31 | text-to-audio | 45 | 1 | 23 | 80 | other |
| 3 | [vanch007/GroovaMusic-mlx-8bit](https://huggingface.co/vanch007/GroovaMusic-mlx-8bit) | 2026-12-31 | text-to-audio | 44 | 3 | 0 | 1 | other |
| 4 | [malaiwah/acestep-v15-xl-turbo-FLARE](https://huggingface.co/malaiwah/acestep-v15-xl-turbo-FLARE) | 2026-12-31 | text-to-audio | 42 | 1 | 0 | 0 | mit |
| 5 | [amesianx/ACE-Music-V1-Flash](https://huggingface.co/amesianx/ACE-Music-V1-Flash) | 2026-12-31 | text-to-audio | 42 | 1 | 0 | 0 | other |
| 6 | [StatutAI/BelOmni-4.0B-S2ST-be-ru-en](https://huggingface.co/StatutAI/BelOmni-4.0B-S2ST-be-ru-en) | 2026-12-31 | audio-to-audio | 33 | 1 | 0 | 0 | cc-by-nc-4.0 |
| 7 | [ardakshalkar/mini-duplex-kk](https://huggingface.co/ardakshalkar/mini-duplex-kk) | 2026-12-31 | audio-to-audio | 32 | 1 | 0 | 0 | apache-2.0 |
| 8 | [malaiwah/LLaDA3.0-Live-FLARE](https://huggingface.co/malaiwah/LLaDA3.0-Live-FLARE) | 2026-12-31 | audio-to-audio | 31 | 1 | 0 | 0 | apache-2.0 |
| 9 | [nabshah/NemotronLabs-VoiceChat-11B-MLX-5.9G-MCKP-QAD](https://huggingface.co/nabshah/NemotronLabs-VoiceChat-11B-MLX-5.9G-MCKP-QAD) | 2026-12-31 | audio-to-audio | 27 | 2 | 2 | 0 | other |
| 10 | [mikestealth/ZONOS3-Mini-hf](https://huggingface.co/mikestealth/ZONOS3-Mini-hf) | 2026-12-31 | text-to-speech | 25 | 1 | 0 | 0 | apache-2.0 |
| 11 | [KittenML/multimodal.cpp-ggufs](https://huggingface.co/KittenML/multimodal.cpp-ggufs) | 2026-12-31 | text-to-speech | 23 | 1 | 432599 | 6 | other |
| 12 | [Trelis/streaming-text-to-speech-1-en-GGUF](https://huggingface.co/Trelis/streaming-text-to-speech-1-en-GGUF) | 2026-12-31 | text-to-speech | 23 | 1 | 854 | 1 | apache-2.0 |
| 13 | [mradermacher/gemma-3n-E4B-GGUF](https://huggingface.co/mradermacher/gemma-3n-E4B-GGUF) | 2026-12-31 | automatic-speech-recognition | 20 | 1 | 1341 | 6 | gemma |
| 14 | [hoanglinhn0/DongLao-TTS-v1-onnx-655-giong-doc](https://huggingface.co/hoanglinhn0/DongLao-TTS-v1-onnx-655-giong-doc) | 2026-12-31 | text-to-speech | 17 | 1 | 0 | 0 | mit |
| 15 | [alwamry-qiraat/phonon-ar](https://huggingface.co/alwamry-qiraat/phonon-ar) | 2026-12-31 | text-to-speech | 17 | 1 | 0 | 0 | cc-by-nc-4.0 |
| 16 | [Trelis/egyptian-arabic-tts-research](https://huggingface.co/Trelis/egyptian-arabic-tts-research) | 2026-12-31 | text-to-speech | 16 | 1 | 525 | 23 | cc-by-nc-4.0 |
| 17 | [WhissleAI/1step-omni-tagger](https://huggingface.co/WhissleAI/1step-omni-tagger) | 2026-12-31 | automatic-speech-recognition | 16 | 1 | 0 | 8 | cc-by-nc-4.0 |
| 18 | [malaiwah/whisper-large-turbo-audio-captioning-v1.0-FLARE](https://huggingface.co/malaiwah/whisper-large-turbo-audio-captioning-v1.0-FLARE) | 2026-12-31 | automatic-speech-recognition | 16 | 1 | 0 | 0 | apache-2.0 |
| 19 | [Tatsuyato/ThaiVoice-Lite](https://huggingface.co/Tatsuyato/ThaiVoice-Lite) | 2026-12-31 | text-to-speech | 15 | 1 | 0 | 3 | apache-2.0 |
| 20 | [ArifiLabs/Breeze-TTS-2-GGUF](https://huggingface.co/ArifiLabs/Breeze-TTS-2-GGUF) | 2026-12-31 | text-to-speech | 15 | 1 | 2526 | 1 | other |
| 21 | [malaiwah/Qwen3-TTS-12Hz-1.7B-Base-FLARE](https://huggingface.co/malaiwah/Qwen3-TTS-12Hz-1.7B-Base-FLARE) | 2026-12-31 | text-to-speech | 15 | 1 | 0 | 1 | apache-2.0 |
| 22 | [azizdevfull/ovoz-tts-uz](https://huggingface.co/azizdevfull/ovoz-tts-uz) | 2026-12-31 | text-to-speech | 15 | 1 | 0 | 1 | cc-by-nc-4.0 |
| 23 | [Luigi/PrimeTTS-v3](https://huggingface.co/Luigi/PrimeTTS-v3) | 2026-12-31 | text-to-speech | 15 | 1 | 0 | 1 | other |
| 24 | [ArifiLabs/OmniVoice-GGUF](https://huggingface.co/ArifiLabs/OmniVoice-GGUF) | 2026-12-31 | text-to-speech | 15 | 1 | 1418 | 0 | apache-2.0 |
| 25 | [ArifiLabs/Reverb-TTS-GGUF](https://huggingface.co/ArifiLabs/Reverb-TTS-GGUF) | 2026-12-31 | text-to-speech | 15 | 1 | 936 | 0 | cc-by-nc-4.0 |
| 26 | [AmaLS367/Qwen3-TTS-12Hz-0.6B-Base-AmaFloat](https://huggingface.co/AmaLS367/Qwen3-TTS-12Hz-0.6B-Base-AmaFloat) | 2026-12-31 | text-to-speech | 15 | 1 | 0 | 0 | apache-2.0 |
| 27 | [AmaLS367/Qwen3-TTS-12Hz-1.7B-Base-AmaFloat](https://huggingface.co/AmaLS367/Qwen3-TTS-12Hz-1.7B-Base-AmaFloat) | 2026-12-31 | text-to-speech | 15 | 1 | 0 | 0 | apache-2.0 |
| 28 | [malaiwah/chatterbox-FLARE](https://huggingface.co/malaiwah/chatterbox-FLARE) | 2026-12-31 | text-to-speech | 15 | 1 | 0 | 0 | mit |
| 29 | [WhiteSpirit/sakuya-gptsovits-v4](https://huggingface.co/WhiteSpirit/sakuya-gptsovits-v4) | 2026-12-31 | text-to-speech | 15 | 1 | 0 | 0 | cc-by-nc-sa-4.0 |
| 30 | [kochit/MynEmo-TTS-mini-1](https://huggingface.co/kochit/MynEmo-TTS-mini-1) | 2026-12-31 | text-to-speech | 15 | 1 | 0 | 0 | cc-by-4.0 |

### Model cards

#### M1. goldhub/Ruach_Studio_Models_v2

- **Created / updated**: 2026-10-04 / 2026-12-31
- **Task / library**: text-to-audio / ggml
- **Relevance**: 45 pts · Generative Music & Audio: text-to-music, text to music, music generation; model card links an arXiv paper; declares license other; community likes 20
- **Adoption signals**: downloads=234863 · likes=537 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2503.08638](https://arxiv.org/abs/2503.08638)
- **Datasets / base models**: unknown / m-a-p/YuE2-3B
- **Variants in family**: goldhub/YuE2-RS-FTW-4.6B_v2, goldhub/YuE2-RS-FTW-4.6B, goldhub/Ruach-FTW-6.3B, goldhub/YuE2-RS-Finetunes, goldhub/Ruach_Studio_LoRAs

#### M2. inclusionAI/GroovaMusic

- **Created / updated**: 2026-12-17 / 2026-12-31
- **Task / library**: text-to-audio / pytorch
- **Relevance**: 45 pts · Generative Music & Audio: text-to-music, text to music, music generation; model card links an arXiv paper; declares license other; community likes 80
- **Adoption signals**: downloads=23 · likes=80 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2612.48515](https://arxiv.org/abs/2612.48515) · [arXiv:2612.11348](https://arxiv.org/abs/2612.11348) · [arXiv:2610.17187](https://arxiv.org/abs/2610.17187)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M3. vanch007/GroovaMusic-mlx-8bit

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-audio / mlx-audio
- **Relevance**: 44 pts · Generative Music & Audio: text-to-music, text to music, music generation; model card links an arXiv paper; declares license other
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2612.48515](https://arxiv.org/abs/2612.48515)
- **Datasets / base models**: unknown / inclusionAI/GroovaMusic
- **Variants in family**: vanch007/GroovaMusic-mlx-bf16, vanch007/GroovaMusic-mlx-4bit

#### M4. malaiwah/acestep-v15-xl-turbo-FLARE

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-audio / flare
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license mit
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Music/acestep-v15-xl-turbo-diffusers
- **Variants in family**: —

#### M5. amesianx/ACE-Music-V1-Flash

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-audio / ace-music
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3.5-2B-Base
- **Variants in family**: —

#### M6. StatutAI/BelOmni-4.0B-S2ST-be-ru-en

- **Created / updated**: 2026-12-27 / 2026-12-31
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 33 pts · Speech Generation, Recognition & Dialogue: speech translation, voice cloning, speech-to-speech; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / openai/whisper-large-v3-turbo, google/madlad400-3b-mt, Qwen/Qwen3-TTS-12Hz-1.7B-Base
- **Variants in family**: —

#### M7. ardakshalkar/mini-duplex-kk

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 32 pts · Speech Generation, Recognition & Dialogue: speech-to-speech, full duplex speech; Generative Music & Audio: audio generation; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen2.5-0.5B-Instruct
- **Variants in family**: —

#### M8. malaiwah/LLaDA3.0-Live-FLARE

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: audio-to-audio / flare
- **Relevance**: 31 pts · Speech Generation, Recognition & Dialogue: speech synthesis, speech-to-speech, full duplex speech; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / inclusionAI/LLaDA3.0-Live
- **Variants in family**: —

#### M9. nabshah/NemotronLabs-VoiceChat-11B-MLX-5.9G-MCKP-QAD

- **Created / updated**: 2026-12-30 / 2026-12-31
- **Task / library**: audio-to-audio / mlx-audio
- **Relevance**: 27 pts · Speech Generation, Recognition & Dialogue: speech-to-speech, full duplex speech; declares license other
- **Adoption signals**: downloads=2 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / nvidia/NVIDIA-NemotronLabs-VoiceChat-11B
- **Variants in family**: nabshah/NemotronLabs-VoiceChat-11B-MLX-6.2G-MCKP-QAD

#### M10. mikestealth/ZONOS3-Mini-hf

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / transformers
- **Relevance**: 25 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2611.16525](https://arxiv.org/abs/2611.16525)
- **Datasets / base models**: unknown / Zyphra/ZONOS3-Mini
- **Variants in family**: —

#### M11. KittenML/multimodal.cpp-ggufs

- **Created / updated**: 2026-12-11 / 2026-12-31
- **Task / library**: text-to-speech / gguf
- **Relevance**: 23 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), automatic speech recognition; declares license other
- **Adoption signals**: downloads=432599 · likes=6 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Music/Ace-Step1.5, ai4bharat/indic-conformer-600m-multilingual, ampixa/sanoTTS, black-forest-labs/flux-3-image-klein, black-forest-labs/FLUX.2-klein-4B
- **Variants in family**: —

#### M12. Trelis/streaming-text-to-speech-1-en-GGUF

- **Created / updated**: 2026-12-17 / 2026-12-31
- **Task / library**: text-to-speech / unknown
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: text-to-speech, voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=854 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Trelis/streaming-text-to-speech-1-en
- **Variants in family**: —

#### M13. mradermacher/gemma-3n-E4B-GGUF

- **Created / updated**: 2025-07-13 / 2026-12-31
- **Task / library**: automatic-speech-recognition / transformers
- **Relevance**: 20 pts · Audio Understanding & Reasoning: audio-text; Speech Generation, Recognition & Dialogue: automatic speech recognition (pipeline tag), speech translation; declares license gemma
- **Adoption signals**: downloads=1341 · likes=6 · trending=0.0
- **License / access**: gemma / public
- **Related papers**: —
- **Datasets / base models**: unknown / google/gemma-3n-E4B
- **Variants in family**: —

#### M14. hoanglinhn0/DongLao-TTS-v1-onnx-655-giong-doc

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / donglaotts
- **Relevance**: 17 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license mit
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: [arXiv:2509.06926](https://arxiv.org/abs/2509.06926) · [arXiv:2306.06546](https://arxiv.org/abs/2306.06546) · [arXiv:2505.18825](https://arxiv.org/abs/2505.18825) · [arXiv:2406.11838](https://arxiv.org/abs/2406.11838) · [arXiv:2104.09864](https://arxiv.org/abs/2104.09864) · [arXiv:2505.16932](https://arxiv.org/abs/2505.16932) · [arXiv:2506.04152](https://arxiv.org/abs/2506.04152)
- **Datasets / base models**: DongLao/DongLaoAudio-Vi-5000h, DongLao/DongLaoAudio-Vi-En-2000h / DongLao/DongLao-TTS-v1
- **Variants in family**: —

#### M15. alwamry-qiraat/phonon-ar

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / transformers
- **Relevance**: 17 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M16. Trelis/egyptian-arabic-tts-research

- **Created / updated**: 2026-11-24 / 2026-12-31
- **Task / library**: text-to-speech / voxcpm
- **Relevance**: 16 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-nc-4.0; community likes 23
- **Adoption signals**: downloads=525 · likes=23 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / openbmb/VoxCPM2
- **Variants in family**: —

#### M17. WhissleAI/1step-omni-tagger

- **Created / updated**: 2026-10-29 / 2026-12-31
- **Task / library**: automatic-speech-recognition / unknown
- **Relevance**: 16 pts · Speech Generation, Recognition & Dialogue: automatic speech recognition (pipeline tag), speech translation; Audio Understanding & Reasoning: sound event detection; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=8 · trending=0.0
- **License / access**: cc-by-nc-4.0 / gated
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M18. malaiwah/whisper-large-turbo-audio-captioning-v1.0-FLARE

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: automatic-speech-recognition / flare
- **Relevance**: 16 pts · Audio Understanding & Reasoning: audio captioning; Speech Generation, Recognition & Dialogue: speech synthesis, automatic speech recognition (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / cahya/whisper-large-turbo-audio-captioning-v1.0
- **Variants in family**: —

#### M19. Tatsuyato/ThaiVoice-Lite

- **Created / updated**: 2026-12-23 / 2026-12-31
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=3 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M20. ArifiLabs/Breeze-TTS-2-GGUF

- **Created / updated**: 2026-12-16 / 2026-12-31
- **Task / library**: text-to-speech / gguf
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=2526 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / BreezeBlue/Breeze-TTS-2
- **Variants in family**: —

#### M21. malaiwah/Qwen3-TTS-12Hz-1.7B-Base-FLARE

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / flare
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-1.7B-Base
- **Variants in family**: —

#### M22. azizdevfull/ovoz-tts-uz

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / peft
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / k2-fsa/OmniVoice
- **Variants in family**: —

#### M23. Luigi/PrimeTTS-v3

- **Created / updated**: 2026-12-29 / 2026-12-31
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M24. ArifiLabs/OmniVoice-GGUF

- **Created / updated**: 2026-12-12 / 2026-12-31
- **Task / library**: text-to-speech / gguf
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=1418 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / k2-fsa/OmniVoice
- **Variants in family**: —

#### M25. ArifiLabs/Reverb-TTS-GGUF

- **Created / updated**: 2026-12-17 / 2026-12-31
- **Task / library**: text-to-speech / gguf
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=936 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / software-mansion/Reverb-TTS
- **Variants in family**: —

#### M26. AmaLS367/Qwen3-TTS-12Hz-0.6B-Base-AmaFloat

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / amafloat
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-0.6B-Base
- **Variants in family**: —

#### M27. AmaLS367/Qwen3-TTS-12Hz-1.7B-Base-AmaFloat

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / amafloat
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-1.7B-Base
- **Variants in family**: —

#### M28. malaiwah/chatterbox-FLARE

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / flare
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license mit
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / ResembleAI/chatterbox
- **Variants in family**: —

#### M29. WhiteSpirit/sakuya-gptsovits-v4

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M30. kochit/MynEmo-TTS-mini-1

- **Created / updated**: 2026-12-31 / 2026-12-31
- **Task / library**: text-to-speech / pocket-tts
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

## Research signals

- Generative Music & Audio: 5 papers
- Audio & Speech Language Models: 3 papers
- Speech Generation, Recognition & Dialogue: 3 papers
- Audio Understanding & Reasoning: 2 papers
- Evaluation, Alignment, Safety & Copyright: 2 papers

## Quick scan

| # | Paper | Date | Score | Topics | Code |
|---:|---|---|---:|---|---|
| 1 | [GroovaMusic: An End-to-End Music Generation Agent Built Around a Stable Autoregressive Text-to-Music Model with Continuous Representations](https://arxiv.org/abs/2612.48515) | 2026-12-30 | 25 | Generative Music & Audio | — |
| 2 | [T-Audio: An Audio Large Language Model with Enhanced Tool Use](https://arxiv.org/abs/2612.47781) | 2026-12-30 | 22 | Audio & Speech Language Models, Audio Understanding & Reasoning | — |
| 3 | [Enhancing Music Recommendation through Text-Conditioned Audio Generation and Cross-Modal Alignment](https://www.semanticscholar.org/paper/183f5361e4e452b9c7f6a68a987fe4bfd9746014) | 2026-12-28 | 17 | Generative Music & Audio | — |
| 4 | [VocAxis: A Vocoder Axis for Speech Deepfake Detection Using Whitened Representations from Frozen Self-Supervised Encoders](https://arxiv.org/abs/2612.47688) | 2026-12-30 | 15 | Evaluation, Alignment, Safety & Copyright | [repo](https://github.com/ZeitReisendeKairot/VocAxis_public) |
| 5 | [Same Transcript, Different Feedback: How Audio Language Models Correct Learners' Spoken French](https://arxiv.org/abs/2612.48413) | 2026-12-30 | 13 | Audio & Speech Language Models | — |
| 6 | [Strategi Pemolisian dalam Menangani Modus Voice Cloning pada Tindak Pidana Penipuan Digital di Indonesia (Studi Kasus Kepolisian Daerah Sumatera Barat)](https://www.semanticscholar.org/paper/56dd6b5e1e397f57c6b222d310e5168213bb0f10) | 2026-12-29 | 12 | Speech Generation, Recognition & Dialogue | — |
| 7 | [A trilingual AI tutor for speaking practice: integrating fine-tuned language models and phoneme-level pronunciation scoring for Malaysian learners](https://www.semanticscholar.org/paper/6ca2a42748d815c2d9b514ffda9380cf6d693b60) | 2026-12-28 | 12 | Speech Generation, Recognition & Dialogue | — |
| 8 | [Video-to-Audio Generation: A Comprehensive Survey](https://www.semanticscholar.org/paper/8905893bbe7033dd043cdf99491f769bcf83920f) | 2026-12-31 | 10 | Generative Music & Audio | — |
| 9 | [DualEvent: Modeling Recurring and Transient Events for Video-to-Music Generation](https://www.semanticscholar.org/paper/9f1bd16b95e7a4f03c562d5478064e658bfbfd26) | 2026-12-29 | 10 | Generative Music & Audio | — |
| 10 | [ENCORE: Training-Free Few-Step Diffusion Sampling with Terminal Moment Correction](https://arxiv.org/abs/2612.47778) | 2026-12-30 | 8 | Generative Music & Audio | [repo](https://github.com/jinwoo0302/ENCORE) |
| 11 | [A method for selecting the inference policy of neural speech synthesis under an intelligibility constraint](https://www.semanticscholar.org/paper/8c42646bb5ff408d2cc3a99e369ef3b3039ead6f) | 2026-12-29 | 8 | Speech Generation, Recognition & Dialogue | — |
| 12 | [Updated Facts Answer the Wrong Questions: Knowledge Editing Across Text and Speech](https://arxiv.org/abs/2612.47343) | 2026-12-29 | 7 | Audio & Speech Language Models | — |
| 13 | [From Pixels to Sounds -- Towards Native Omni-Modal Understanding](https://arxiv.org/abs/2612.46057) | 2026-12-29 | 6 | Audio Understanding & Reasoning | — |
| 14 | [Disinformation Narratives and Slovakia’s Foreign Policy Orientations (2014–2025)](https://www.semanticscholar.org/paper/db5a4557f0f6eb89fb9eadad5b771067659763e2) | 2026-12-29 | 6 | Evaluation, Alignment, Safety & Copyright | — |

## Paper cards

### 1. GroovaMusic: An End-to-End Music Generation Agent Built Around a Stable Autoregressive Text-to-Music Model with Continuous Representations

- **Authors**: Zhiyu Cui, Guobin Ma, Yiyuan Peng, Ruian Tie, Lifang Wang, Xinda Wu, Haoyu Wang, Fangqing Teng et al.
- **Date / sources**: 2026-12-30 · arxiv, semantic_scholar
- **Relevance**: 25 pts · Generative Music & Audio: text-to-music, music generation; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.48515) · [PDF](https://arxiv.org/pdf/2612.48515v1)

In this report, we introduce GroovaMusic, an end-to-end music generation agent comprising two components: Composer and Producer. Composer, an automated inference harness, converts multimodal user requests into model-specific style prompts and structured lyrics, and optionally generates, verifies, and corrects ABC scores for melodic refinement. Producer is an autoregressive text-to-music model that uses continuous…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 2. T-Audio: An Audio Large Language Model with Enhanced Tool Use

- **Authors**: Yilin Chen, Mingan Lin, Xiaoyi Wang, Kaiquan Chen, Yue Ma, Moyang Qin, Jianyong Wang, Guannan Ma et al.
- **Date / sources**: 2026-12-30 · arxiv, semantic_scholar
- **Relevance**: 22 pts · Audio & Speech Language Models: audio large language model; Audio Understanding & Reasoning: audio-text; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.47781) · [PDF](https://arxiv.org/pdf/2612.47781v1)

Despite recent advances in audio large language models, reliable tool use in real-world environments remains challenging. Models must understand spoken requests across diverse speakers, dialects, and acoustic conditions while adapting to different tool schemas, following context-dependent rules, and responding to execution feedback. We introduce T-Audio, an audio large language model that generates structured tool…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 3. Enhancing Music Recommendation through Text-Conditioned Audio Generation and Cross-Modal Alignment

- **Authors**: Jeehyeon Lee, Julian McAuley, Young-Hoon Lee
- **Date / sources**: 2026-12-28 · semantic_scholar
- **Relevance**: 17 pts · Generative Music & Audio: audio generation, text-to-audio
- **Links**: [Paper](https://www.semanticscholar.org/paper/183f5361e4e452b9c7f6a68a987fe4bfd9746014)

This study proposes a generative multimodal recommendation model that aims to alleviate the representational limitations and noise of text embeddings in music recommendation systems. Conventional music recommendation approaches have mainly relied on audio information, whereas recent studies have increasingly investigated multimodal methods that incorporate textual information, including lyrics, titles, and tags.…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 4. VocAxis: A Vocoder Axis for Speech Deepfake Detection Using Whitened Representations from Frozen Self-Supervised Encoders

- **Authors**: Ruikang Zhan, Yuanjun Zhao, Pengcheng Gong, Yuntao Wu
- **Date / sources**: 2026-12-30 · arxiv, semantic_scholar
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: speech deepfake; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.47688) · [PDF](https://arxiv.org/pdf/2612.47688v1) · [Code 1](https://github.com/ZeitReisendeKairot/VocAxis_public)

Speech deepfake detectors trained on a limited range of spoofing attacks often generalize poorly to unseen corpora, because speaker, content, and channel variations dominate raw self-supervised learning (SSL) representations. To address this problem, this paper proposes VocAxis, a lightweight detection framework built on a frozen SSL encoder that isolates neural vocoding cues in a whitened representation space.…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 5. Same Transcript, Different Feedback: How Audio Language Models Correct Learners' Spoken French

- **Authors**: Yanzhang Wang, Junchi Yao, Yi Xu, Lijie Hu
- **Date / sources**: 2026-12-30 · arxiv, semantic_scholar
- **Relevance**: 13 pts · Audio & Speech Language Models: audio language model; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.48413) · [PDF](https://arxiv.org/pdf/2612.48413v1)

Audio language models (ALMs) increasingly support language tutoring, yet they can give conflicting feedback even when they faithfully transcribe the same learner error. We introduce ParleFix, a spoken French benchmark comprising 476 learner recordings and 1,100 synthetic recordings across six error categories. Evaluating seven ALMs across two interaction formats, we uncover a discrepancy between conventional…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 6. Strategi Pemolisian dalam Menangani Modus Voice Cloning pada Tindak Pidana Penipuan Digital di Indonesia (Studi Kasus Kepolisian Daerah Sumatera Barat)

- **Authors**: Muhammad Fajri App, Rinny Shirley Theresia Wowor, Tagor Hutapea
- **Date / sources**: 2026-12-29 · semantic_scholar
- **Relevance**: 12 pts · Speech Generation, Recognition & Dialogue: voice cloning
- **Links**: [Paper](https://www.semanticscholar.org/paper/56dd6b5e1e397f57c6b222d310e5168213bb0f10) · [PDF](https://jurnal.ranahresearch.com/index.php/R2J/article/download/2401/1928)

Voice cloning driven by artificial intelligence has made impersonation fraud cheap, scalable and persuasive, while listeners cannot reliably distinguish synthetic from genuine speech. Indonesian studies have examined criminal liability of perpetrators and general police countermeasures, yet none has analysed how a regional police command without a dedicated cyber directorate should design, implement and evaluate a…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 7. A trilingual AI tutor for speaking practice: integrating fine-tuned language models and phoneme-level pronunciation scoring for Malaysian learners

- **Authors**: Jun Ling, K. R. Selvaraj, Doreen Ying Ying Sim
- **Date / sources**: 2026-12-28 · semantic_scholar
- **Relevance**: 12 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech, automatic speech recognition
- **Links**: [Paper](https://www.semanticscholar.org/paper/6ca2a42748d815c2d9b514ffda9380cf6d693b60) · [PDF](https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2026.2002931/pdf)

Malaysian learners of English, Mandarin, and Malay commonly combine three languages in their everyday activities. However, current available AI language-learning platforms rarely combine all three languages with inspectable, phonemic, and tone-level diagnostics and seldom provide feedback finer than a correct-or-incorrect judgement. This paper presents and evaluates an AI-assisted speaking-practice system built…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 8. Video-to-Audio Generation: A Comprehensive Survey

- **Authors**: Dalwon Jang, Jae-Won Lee
- **Date / sources**: 2026-12-31 · semantic_scholar
- **Relevance**: 10 pts · Generative Music & Audio: audio generation
- **Links**: [Paper](https://www.semanticscholar.org/paper/8905893bbe7033dd043cdf99491f769bcf83920f) · [PDF](https://doi.org/10.5909/jbe.2026.31.7.1481)

No abstract

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 9. DualEvent: Modeling Recurring and Transient Events for Video-to-Music Generation

- **Authors**: Jing-Yu Zhao, Yan-Fei Li, De-Bin Tang, Jing-Pu Yang, Xiao-Fei Du, Miao Fang
- **Date / sources**: 2026-12-29 · semantic_scholar
- **Relevance**: 10 pts · Generative Music & Audio: music generation
- **Links**: [Paper](https://www.semanticscholar.org/paper/9f1bd16b95e7a4f03c562d5478064e658bfbfd26) · [PDF](https://doi.org/10.3390/electronics0004731726)

Video-to-music generation must respond to repeated movement and localized changes in visual structure. These cues have different temporal roles and can occur together. We introduce DualEvent, a temporal adapter that models recurring and transient events through assigned private encoders and a shared interaction encoder. Adaptive routers combine their states for direct latent control and residual feature-wise linear…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 10. ENCORE: Training-Free Few-Step Diffusion Sampling with Terminal Moment Correction

- **Authors**: Jinwoo Jung, DongHoon Lim, Joon-Hyuk Chang, Defang Chen
- **Date / sources**: 2026-12-30 · arxiv, semantic_scholar
- **Relevance**: 8 pts · Generative Music & Audio: audio generation; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.47778) · [PDF](https://arxiv.org/pdf/2612.47778v1) · [Code 1](https://github.com/jinwoo0302/ENCORE)

Diffusion models achieve state-of-the-art quality in visual and audio generation, but sampling requires many evaluations of an expensive denoising network, and fewer steps severely degrade sample quality. Existing approaches either design fast ODE solvers or rely on auxiliary trained networks for post-hoc refinement. We show that even with optimized ODE solvers, few-step generation deviates systematically from…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 11. A method for selecting the inference policy of neural speech synthesis under an intelligibility constraint

- **Authors**: Anton Popov, Serhii Serykh
- **Date / sources**: 2026-12-29 · semantic_scholar
- **Relevance**: 8 pts · Speech Generation, Recognition & Dialogue: speech synthesis
- **Links**: [Paper](https://www.semanticscholar.org/paper/8c42646bb5ff408d2cc3a99e369ef3b3039ead6f) · [PDF](https://doi.org/10.32347/2412-9933.2026.68.138-149)

Iterative flow-matching speech synthesizers expose the number of function evaluations (NFE) as an explicit latency control. The research task is to select an NFE-assignment policy that minimizes synthesis latency without exceeding a declared budget of automatic-intelligibility loss. The object of the study is the inference process of the F5-TTS neural speech synthesizer; the subject is the set of policies that…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 12. Updated Facts Answer the Wrong Questions: Knowledge Editing Across Text and Speech

- **Authors**: Xiutian Zhao, Zihan Zhang, Luqi Sun, Shreeram Suresh Chandra, Siqing Qin, Björn Schuller, Berrak Sisman
- **Date / sources**: 2026-12-29 · arxiv, semantic_scholar
- **Relevance**: 7 pts · Audio & Speech Language Models: speech language model; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.47343) · [PDF](https://arxiv.org/pdf/2612.47343v1)

Speech language models process factual queries across both typed and spoken inputs, yet how weight-based knowledge updates transfer and interfere across modalities remains insufficiently understood. Rather than treating cross-modal updating as a monolithic accuracy or locality problem, we decompose post-update behavior along two axes: whether updated answers become available and are correctly assigned to the target…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 13. From Pixels to Sounds -- Towards Native Omni-Modal Understanding

- **Authors**: Ningning Wang, Zhiyuan Han, Wenwen Tong, Hewei Guo, Haiwen Diao, Jiahao Wang, Lewei Lu, Ziwei Liu et al.
- **Date / sources**: 2026-12-29 · arxiv, semantic_scholar
- **Relevance**: 6 pts · Audio Understanding & Reasoning: audio understanding; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.46057) · [PDF](https://arxiv.org/pdf/2612.46057v1)

Omni-modal understanding requires jointly modeling modality-specific information and cross-modal relationships. While existing models typically rely on separate modality encoders, how to capture fine-grained temporal and semantic relationships within a native architecture remains underexplored. We introduce NEO-Omni, a native omni-modal model that enables cross-modal interactions to emerge directly from audio,…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 14. Disinformation Narratives and Slovakia’s Foreign Policy Orientations (2014–2025)

- **Authors**: М. С. Волков
- **Date / sources**: 2026-12-29 · semantic_scholar
- **Relevance**: 6 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake
- **Links**: [Paper](https://www.semanticscholar.org/paper/db5a4557f0f6eb89fb9eadad5b771067659763e2) · [PDF](https://doi.org/10.31861/mediaforum.2026.19.343-353)

This article examines the roles of information outlets and political actors in circulating pro-Russian and anti-Western narratives in Slovakia between 2014 and 2025. It relates this process to the country’s foreign policy orientations. Within a qualitative single-case design, empirical studies, surveys and regulatory reports are brought together in a narrative synthesis of secondary evidence. The sources document…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_
