# Music / Audio Foundation Model Research Radar — 2026-12-05

> Lookback window: 2026-11-28 to 2026-12-05 · New papers: 1 · New models: 30 · relevant papers/models in window: 45/97 · raw papers/models: 169/367

Sources: arxiv=91 · semantic_scholar=78 · huggingface_models=367

## Hugging Face model signals

> Activity is not research quality; downloads/likes are adoption signals only — model cards, licenses, benchmarks, and linked papers still need manual review.

| # | Model family | Updated | Task | Score | Variants | Downloads | Likes | License |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | [Jugan1996/Lishu-OpenSeedAudio-1.0](https://huggingface.co/Jugan1996/Lishu-OpenSeedAudio-1.0) | 2026-12-05 | text-to-audio | 43 | 1 | 0 | 0 | cc-by-nc-4.0 |
| 2 | [LeeAeron/YuE2-RS-FTW-4.6B](https://huggingface.co/LeeAeron/YuE2-RS-FTW-4.6B) | 2026-12-05 | text-to-audio | 42 | 2 | 1475 | 0 | cc-by-nc-sa-4.0 |
| 3 | [exalandru/HeartMuLa-3B-Quantum-MLX](https://huggingface.co/exalandru/HeartMuLa-3B-Quantum-MLX) | 2026-12-05 | text-to-audio | 42 | 1 | 0 | 0 | apache-2.0 |
| 4 | [laion/timestamped-audio-captioning](https://huggingface.co/laion/timestamped-audio-captioning) | 2026-12-05 | audio-text-to-text | 37 | 2 | 170 | 0 | apache-2.0 |
| 5 | [exalandru/ACE-Step-1.5-XL-SFT-Quantum-MLX](https://huggingface.co/exalandru/ACE-Step-1.5-XL-SFT-Quantum-MLX) | 2026-12-05 | text-to-audio | 37 | 1 | 0 | 0 | mit |
| 6 | [exalandru/ACE-Step-1.5-XL-Turbo-Quantum-MLX](https://huggingface.co/exalandru/ACE-Step-1.5-XL-Turbo-Quantum-MLX) | 2026-12-05 | text-to-audio | 37 | 1 | 0 | 0 | mit |
| 7 | [TheStinger/Ilaria_RVC](https://huggingface.co/TheStinger/Ilaria_RVC) | 2026-12-05 | audio-to-audio | 21 | 1 | 0 | 1 | mit |
| 8 | [adventists-ai/DuplexJev-27B](https://huggingface.co/adventists-ai/DuplexJev-27B) | 2026-12-05 | audio-text-to-text | 19 | 1 | 2 | 3 | apache-2.0 |
| 9 | [adventists-ai/DuplexJev-32B-Para](https://huggingface.co/adventists-ai/DuplexJev-32B-Para) | 2026-12-05 | audio-text-to-text | 19 | 1 | 293 | 2 | cc-by-nc-4.0 |
| 10 | [pnnbao-ump/VieNeu-TTS-v3-Turbo](https://huggingface.co/pnnbao-ump/VieNeu-TTS-v3-Turbo) | 2026-12-05 | text-to-speech | 16 | 1 | 2430981 | 110 | apache-2.0 |
| 11 | [pnnbao-ump/VieNeu-TTS-v2](https://huggingface.co/pnnbao-ump/VieNeu-TTS-v2) | 2026-12-05 | text-to-speech | 16 | 1 | 109794 | 31 | apache-2.0 |
| 12 | [stephvax/pocket-tts-onnx](https://huggingface.co/stephvax/pocket-tts-onnx) | 2026-12-05 | text-to-speech | 15 | 1 | 0 | 3 | cc-by-4.0 |
| 13 | [gabrione/pocket-tts-phonemes-multilang](https://huggingface.co/gabrione/pocket-tts-phonemes-multilang) | 2026-12-05 | text-to-speech | 15 | 1 | 0 | 1 | cc-by-4.0 |
| 14 | [aiparkmsg/qwen3-tts-12hz-1.7b-base](https://huggingface.co/aiparkmsg/qwen3-tts-12hz-1.7b-base) | 2026-12-05 | text-to-speech | 15 | 1 | 0 | 0 | apache-2.0 |
| 15 | [cudabenchmarktest/Phosphor](https://huggingface.co/cudabenchmarktest/Phosphor) | 2026-12-05 | audio-to-audio | 13 | 1 | 279 | 0 | other |
| 16 | [OpenFormosa/BlueMagpie-TTS](https://huggingface.co/OpenFormosa/BlueMagpie-TTS) | 2026-12-05 | text-to-speech | 12 | 1 | 1229 | 30 | apache-2.0 |
| 17 | [sulabhkatiyar/indic-tiny-tts-hindi](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-hindi) | 2026-12-05 | text-to-speech | 11 | 1 | 1818 | 4 | cc-by-4.0 |
| 18 | [sulabhkatiyar/indic-tiny-tts-tamil](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-tamil) | 2026-12-05 | text-to-speech | 11 | 1 | 942 | 4 | cc-by-4.0 |
| 19 | [sulabhkatiyar/indic-tiny-tts-telugu](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-telugu) | 2026-12-05 | text-to-speech | 11 | 1 | 1177 | 3 | cc-by-4.0 |
| 20 | [sulabhkatiyar/indic-tiny-tts-bengali](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-bengali) | 2026-12-05 | text-to-speech | 11 | 1 | 1238 | 2 | cc-by-4.0 |
| 21 | [sulabhkatiyar/indic-tiny-tts-malayalam](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-malayalam) | 2026-12-05 | text-to-speech | 11 | 1 | 596 | 1 | cc-by-4.0 |
| 22 | [sulabhkatiyar/indic-tiny-tts-english](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-english) | 2026-12-05 | text-to-speech | 11 | 1 | 1254 | 0 | cc-by-4.0 |
| 23 | [sulabhkatiyar/indic-tiny-tts-marathi](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-marathi) | 2026-12-05 | text-to-speech | 11 | 1 | 488 | 0 | cc-by-4.0 |
| 24 | [sulabhkatiyar/indic-tiny-tts-gujarati](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-gujarati) | 2026-12-05 | text-to-speech | 11 | 1 | 476 | 0 | cc-by-4.0 |
| 25 | [sulabhkatiyar/indic-tiny-tts-punjabi](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-punjabi) | 2026-12-05 | text-to-speech | 11 | 1 | 454 | 0 | cc-by-4.0 |
| 26 | [sulabhkatiyar/indic-tiny-tts-kannada](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-kannada) | 2026-12-05 | text-to-speech | 11 | 1 | 408 | 0 | cc-by-4.0 |
| 27 | [sulabhkatiyar/indic-tiny-tts-odia](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-odia) | 2026-12-05 | text-to-speech | 11 | 1 | 365 | 0 | cc-by-4.0 |
| 28 | [sulabhkatiyar/indic-tiny-tts-assamese](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-assamese) | 2026-12-05 | text-to-speech | 11 | 1 | 249 | 0 | cc-by-4.0 |
| 29 | [huybik/hibiki-zero-vi-full-sft](https://huggingface.co/huybik/hibiki-zero-vi-full-sft) | 2026-12-05 | audio-to-audio | 9 | 1 | 0 | 1 | cc-by-nc-sa-4.0 |
| 30 | [yuanwu2023/dsh-anime-pet](https://huggingface.co/yuanwu2023/dsh-anime-pet) | 2026-12-05 | text-to-speech | 9 | 1 | 0 | 1 | other |

### Model cards

#### M1. Jugan1996/Lishu-OpenSeedAudio-1.0

- **Created / updated**: 2026-12-05 / 2026-12-05
- **Task / library**: text-to-audio / pytorch
- **Relevance**: 43 pts · Speech Generation, Recognition & Dialogue: text-to-speech, voice cloning; Audio Understanding & Reasoning: audio-text, multimodal audio; Generative Music & Audio: text-to-audio (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / OpenBMB/VoxCPM2, hkchengrex/MMAudio
- **Variants in family**: —

#### M2. LeeAeron/YuE2-RS-FTW-4.6B

- **Created / updated**: 2026-12-04 / 2026-12-05
- **Task / library**: text-to-audio / unknown
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=1475 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / m-a-p/YuE2-3B
- **Variants in family**: LeeAeron/YuE2-RS-Finetunes

#### M3. exalandru/HeartMuLa-3B-Quantum-MLX

- **Created / updated**: 2026-12-05 / 2026-12-05
- **Task / library**: text-to-audio / mlx
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, text-to-audio (pipeline tag); Music Foundation Models & Representations: music foundation model; model card links an arXiv paper; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2601.10547](https://arxiv.org/abs/2601.10547)
- **Datasets / base models**: unknown / HeartMuLa/HeartMuLa-oss-3B-happy-new-year, HeartMuLa/HeartCodec-oss-20260123
- **Variants in family**: —

#### M4. laion/timestamped-audio-captioning

- **Created / updated**: 2026-12-02 / 2026-12-05
- **Task / library**: audio-text-to-text / transformers
- **Relevance**: 37 pts · Audio Understanding & Reasoning: audio captioning, audio understanding, sound event detection; Music Foundation Models & Representations: music understanding; declares license apache-2.0
- **Adoption signals**: downloads=170 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: TTS-AGI/vocal-bursts-clean-reannotated, laion/improved_synthetic_vocal_burts, laion/whisper-gemini-voice-annotations / OpenMOSS-Team/MOSS-Audio-8B-Thinking
- **Variants in family**: laion/moss-audio-8b-thinking-voice-caption-director-vocal-bursts

#### M5. exalandru/ACE-Step-1.5-XL-SFT-Quantum-MLX

- **Created / updated**: 2026-12-05 / 2026-12-05
- **Task / library**: text-to-audio / mlx
- **Relevance**: 37 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license mit
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Music/acestep-v15-xl-sft, ACE-Music/Ace-Step1.5, ACE-Music/acestep-5Hz-lm-4B
- **Variants in family**: —

#### M6. exalandru/ACE-Step-1.5-XL-Turbo-Quantum-MLX

- **Created / updated**: 2026-12-05 / 2026-12-05
- **Task / library**: text-to-audio / mlx
- **Relevance**: 37 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license mit
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Music/acestep-v15-xl-turbo, ACE-Music/Ace-Step1.5, ACE-Music/acestep-5Hz-lm-4B
- **Variants in family**: —

#### M7. TheStinger/Ilaria_RVC

- **Created / updated**: 2026-11-01 / 2026-12-05
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 21 pts · Speech Generation, Recognition & Dialogue: text-to-speech; Audio Understanding & Reasoning: audio-text; declares license mit
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M8. adventists-ai/DuplexJev-27B

- **Created / updated**: 2026-12-05 / 2026-12-05
- **Task / library**: audio-text-to-text / vllm
- **Relevance**: 19 pts · Audio & Speech Language Models: speech llm; model card links an arXiv paper; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=2 · likes=3 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2610.02638](https://arxiv.org/abs/2610.02638)
- **Datasets / base models**: unknown / Qwen/Qwen3.8-27B, Qwen/Qwen3-ASR-0.6B
- **Variants in family**: —

#### M9. adventists-ai/DuplexJev-32B-Para

- **Created / updated**: 2026-10-08 / 2026-12-05
- **Task / library**: audio-text-to-text / vllm
- **Relevance**: 19 pts · Audio & Speech Language Models: speech llm; model card links an arXiv paper; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=293 · likes=2 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: [arXiv:2610.02638](https://arxiv.org/abs/2610.02638)
- **Datasets / base models**: unknown / adventists-ai/DuplexJev-32B-Turn, Qwen/Qwen3-VL-32B-Instruct, Qwen/Qwen3-ASR-0.6B
- **Variants in family**: —

#### M10. pnnbao-ump/VieNeu-TTS-v3-Turbo

- **Created / updated**: 2026-06-05 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 16 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0; community likes 110
- **Adoption signals**: downloads=2430981 · likes=110 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: pnnbao-ump/VieNeu-TTS-10k-ENVI / unknown
- **Variants in family**: —

#### M11. pnnbao-ump/VieNeu-TTS-v2

- **Created / updated**: 2026-05-06 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 16 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0; community likes 31
- **Adoption signals**: downloads=109794 · likes=31 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: pnnbao-ump/VieNeu-TTS-10k-ENVI / unknown
- **Variants in family**: —

#### M12. stephvax/pocket-tts-onnx

- **Created / updated**: 2026-07-10 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-4.0
- **Adoption signals**: downloads=0 · likes=3 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / kyutai/pocket-tts
- **Variants in family**: —

#### M13. gabrione/pocket-tts-phonemes-multilang

- **Created / updated**: 2026-11-21 / 2026-12-05
- **Task / library**: text-to-speech / pocket-tts
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-4.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / kyutai/pocket-tts
- **Variants in family**: —

#### M14. aiparkmsg/qwen3-tts-12hz-1.7b-base

- **Created / updated**: 2026-12-05 / 2026-12-05
- **Task / library**: text-to-speech / llama.cpp
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M15. cudabenchmarktest/Phosphor

- **Created / updated**: 2026-12-04 / 2026-12-05
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 13 pts · Speech Generation, Recognition & Dialogue: speech-to-speech; declares license other
- **Adoption signals**: downloads=279 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M16. OpenFormosa/BlueMagpie-TTS

- **Created / updated**: 2026-06-22 / 2026-12-05
- **Task / library**: text-to-speech / bluemagpie
- **Relevance**: 12 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license apache-2.0; community likes 30
- **Adoption signals**: downloads=1229 · likes=30 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M17. sulabhkatiyar/indic-tiny-tts-hindi

- **Created / updated**: 2026-10-18 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=1818 · likes=4 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa / unknown
- **Variants in family**: —

#### M18. sulabhkatiyar/indic-tiny-tts-tamil

- **Created / updated**: 2026-10-23 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=942 · likes=4 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa / unknown
- **Variants in family**: —

#### M19. sulabhkatiyar/indic-tiny-tts-telugu

- **Created / updated**: 2026-10-23 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=1177 · likes=3 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa / unknown
- **Variants in family**: —

#### M20. sulabhkatiyar/indic-tiny-tts-bengali

- **Created / updated**: 2026-10-23 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=1238 · likes=2 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa / unknown
- **Variants in family**: —

#### M21. sulabhkatiyar/indic-tiny-tts-malayalam

- **Created / updated**: 2026-10-23 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=596 · likes=1 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa / unknown
- **Variants in family**: —

#### M22. sulabhkatiyar/indic-tiny-tts-english

- **Created / updated**: 2026-11-04 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=1254 · likes=0 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, iAkashPaul/limmits-2024 / unknown
- **Variants in family**: —

#### M23. sulabhkatiyar/indic-tiny-tts-marathi

- **Created / updated**: 2026-11-04 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=488 · likes=0 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa, iAkashPaul/limmits-2024 / unknown
- **Variants in family**: —

#### M24. sulabhkatiyar/indic-tiny-tts-gujarati

- **Created / updated**: 2026-11-02 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=476 · likes=0 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa / unknown
- **Variants in family**: —

#### M25. sulabhkatiyar/indic-tiny-tts-punjabi

- **Created / updated**: 2026-11-02 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=454 · likes=0 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa / unknown
- **Variants in family**: —

#### M26. sulabhkatiyar/indic-tiny-tts-kannada

- **Created / updated**: 2026-11-02 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=408 · likes=0 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa, iAkashPaul/limmits-2024 / unknown
- **Variants in family**: —

#### M27. sulabhkatiyar/indic-tiny-tts-odia

- **Created / updated**: 2026-11-04 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=365 · likes=0 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa / unknown
- **Variants in family**: —

#### M28. sulabhkatiyar/indic-tiny-tts-assamese

- **Created / updated**: 2026-11-04 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-4.0
- **Adoption signals**: downloads=249 · likes=0 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: sulabhkatiyar/indic-tts-mini-24k, sulabhkatiyar/indic-tts-multilingual-prepared, ai4bharat/Rasa / unknown
- **Variants in family**: —

#### M29. huybik/hibiki-zero-vi-full-sft

- **Created / updated**: 2026-07-29 / 2026-12-05
- **Task / library**: audio-to-audio / moshi
- **Relevance**: 9 pts · Speech Generation, Recognition & Dialogue: speech translation; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / kyutai/hibiki-zero-3b-pytorch-bf16
- **Variants in family**: —

#### M30. yuanwu2023/dsh-anime-pet

- **Created / updated**: 2026-11-15 / 2026-12-05
- **Task / library**: text-to-speech / unknown
- **Relevance**: 9 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), automatic speech recognition; declares license other
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

## Research signals

- Audio & Speech Language Models: 1 papers

## Quick scan

| # | Paper | Date | Score | Topics | Code |
|---:|---|---|---:|---|---|
| 1 | [Towards High-performance and Fine-grained SSL Speech Foundation Models Pruning Using Sparsity-Aware Self-Pinching Gates](https://arxiv.org/abs/2611.38714) | 2026-11-28 | 17 | Audio & Speech Language Models | [repo](https://github.com/hanyxu/SASPG-pruning) |

## Paper cards

### 1. Towards High-performance and Fine-grained SSL Speech Foundation Models Pruning Using Sparsity-Aware Self-Pinching Gates

- **Authors**: Haoning Xu, Zhaoqing Li, Youjun Chen, Huimeng Wang, Zengrui Jin, Guinan Li, Jiajun Deng, Chengxi Deng et al.
- **Date / sources**: 2026-11-28 · arxiv, semantic_scholar
- **Relevance**: 17 pts · Audio & Speech Language Models: speech foundation model; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2611.38714) · [PDF](https://arxiv.org/pdf/2611.38714v1) · [Code 1](https://github.com/hanyxu/SASPG-pruning)

This paper presents a scalable speech foundation model compression approach integrating model pruning and parameter update into one cycle. Highly compact sparsity-aware self-pinching gates (SASPG) each containing a single learnable threshold are layer-level tied. They are jointly learned with uncompressed models using either CTC cost for ASR task-specific model pruning, or distillation loss in task-agnostic pruning.…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_
