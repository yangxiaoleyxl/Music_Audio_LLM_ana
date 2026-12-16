# Music / Audio Foundation Model Research Radar — 2026-12-16

> Lookback window: 2026-12-09 to 2026-12-16 · New papers: 16 · New models: 30 · relevant papers/models in window: 49/111 · raw papers/models: 176/376

Sources: arxiv=97 · semantic_scholar=79 · huggingface_models=376

## Hugging Face model signals

> Activity is not research quality; downloads/likes are adoption signals only — model cards, licenses, benchmarks, and linked papers still need manual review.

| # | Model family | Updated | Task | Score | Variants | Downloads | Likes | License |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | [mwalol/realtime1-mini-thinker-W4A16](https://huggingface.co/mwalol/realtime1-mini-thinker-W4A16) | 2026-12-15 | audio-text-to-text | 48 | 1 | 0 | 0 | other |
| 2 | [Serveurperso/ACE-Music-V1-Flash-GGUF](https://huggingface.co/Serveurperso/ACE-Music-V1-Flash-GGUF) | 2026-12-15 | text-to-audio | 46 | 1 | 2608 | 2 | other |
| 3 | [prithivMLmods/realtime1-mini-thinker-GGUF](https://huggingface.co/prithivMLmods/realtime1-mini-thinker-GGUF) | 2026-12-15 | audio-text-to-text | 43 | 2 | 34 | 4 | other |
| 4 | [chainlabs/Minimax-Music3-GGUF](https://huggingface.co/chainlabs/Minimax-Music3-GGUF) | 2026-12-15 | text-to-audio | 42 | 1 | 3669 | 4 | apache-2.0 |
| 5 | [deeflect/realtime1-mini-thinker-mlx-direct3bit](https://huggingface.co/deeflect/realtime1-mini-thinker-mlx-direct3bit) | 2026-12-15 | audio-text-to-text | 39 | 2 | 0 | 0 | other |
| 6 | [theoracleguy/OmniVoice-bf16](https://huggingface.co/theoracleguy/OmniVoice-bf16) | 2026-12-16 | text-to-speech | 35 | 1 | 534 | 1 | other |
| 7 | [theoracleguy/Qwen3-TTS-12Hz-1.7B-Base-bf16](https://huggingface.co/theoracleguy/Qwen3-TTS-12Hz-1.7B-Base-bf16) | 2026-12-16 | text-to-speech | 35 | 1 | 585 | 0 | apache-2.0 |
| 8 | [theoracleguy/Chatterbox-Multilingual-pt-br-MLX](https://huggingface.co/theoracleguy/Chatterbox-Multilingual-pt-br-MLX) | 2026-12-16 | text-to-speech | 33 | 1 | 268 | 0 | mit |
| 9 | [theoracleguy/maya2-native-mlx-8bit](https://huggingface.co/theoracleguy/maya2-native-mlx-8bit) | 2026-12-16 | text-to-speech | 33 | 2 | 32 | 0 | apache-2.0 |
| 10 | [HoppouAI/ACE-Music-v1-Flash-LM-HoppouAI-LoRA](https://huggingface.co/HoppouAI/ACE-Music-v1-Flash-LM-HoppouAI-LoRA) | 2026-12-15 | text-to-audio | 32 | 1 | 0 | 7 | other |
| 11 | [RetentionLabs/PolyPlex-16B-CJKE](https://huggingface.co/RetentionLabs/PolyPlex-16B-CJKE) | 2026-12-16 | audio-to-audio | 29 | 1 | 0 | 0 | other |
| 12 | [vanch007/Realtime1-Mini-Thinker-Uncensored-MLX-6bit-MTP](https://huggingface.co/vanch007/Realtime1-Mini-Thinker-Uncensored-MLX-6bit-MTP) | 2026-12-16 | audio-text-to-text | 29 | 1 | 0 | 0 | other |
| 13 | [edwixx/realtime1-nano-0.9b-omni](https://huggingface.co/edwixx/realtime1-nano-0.9b-omni) | 2026-12-16 | audio-text-to-text | 29 | 1 | 0 | 0 | other |
| 14 | [JoaoZaokk/Realtime1-Mini-Thinker-Abliterated-W4A16](https://huggingface.co/JoaoZaokk/Realtime1-Mini-Thinker-Abliterated-W4A16) | 2026-12-15 | audio-text-to-text | 29 | 2 | 0 | 0 | other |
| 15 | [Harsha001/Haru-4B-ROCmFPX](https://huggingface.co/Harsha001/Haru-4B-ROCmFPX) | 2026-12-16 | audio-to-audio | 27 | 1 | 2138 | 0 | apache-2.0 |
| 16 | [theoracleguy/MOSS-TTS-Local-Transformer-v1.5-4bit](https://huggingface.co/theoracleguy/MOSS-TTS-Local-Transformer-v1.5-4bit) | 2026-12-16 | text-to-speech | 25 | 1 | 498 | 0 | apache-2.0 |
| 17 | [themohal/saraiki-vits-tts](https://huggingface.co/themohal/saraiki-vits-tts) | 2026-12-16 | text-to-speech | 25 | 1 | 67 | 0 | cc-by-nc-4.0 |
| 18 | [HojoAI/Hojo-TTS-Light-V2](https://huggingface.co/HojoAI/Hojo-TTS-Light-V2) | 2026-12-16 | text-to-speech | 25 | 1 | 60 | 0 | apache-2.0 |
| 19 | [themohal/saraiki-speecht5](https://huggingface.co/themohal/saraiki-speecht5) | 2026-12-16 | text-to-speech | 25 | 1 | 29 | 0 | cc-by-nc-4.0 |
| 20 | [ExclusiveMoviesOfficial/KasbahTTS-V0](https://huggingface.co/ExclusiveMoviesOfficial/KasbahTTS-V0) | 2026-12-16 | text-to-speech | 25 | 1 | 28 | 0 | mit |
| 21 | [audio-cpp/audio.cpp-gguf](https://huggingface.co/audio-cpp/audio.cpp-gguf) | 2026-12-16 | text-to-speech | 24 | 1 | 11345593 | 372 | other |
| 22 | [theoracleguy/VoxCPM2-bf16](https://huggingface.co/theoracleguy/VoxCPM2-bf16) | 2026-12-16 | text-to-speech | 23 | 3 | 748 | 0 | apache-2.0 |
| 23 | [theoracleguy/chatterbox-multilingual-v3](https://huggingface.co/theoracleguy/chatterbox-multilingual-v3) | 2026-12-16 | text-to-speech | 23 | 1 | 353 | 0 | mit |
| 24 | [theoracleguy/maya2-native](https://huggingface.co/theoracleguy/maya2-native) | 2026-12-16 | text-to-speech | 23 | 1 | 30 | 0 | apache-2.0 |
| 25 | [themohal/lfm2.5-audio-saraiki](https://huggingface.co/themohal/lfm2.5-audio-saraiki) | 2026-12-16 | audio-to-audio | 22 | 1 | 0 | 0 | unknown |
| 26 | [Athspi-ai/aitranslate](https://huggingface.co/Athspi-ai/aitranslate) | 2026-12-16 | audio-to-audio | 21 | 1 | 0 | 1 | cc-by-nc-4.0 |
| 27 | [HalfModest/sonadra-models](https://huggingface.co/HalfModest/sonadra-models) | 2026-12-16 | text-to-speech | 17 | 1 | 17 | 0 | other |
| 28 | [Nice0o0/RWKV7-G1n-2.9B-L2-FullDuplex](https://huggingface.co/Nice0o0/RWKV7-G1n-2.9B-L2-FullDuplex) | 2026-12-16 | audio-text-to-text | 17 | 1 | 0 | 0 | apache-2.0 |
| 29 | [GTKING/yonko-tts-0.6b-ta-en-tanglish-emo](https://huggingface.co/GTKING/yonko-tts-0.6b-ta-en-tanglish-emo) | 2026-12-16 | text-to-speech | 15 | 1 | 0 | 1 | apache-2.0 |
| 30 | [spinningmelon/eight-voices-zh-en](https://huggingface.co/spinningmelon/eight-voices-zh-en) | 2026-12-16 | text-to-speech | 15 | 1 | 0 | 0 | other |

### Model cards

#### M1. mwalol/realtime1-mini-thinker-W4A16

- **Created / updated**: 2026-12-15 / 2026-12-15
- **Task / library**: audio-text-to-text / unknown
- **Relevance**: 48 pts · Audio & Speech Language Models: audio language model, audio-language model; Audio Understanding & Reasoning: audio reasoning, audio understanding, audio-text (pipeline tag); Speech Generation, Recognition & Dialogue: speech synthesis; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/realtime1-mini-thinker, Qwen/Qwen3.5-35B-A3B, Qwen/Qwen3-Omni-30B-A3B-Captioner
- **Variants in family**: —

#### M2. Serveurperso/ACE-Music-V1-Flash-GGUF

- **Created / updated**: 2026-12-14 / 2026-12-15
- **Task / library**: text-to-audio / unknown
- **Relevance**: 46 pts · Generative Music & Audio: text-to-music, text to music, music generation; Music Foundation Models & Representations: music understanding; declares license other
- **Adoption signals**: downloads=2608 · likes=2 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Music/ACE-Music-V1-Flash, m-a-p/SheetSage2, m-a-p/MERT-v2-FullSong, romananderson/ACE-Music-V1-Flash-utils
- **Variants in family**: —

#### M3. prithivMLmods/realtime1-mini-thinker-GGUF

- **Created / updated**: 2026-12-15 / 2026-12-15
- **Task / library**: audio-text-to-text / transformers
- **Relevance**: 43 pts · Audio & Speech Language Models: audio language model, audio-language model; Audio Understanding & Reasoning: audio reasoning, audio-text (pipeline tag); declares license other
- **Adoption signals**: downloads=34 · likes=4 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/realtime1-mini-thinker
- **Variants in family**: prithivMLmods/realtime1-mini-thinker-NVFP4

#### M4. chainlabs/Minimax-Music3-GGUF

- **Created / updated**: 2026-09-11 / 2026-12-15
- **Task / library**: text-to-audio / unknown
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license apache-2.0
- **Adoption signals**: downloads=3669 · likes=4 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / MiniMaxAI/MiniMax-Music3
- **Variants in family**: —

#### M5. deeflect/realtime1-mini-thinker-mlx-direct3bit

- **Created / updated**: 2026-12-15 / 2026-12-15
- **Task / library**: audio-text-to-text / mlx
- **Relevance**: 39 pts · Audio & Speech Language Models: audio language model, audio-language model; Speech Generation, Recognition & Dialogue: speech-to-speech; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/realtime1-mini-thinker
- **Variants in family**: deeflect/realtime1-mini-thinker-mlx-direct25bit

#### M6. theoracleguy/OmniVoice-bf16

- **Created / updated**: 2026-04-16 / 2026-12-16
- **Task / library**: text-to-speech / mlx-audio
- **Relevance**: 35 pts · Speech Generation, Recognition & Dialogue: speech generation, speech synthesis, text-to-speech (pipeline tag); model card links an arXiv paper; declares license other
- **Adoption signals**: downloads=534 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2604.00688](https://arxiv.org/abs/2604.00688)
- **Datasets / base models**: unknown / k2-fsa/OmniVoice
- **Variants in family**: —

#### M7. theoracleguy/Qwen3-TTS-12Hz-1.7B-Base-bf16

- **Created / updated**: 2026-08-30 / 2026-12-16
- **Task / library**: text-to-speech / mlx-audio
- **Relevance**: 35 pts · Speech Generation, Recognition & Dialogue: speech generation, speech synthesis, text-to-speech (pipeline tag); model card links an arXiv paper; declares license apache-2.0
- **Adoption signals**: downloads=585 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2601.15621](https://arxiv.org/abs/2601.15621)
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-1.7B-Base
- **Variants in family**: —

#### M8. theoracleguy/Chatterbox-Multilingual-pt-br-MLX

- **Created / updated**: 2026-10-25 / 2026-12-16
- **Task / library**: text-to-speech / mlx-audio
- **Relevance**: 33 pts · Speech Generation, Recognition & Dialogue: speech generation, speech synthesis, text-to-speech (pipeline tag); declares license mit
- **Adoption signals**: downloads=268 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / ResembleAI/Chatterbox-Multilingual-pt-br
- **Variants in family**: —

#### M9. theoracleguy/maya2-native-mlx-8bit

- **Created / updated**: 2026-12-14 / 2026-12-16
- **Task / library**: text-to-speech / mlx-audio
- **Relevance**: 33 pts · Speech Generation, Recognition & Dialogue: speech generation, speech synthesis, text-to-speech (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=32 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / maya-research/maya2-native
- **Variants in family**: theoracleguy/Maya2-Native-GGUF

#### M10. HoppouAI/ACE-Music-v1-Flash-LM-HoppouAI-LoRA

- **Created / updated**: 2026-12-13 / 2026-12-15
- **Task / library**: text-to-audio / ace-music
- **Relevance**: 32 pts · Generative Music & Audio: text-to-music, text to music, text-to-audio (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=7 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Music/ACE-Music-V1-Flash
- **Variants in family**: —

#### M11. RetentionLabs/PolyPlex-16B-CJKE

- **Created / updated**: 2026-10-24 / 2026-12-16
- **Task / library**: audio-to-audio / transformers
- **Relevance**: 29 pts · Speech Generation, Recognition & Dialogue: speech-to-speech, full duplex speech; model card links an arXiv paper; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2410.00037](https://arxiv.org/abs/2410.00037) · [arXiv:2602.06053](https://arxiv.org/abs/2602.06053) · [arXiv:2506.02979](https://arxiv.org/abs/2506.02979) · [arXiv:2604.23295](https://arxiv.org/abs/2604.23295) · [arXiv:2505.09388](https://arxiv.org/abs/2505.09388) · [arXiv:2509.25149](https://arxiv.org/abs/2509.25149) · [arXiv:2505.02214](https://arxiv.org/abs/2505.02214)
- **Datasets / base models**: unknown / nvidia/personaplex-7b-v1, Qwen/Qwen3-8B
- **Variants in family**: —

#### M12. vanch007/Realtime1-Mini-Thinker-Uncensored-MLX-6bit-MTP

- **Created / updated**: 2026-12-16 / 2026-12-16
- **Task / library**: audio-text-to-text / mlx
- **Relevance**: 29 pts · Audio & Speech Language Models: audio language model, audio-language model; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/realtime1-mini-thinker
- **Variants in family**: —

#### M13. edwixx/realtime1-nano-0.9b-omni

- **Created / updated**: 2026-12-16 / 2026-12-16
- **Task / library**: audio-text-to-text / unknown
- **Relevance**: 29 pts · Audio & Speech Language Models: audio language model, audio-language model; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3.5-0.8B
- **Variants in family**: —

#### M14. JoaoZaokk/Realtime1-Mini-Thinker-Abliterated-W4A16

- **Created / updated**: 2026-12-15 / 2026-12-15
- **Task / library**: audio-text-to-text / unknown
- **Relevance**: 29 pts · Audio & Speech Language Models: audio language model, audio-language model; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/realtime1-mini-thinker
- **Variants in family**: JoaoZaokk/Realtime1-Mini-Thinker-W4A16

#### M15. Harsha001/Haru-4B-ROCmFPX

- **Created / updated**: 2026-11-18 / 2026-12-16
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 27 pts · Speech Generation, Recognition & Dialogue: speech-to-speech, full duplex speech; declares license apache-2.0
- **Adoption signals**: downloads=2138 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / higurashi-ai/Haru-4B
- **Variants in family**: —

#### M16. theoracleguy/MOSS-TTS-Local-Transformer-v1.5-4bit

- **Created / updated**: 2026-09-02 / 2026-12-16
- **Task / library**: text-to-speech / mlx
- **Relevance**: 25 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license apache-2.0
- **Adoption signals**: downloads=498 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2603.18090](https://arxiv.org/abs/2603.18090)
- **Datasets / base models**: unknown / OpenMOSS-Team/MOSS-TTS-Local-Transformer-v1.5
- **Variants in family**: —

#### M17. themohal/saraiki-vits-tts

- **Created / updated**: 2026-10-31 / 2026-12-16
- **Task / library**: text-to-speech / transformers
- **Relevance**: 25 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=67 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / gated
- **Related papers**: —
- **Datasets / base models**: themohal/saraiki-s2s-dataset / facebook/mms-tts-urd-script_arabic
- **Variants in family**: —

#### M18. HojoAI/Hojo-TTS-Light-V2

- **Created / updated**: 2026-12-11 / 2026-12-16
- **Task / library**: text-to-speech / unknown
- **Relevance**: 25 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license apache-2.0
- **Adoption signals**: downloads=60 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2612.20795](https://arxiv.org/abs/2612.20795)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M19. themohal/saraiki-speecht5

- **Created / updated**: 2026-09-19 / 2026-12-16
- **Task / library**: text-to-speech / transformers
- **Relevance**: 25 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=29 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / gated
- **Related papers**: —
- **Datasets / base models**: themohal/saraiki-s2s-dataset / microsoft/speecht5_tts
- **Variants in family**: —

#### M20. ExclusiveMoviesOfficial/KasbahTTS-V0

- **Created / updated**: 2026-12-06 / 2026-12-16
- **Task / library**: text-to-speech / f5-tts
- **Relevance**: 25 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license mit
- **Adoption signals**: downloads=28 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: [arXiv:2601.13802](https://arxiv.org/abs/2601.13802)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M21. audio-cpp/audio.cpp-gguf

- **Created / updated**: 2026-07-14 / 2026-12-16
- **Task / library**: text-to-speech / audio.cpp
- **Relevance**: 24 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), automatic speech recognition; declares license other; community likes 372
- **Adoption signals**: downloads=11345593 · likes=372 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / myned-ai/pocket-tts-greek, KittenML/kitten-tts-2-mini, KittenML/kitten-tts-mini-0.8, ASLP-lab/YingMusic-Singer-Plus, Ekam/Libra-TTS
- **Variants in family**: —

#### M22. theoracleguy/VoxCPM2-bf16

- **Created / updated**: 2026-10-25 / 2026-12-16
- **Task / library**: text-to-speech / mlx-audio
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=748 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / openbmb/VoxCPM2
- **Variants in family**: theoracleguy/VoxCPM2-8bit, theoracleguy/VoxCPM2-4bit

#### M23. theoracleguy/chatterbox-multilingual-v3

- **Created / updated**: 2026-10-25 / 2026-12-16
- **Task / library**: text-to-speech / mlx-audio
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; declares license mit
- **Adoption signals**: downloads=353 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / ResembleAI/chatterbox
- **Variants in family**: —

#### M24. theoracleguy/maya2-native

- **Created / updated**: 2026-12-14 / 2026-12-16
- **Task / library**: text-to-speech / unknown
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=30 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-1.7B-Base
- **Variants in family**: —

#### M25. themohal/lfm2.5-audio-saraiki

- **Created / updated**: 2026-11-01 / 2026-12-16
- **Task / library**: audio-to-audio / liquid-audio
- **Relevance**: 22 pts · Speech Generation, Recognition & Dialogue: text-to-speech, speech-to-speech
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: unknown / gated
- **Related papers**: —
- **Datasets / base models**: themohal/saraiki-s2s-dataset / LiquidAI/LFM2.5-Audio-1.5B
- **Variants in family**: —

#### M26. Athspi-ai/aitranslate

- **Created / updated**: 2026-12-16 / 2026-12-16
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 21 pts · Speech Generation, Recognition & Dialogue: speech translation, speech-to-speech; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M27. HalfModest/sonadra-models

- **Created / updated**: 2026-12-15 / 2026-12-16
- **Task / library**: text-to-speech / unknown
- **Relevance**: 17 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag); declares license other
- **Adoption signals**: downloads=17 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M28. Nice0o0/RWKV7-G1n-2.9B-L2-FullDuplex

- **Created / updated**: 2026-12-16 / 2026-12-16
- **Task / library**: audio-text-to-text / rwkv
- **Relevance**: 17 pts · Speech Generation, Recognition & Dialogue: full duplex speech; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M29. GTKING/yonko-tts-0.6b-ta-en-tanglish-emo

- **Created / updated**: 2026-12-15 / 2026-12-16
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-0.6B-Base
- **Variants in family**: —

#### M30. spinningmelon/eight-voices-zh-en

- **Created / updated**: 2026-12-16 / 2026-12-16
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / BreezeBlue/Breeze-TTS-2
- **Variants in family**: —

## Research signals

- Speech Generation, Recognition & Dialogue: 8 papers
- Audio & Speech Language Models: 3 papers
- Evaluation, Alignment, Safety & Copyright: 2 papers
- Generative Music & Audio: 1 papers
- Music Foundation Models & Representations: 1 papers
- Audio Understanding & Reasoning: 1 papers

## Quick scan

| # | Paper | Date | Score | Topics | Code |
|---:|---|---|---:|---|---|
| 1 | [Development and Evaluation of a Bilingual Speech Translation and Text-to-Speech Mobile Application](https://www.semanticscholar.org/paper/3ce6607bd78fe424140f1f33da7f608ed6c9a5c5) | 2026-12-14 | 25 | Speech Generation, Recognition & Dialogue | — |
| 2 | [Bridge-Duplex: Bridging Semantic and Generative Streams for Full-Duplex Speech-to-Speech Dialogue](https://arxiv.org/abs/2612.23558) | 2026-12-15 | 22 | Speech Generation, Recognition & Dialogue | — |
| 3 | [HAVE: A Hierarchical and Fine-Grained Evaluation Framework for Text-to-Audio-Visual Generation](https://arxiv.org/abs/2612.24030) | 2026-12-15 | 16 | Generative Music & Audio | [repo](https://github.com/scn-00/HAVE) |
| 4 | [AASIST4: A Large-Scale Study of Speech Deepfake Detection across Foundation Models, Data and Benchmarks](https://arxiv.org/abs/2612.23279) | 2026-12-14 | 15 | Evaluation, Alignment, Safety & Copyright | [repo](https://github.com/lab260ai/AASIST4) |
| 5 | [Encoded but Not Express: Probing Subtle Speech-Conditioned Emotion in Large Audio Language Models](https://arxiv.org/abs/2612.21820) | 2026-12-14 | 13 | Audio & Speech Language Models | — |
| 6 | [BAEmpEval: A Framework for Probing Large Audio Language Models on Multidimensional Empathetic Response Assessment](https://arxiv.org/abs/2612.21810) | 2026-12-14 | 13 | Audio & Speech Language Models | — |
| 7 | [Voice Cloning-Based Data Augmentation for Speaker Recognition](https://www.semanticscholar.org/paper/dd965f9f55000e9aaed8c0f07e6819016ae6b29a) | 2026-12-13 | 12 | Speech Generation, Recognition & Dialogue | — |
| 8 | [Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry](https://arxiv.org/abs/2612.25128) | 2026-12-15 | 8 | Audio & Speech Language Models | [repo](https://github.com/Haochen-Luo/pitch-rope) |
| 9 | [Small Enough for One Core: Multilingual Streaming TTS with 4.6M Parameters](https://arxiv.org/abs/2612.24460) | 2026-12-15 | 6 | Speech Generation, Recognition & Dialogue | [repo](https://github.com/andrijaster/small_tts) |
| 10 | [Pseudo Label Refining for Semi-supervised Automatic Speech Recognition](https://www.semanticscholar.org/paper/bbceb8795749161fead34d322d81d6fc555dfad2) | 2026-12-13 | 6 | Speech Generation, Recognition & Dialogue | — |
| 11 | [Learning Spectrally Expressive Music Representations through Frequency-Dependent and Structure-Preserving Spectrogram Modeling](https://arxiv.org/abs/2612.20515) | 2026-12-13 | 6 | Music Foundation Models & Representations | — |
| 12 | [LISTEN: A General Listwise Speech Reward Model with Test-Time Position Debiasing](https://arxiv.org/abs/2612.20609) | 2026-12-13 | 6 | Speech Generation, Recognition & Dialogue | — |
| 13 | [Proving Synthetic Fraud: Electronic Evidence Standards for AI-Enabled Banking Crime in Indonesia, India, the United States, and the United Kingdom](https://www.semanticscholar.org/paper/fe874b287c08f77ead85b7563223009e3ea33771) | 2026-12-12 | 6 | Speech Generation, Recognition & Dialogue | — |
| 14 | [Analysis of Automatic Speech Recognition of Arabic Speech Produced by Individuals with Down Syndrome](https://www.semanticscholar.org/paper/bc233b63b1d978167711fd36660c77440911a1b4) | 2026-12-11 | 6 | Speech Generation, Recognition & Dialogue | — |
| 15 | [One Detector Can Catch Them All: Unified On-device AI Audio Detection](https://arxiv.org/abs/2612.19189) | 2026-12-10 | 6 | Evaluation, Alignment, Safety & Copyright | — |
| 16 | [Event-Aware AGN-Net: Learning Which Graph Updates Can Be Skipped in Streaming Respiratory Sound Event Detection](https://www.semanticscholar.org/paper/bb5eecb38b61e9f91c8a73d991ace38a87ca54d8) | 2026-12-09 | 6 | Audio Understanding & Reasoning | — |

## Paper cards

### 1. Development and Evaluation of a Bilingual Speech Translation and Text-to-Speech Mobile Application

- **Authors**: K. Y. Obiwusi, Y. O. Olatunde, G. K. Afolabi-Yusuf, Muhammed Besiru Jibrin, O. Adebayo, Aminat A. Oladipo-Tanimowo, Faruq Omoniyi Uthman, Nurudeen Adefajo et al.
- **Date / sources**: 2026-12-14 · semantic_scholar
- **Relevance**: 25 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech, automatic speech recognition
- **Links**: [Paper](https://www.semanticscholar.org/paper/3ce6607bd78fe424140f1f33da7f608ed6c9a5c5)

Language barriers and a lack of speech and translation technologies continue to hinder communication between multilingual communities. The aim of this study was to design and test a bilingual mobile application that translates speech from Yoruba to English and vice versa with the aid of automatic speech recognition (ASR), neural machine translation (NMT) and speech synthesis in the Flutter framework. Speech…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 2. Bridge-Duplex: Bridging Semantic and Generative Streams for Full-Duplex Speech-to-Speech Dialogue

- **Authors**: Deok-Hyeon Cho, Hyung-Seok Oh, Jun-Hak Yun, Seung-Bin Kim, Max Morrison, Seong-Whan Lee
- **Date / sources**: 2026-12-15 · arxiv
- **Relevance**: 22 pts · Speech Generation, Recognition & Dialogue: speech-to-speech, speech dialogue
- **Links**: [Paper](https://arxiv.org/abs/2612.23558) · [PDF](https://arxiv.org/pdf/2612.23558v1)

Full-duplex speech-to-speech (S2S) dialogue requires dialogue-level semantic processing to remain coordinated with continuous frame-wise generation as conversational evidence evolves. Existing systems increasingly make semantic computation explicit, but how semantic state should persist, inform ongoing generation, and be updated throughout dialogue remains underexplored. We propose Bridge-Duplex, a persistent…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 3. HAVE: A Hierarchical and Fine-Grained Evaluation Framework for Text-to-Audio-Visual Generation

- **Authors**: Chunnan Shang, Xue Yang, Wenjie Zhou, Yuanyang Li, Jianshan Zhao, Pengfei Zhang, En Lin, Haijun Li et al.
- **Date / sources**: 2026-12-15 · arxiv
- **Relevance**: 16 pts · Generative Music & Audio: text-to-audio; has open-source code link
- **Links**: [Paper](https://arxiv.org/abs/2612.24030) · [PDF](https://arxiv.org/pdf/2612.24030v1) · [Code 1](https://github.com/scn-00/HAVE)

Recent advances in text-to-audio-visual (T2AV) synthesis introduce complex cross-modal dependencies, making T2AV evaluation more challenging than video-only evaluation. Existing approaches tend to emphasize either specialized evaluation scenarios with limited generalizability or general-purpose assessment with insufficient capability-level decomposition, where multiple distinct capabilities are subsumed under broad…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 4. AASIST4: A Large-Scale Study of Speech Deepfake Detection across Foundation Models, Data and Benchmarks

- **Authors**: Kirill Borodin, Maxim Maslov, Vasilii Kudryavtsev, German Berezin, Ksenia Lysikova, Nikita Vasiliev, Ivan Viakhirev, Grach Mkrtchian
- **Date / sources**: 2026-12-14 · arxiv, semantic_scholar
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: speech deepfake; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.23279) · [PDF](https://arxiv.org/pdf/2612.23279v1) · [Code 1](https://github.com/lab260ai/AASIST4)

Speech deepfake detectors that look solved on their own benchmark break down on audio from new generators, languages and channels, which is exactly where they are needed. We present AASIST4, a speech deepfake detector that generalises: a W2V-BERT 2.0 front-end with a scaled, deeper AASIST graph back-end, trained on 26,000 hours from 42 corpora in more than 40 languages. We evaluate it on 15 public test benchmarks,…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 5. Encoded but Not Express: Probing Subtle Speech-Conditioned Emotion in Large Audio Language Models

- **Authors**: Jingxi Liang, Pengze Guo, Zhiwen Xie, Qifeng Wang, Yujia Huo, Derek F. Wong
- **Date / sources**: 2026-12-14 · arxiv, semantic_scholar
- **Relevance**: 13 pts · Audio & Speech Language Models: audio language model; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.21820) · [PDF](https://arxiv.org/pdf/2612.21820v1)

Large Audio Language Models (LALMs) are increasingly used for speech understanding, yet it remains unclear whether they meaningfully utilize subtle speech-conditioned emotional cues beyond coarse acted emotions. In this work, we investigate whether the evaluated LALMs exhibit measurable sensitivity to fine-grained emotional variation in speech through controlled perturbation experiments, fine-grained emotion…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 6. BAEmpEval: A Framework for Probing Large Audio Language Models on Multidimensional Empathetic Response Assessment

- **Authors**: Jingxi Liang, Pengze Guo, Zhiwen Xie, Qifeng Wang, Yujia Huo, Derek F. Wong
- **Date / sources**: 2026-12-14 · arxiv, semantic_scholar
- **Relevance**: 13 pts · Audio & Speech Language Models: audio language model; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.21810) · [PDF](https://arxiv.org/pdf/2612.21810v1)

Large Audio Language Models (LALMs) are increasingly applied in affective and conversational AI, yet their ability to align with human empathetic judgments in spoken dialogue remains poorly understood. We introduce BAEmpEval, a multimodal evaluation framework for analyzing empathetic response judgment in instruction-following LALMs under subjective conversational settings. The framework contains 5,436 dialogue pairs…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 7. Voice Cloning-Based Data Augmentation for Speaker Recognition

- **Authors**: Ze-Zhong Jin, Xiao-Yu Wang, Ziyang Luo
- **Date / sources**: 2026-12-13 · semantic_scholar
- **Relevance**: 12 pts · Speech Generation, Recognition & Dialogue: voice cloning
- **Links**: [Paper](https://www.semanticscholar.org/paper/dd965f9f55000e9aaed8c0f07e6819016ae6b29a) · [PDF](https://doi.org/10.1145/3862739.3863362)

No abstract

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 8. Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry

- **Authors**: Haochen Luo Qi Liu
- **Date / sources**: 2026-12-15 · arxiv
- **Relevance**: 8 pts · Audio & Speech Language Models: audio language model; has open-source code link
- **Links**: [Paper](https://arxiv.org/abs/2612.25128) · [PDF](https://arxiv.org/pdf/2612.25128v1) · [Code 1](https://github.com/Haochen-Luo/pitch-rope)

Audio language models can now name single musical notes and tell which of two notes is higher. Yet their relative pitch, the intervals and chords that make up melody and harmony, lags far behind. We argue that the bottleneck is structural: audio tokens do not expose the translation symmetry of log-frequency pitch. We introduce Pitch-RoPE, a lightweight side stream that brings rotary position embeddings (RoPE) to…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 9. Small Enough for One Core: Multilingual Streaming TTS with 4.6M Parameters

- **Authors**: Andrija Petrović, Boris Delibašić, Miloš Milićević, Vasilije Todorović
- **Date / sources**: 2026-12-15 · arxiv
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: speech synthesis; has open-source code link
- **Links**: [Paper](https://arxiv.org/abs/2612.24460) · [PDF](https://arxiv.org/pdf/2612.24460v1) · [Code 1](https://github.com/andrijaster/small_tts)

Speech synthesisers that cover many languages and clone voices have hundreds of millions of parameters and need a graphics card; those of a few million run on a processor but serve one language each. We build one model of 4.6 million parameters that speaks eight languages as text arrives, on one processor core. First, voice and language enter the network as separate lookup tables, so that a voice recorded in one…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 10. Pseudo Label Refining for Semi-supervised Automatic Speech Recognition

- **Authors**: Ze-Zhong Jin, Xiao-Yu Wang, Ziyang Luo
- **Date / sources**: 2026-12-13 · semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: automatic speech recognition
- **Links**: [Paper](https://www.semanticscholar.org/paper/bbceb8795749161fead34d322d81d6fc555dfad2) · [PDF](https://doi.org/10.1145/3862739.3863361)

No abstract

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 11. Learning Spectrally Expressive Music Representations through Frequency-Dependent and Structure-Preserving Spectrogram Modeling

- **Authors**: Fei Shi, Weiping Tu, Yuhong Yang, Huiyu Zhang, Yang Yang
- **Date / sources**: 2026-12-13 · arxiv, semantic_scholar
- **Relevance**: 6 pts · Music Foundation Models & Representations: music representation learning; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.20515) · [PDF](https://arxiv.org/pdf/2612.20515v1)

Music representation learning is fundamental to both music compression and generation. However, existing neural representations often fail to adequately reflect the non-uniform distribution of musical information across frequency and to preserve fine-grained time-frequency structures, limiting spectral fidelity and the exploitation of spectral organization in generative modeling. We propose a music representation…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 12. LISTEN: A General Listwise Speech Reward Model with Test-Time Position Debiasing

- **Authors**: Songcheng Xu, Yunzhe Hao, Hao Gu, Jun Yuan, Zhengkun Tian, Xiaocheng Yang, Jinkun Chen, Ye Bai et al.
- **Date / sources**: 2026-12-13 · arxiv, semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: text-to-speech; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.20609) · [PDF](https://arxiv.org/pdf/2612.20609v1)

Evaluating synthesized speech is a key bottleneck for Text-to-Speech (TTS) systems, as WER and Speaker Similarity have largely plateaued. The central challenge is judging higher-order expressiveness such as prosody, emotion, and naturalness. Human listening tests are accurate but labor-intensive and costly, limiting scalability; MOS predictors output an uninterpretable scalar per clip. Proprietary multimodal LLMs…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 13. Proving Synthetic Fraud: Electronic Evidence Standards for AI-Enabled Banking Crime in Indonesia, India, the United States, and the United Kingdom

- **Authors**: Pushkar Sejwal, Meenu Gupta
- **Date / sources**: 2026-12-12 · semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: voice cloning
- **Links**: [Paper](https://www.semanticscholar.org/paper/fe874b287c08f77ead85b7563223009e3ea33771) · [PDF](https://journal.unnes.ac.id/journals/ulj/article/download/65490/12519)

AI-enabled banking fraud, such as voice cloning and deepfake video calls, produces electronic records that look genuine but may record events that never happened. This article examines whether the electronic evidence rules of Indonesia, India, the United States (federal law), and the United Kingdom (England and Wales) can deal with such records, and argues that existing fraud offences are of limited use unless…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 14. Analysis of Automatic Speech Recognition of Arabic Speech Produced by Individuals with Down Syndrome

- **Authors**: I. Emara, Maha Hamed
- **Date / sources**: 2026-12-11 · semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: automatic speech recognition
- **Links**: [Paper](https://www.semanticscholar.org/paper/bc233b63b1d978167711fd36660c77440911a1b4) · [PDF](https://www.mdpi.com/2226-471X/11/12/260/pdf)

This study investigates the phonological features associated with Down syndrome (DS) that are likely to affect automatic speech recognition (ASR) accuracy. It also assesses the effectiveness of ChatGPT 4.o as a post-processing tool for improving the accuracy of ASR-generated transcripts. A three-hour dataset of spontaneous Egyptian Arabic speech from eight participants with Down syndrome was first analyzed to…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 15. One Detector Can Catch Them All: Unified On-device AI Audio Detection

- **Authors**: Stanley Wu, Jean-Philippe Monteuuis, Cong Chen, Jonathan Petit
- **Date / sources**: 2026-12-10 · arxiv, semantic_scholar
- **Relevance**: 6 pts · Evaluation, Alignment, Safety & Copyright: audio benchmark; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.19189) · [PDF](https://arxiv.org/pdf/2612.19189v1)

Today, AI audio can be used maliciously at low cost, from deepfake calls (voice), to streaming fraud, and even to fake emergency scenarios. In response, we need the ability to detect AI-generated audio content. However, adoption of AI audio detectors has been sparse largely due to three limitations: 1) existing detectors are specialized for certain types of AI audio (e.g., voice-only), which do not scale when…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 16. Event-Aware AGN-Net: Learning Which Graph Updates Can Be Skipped in Streaming Respiratory Sound Event Detection

- **Authors**: Md. Redwan Islam
- **Date / sources**: 2026-12-09 · semantic_scholar
- **Relevance**: 6 pts · Audio Understanding & Reasoning: sound event detection
- **Links**: [Paper](https://www.semanticscholar.org/paper/bb5eecb38b61e9f91c8a73d991ace38a87ca54d8) · [PDF](https://www.mdpi.com/1999-4893/19/12/1093/pdf)

Continuous auscultation needs streaming detectors that observe all audio without recomputing expensive internal representations at every step. Existing selective-update methods skip work based on input or representation change or on learned gates, but none estimates which skipped updates matter. We train a lightweight controller on a counterfactual skip-harm utility, the change in the model’s output when a region’s…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_
