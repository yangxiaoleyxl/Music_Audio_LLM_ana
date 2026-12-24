# Music / Audio Foundation Model Research Radar — 2026-12-24

> Lookback window: 2026-12-17 to 2026-12-24 · New papers: 10 · New models: 30 · relevant papers/models in window: 48/79 · raw papers/models: 167/377

Sources: arxiv=91 · semantic_scholar=76 · huggingface_models=377

## Hugging Face model signals

> Activity is not research quality; downloads/likes are adoption signals only — model cards, licenses, benchmarks, and linked papers still need manual review.

| # | Model family | Updated | Task | Score | Variants | Downloads | Likes | License |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | [goldhub/YuE2-RS-FTW-4.6B](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B) | 2026-12-24 | text-to-audio | 43 | 4 | 161831 | 486 | cc-by-nc-sa-4.0 |
| 2 | [zenlm/zen-musician](https://huggingface.co/zenlm/zen-musician) | 2026-12-24 | text-to-audio | 43 | 1 | 20 | 11 | apache-2.0 |
| 3 | [HxT9/MOSS-Music-8B-Instruct-Q8_0](https://huggingface.co/HxT9/MOSS-Music-8B-Instruct-Q8_0) | 2026-12-24 | audio-text-to-text | 35 | 1 | 0 | 0 | apache-2.0 |
| 4 | [audio-cpp/audio.cpp-gguf](https://huggingface.co/audio-cpp/audio.cpp-gguf) | 2026-12-24 | text-to-speech | 24 | 1 | 12182478 | 395 | other |
| 5 | [zenlm/zen3-tts-custom-voice](https://huggingface.co/zenlm/zen3-tts-custom-voice) | 2026-12-24 | text-to-speech | 23 | 1 | 55 | 1 | apache-2.0 |
| 6 | [zenlm/zen3-tts](https://huggingface.co/zenlm/zen3-tts) | 2026-12-24 | text-to-speech | 23 | 1 | 8 | 0 | apache-2.0 |
| 7 | [MHkhan50/voiceguard-wavlm-l6-mlp](https://huggingface.co/MHkhan50/voiceguard-wavlm-l6-mlp) | 2026-12-24 | audio-classification | 19 | 1 | 41 | 2 | mit |
| 8 | [thetemirbolatov/kora-v2](https://huggingface.co/thetemirbolatov/kora-v2) | 2026-12-24 | audio-classification | 17 | 1 | 175 | 1 | apache-2.0 |
| 9 | [Neurobrix/Voxtral-Mini-3B-2507-nbx](https://huggingface.co/Neurobrix/Voxtral-Mini-3B-2507-nbx) | 2026-12-24 | audio-text-to-text | 17 | 1 | 704 | 0 | apache-2.0 |
| 10 | [audio-cpp/Yue2-3B-GGUF](https://huggingface.co/audio-cpp/Yue2-3B-GGUF) | 2026-12-24 | text-to-audio | 15 | 1 | 253443 | 113 | cc-by-nc-4.0 |
| 11 | [litert-community/Audio8-TTS-Preview-0.6b](https://huggingface.co/litert-community/Audio8-TTS-Preview-0.6b) | 2026-12-24 | text-to-speech | 15 | 1 | 588 | 1 | apache-2.0 |
| 12 | [li-Chronicle/Chronicle-Gander](https://huggingface.co/li-Chronicle/Chronicle-Gander) | 2026-12-24 | audio-to-audio | 15 | 1 | 0 | 0 | apache-2.0 |
| 13 | [mimba/mimba-tune](https://huggingface.co/mimba/mimba-tune) | 2026-12-24 | text-to-audio | 14 | 1 | 0 | 0 | other |
| 14 | [laion/ACE-Step-1.5-25Hz-LM-4B-DPO](https://huggingface.co/laion/ACE-Step-1.5-25Hz-LM-4B-DPO) | 2026-12-24 | text-to-audio | 14 | 1 | 0 | 0 | apache-2.0 |
| 15 | [laion/ACE-Step-1.5-25Hz-LM-4B](https://huggingface.co/laion/ACE-Step-1.5-25Hz-LM-4B) | 2026-12-24 | text-to-audio | 14 | 1 | 0 | 0 | apache-2.0 |
| 16 | [laion/ACE-Step-1.5-XL-25Hz-DiT-FlowDPO](https://huggingface.co/laion/ACE-Step-1.5-XL-25Hz-DiT-FlowDPO) | 2026-12-24 | text-to-audio | 14 | 1 | 0 | 0 | apache-2.0 |
| 17 | [CorxLabs/Tristream-V2-SVS](https://huggingface.co/CorxLabs/Tristream-V2-SVS) | 2026-12-24 | audio-to-audio | 13 | 1 | 34 | 2 | cc-by-nc-sa-4.0 |
| 18 | [Soulfate24/d1-Omni-2B-Paretrix-GGUF](https://huggingface.co/Soulfate24/d1-Omni-2B-Paretrix-GGUF) | 2026-12-24 | audio-text-to-text | 13 | 1 | 4149 | 1 | other |
| 19 | [litert-community/DAC-16kHz-LiteRT](https://huggingface.co/litert-community/DAC-16kHz-LiteRT) | 2026-12-24 | audio-to-audio | 13 | 1 | 70 | 1 | mit |
| 20 | [Tamarillo/voice-deepfake-guard-small-en](https://huggingface.co/Tamarillo/voice-deepfake-guard-small-en) | 2026-12-24 | audio-classification | 13 | 1 | 618 | 0 | apache-2.0 |
| 21 | [Tamarillo/voice-deepfake-guard-base](https://huggingface.co/Tamarillo/voice-deepfake-guard-base) | 2026-12-24 | audio-classification | 13 | 1 | 600 | 0 | apache-2.0 |
| 22 | [Tamarillo/voice-deepfake-guard-tiny-en](https://huggingface.co/Tamarillo/voice-deepfake-guard-tiny-en) | 2026-12-24 | audio-classification | 13 | 1 | 376 | 0 | apache-2.0 |
| 23 | [mlboydaisuke/DAC-16kHz-LiteRT](https://huggingface.co/mlboydaisuke/DAC-16kHz-LiteRT) | 2026-12-24 | audio-to-audio | 13 | 1 | 75 | 0 | mit |
| 24 | [superretrosfx/RVC-MODEL](https://huggingface.co/superretrosfx/RVC-MODEL) | 2026-12-24 | audio-to-audio | 13 | 1 | 0 | 0 | mit |
| 25 | [CullPen/Qwen3.5-2B-Audio](https://huggingface.co/CullPen/Qwen3.5-2B-Audio) | 2026-12-23 | audio-text-to-text | 13 | 1 | 16 | 1 | other |
| 26 | [zenlm/zen3-tts-voice-design](https://huggingface.co/zenlm/zen3-tts-voice-design) | 2026-12-24 | text-to-speech | 11 | 1 | 17 | 0 | apache-2.0 |
| 27 | [zenlm/zen3-tts-0.6B](https://huggingface.co/zenlm/zen3-tts-0.6B) | 2026-12-24 | text-to-speech | 11 | 1 | 11 | 0 | apache-2.0 |
| 28 | [KittenML/multimodal.cpp-ggufs](https://huggingface.co/KittenML/multimodal.cpp-ggufs) | 2026-12-24 | text-to-speech | 9 | 1 | 96255 | 3 | other |
| 29 | [litert-community/PANNs-CNN14-AudioSet-LiteRT](https://huggingface.co/litert-community/PANNs-CNN14-AudioSet-LiteRT) | 2026-12-24 | audio-classification | 7 | 1 | 182 | 1 | cc-by-4.0 |
| 30 | [mlboydaisuke/S2-Bonk-2B-LiteRT](https://huggingface.co/mlboydaisuke/S2-Bonk-2B-LiteRT) | 2026-12-24 | audio-classification | 7 | 1 | 14 | 0 | apache-2.0 |

### Model cards

#### M1. goldhub/YuE2-RS-FTW-4.6B

- **Created / updated**: 2026-10-22 / 2026-12-24
- **Task / library**: text-to-audio / unknown
- **Relevance**: 43 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license cc-by-nc-sa-4.0; community likes 431
- **Adoption signals**: downloads=161831 · likes=486 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / m-a-p/YuE2-3B
- **Variants in family**: goldhub/YuE2-RS-FTW-4.6B_v2, goldhub/YuE2-RS-FTW-6.3B, goldhub/YuE2-RS-Finetunes

#### M2. zenlm/zen-musician

- **Created / updated**: 2025-11-13 / 2026-12-24
- **Task / library**: text-to-audio / transformers
- **Relevance**: 43 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license apache-2.0; community likes 11
- **Adoption signals**: downloads=20 · likes=11 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / m-a-p/YuE-s1-7B-anneal-en-cot
- **Variants in family**: —

#### M3. HxT9/MOSS-Music-8B-Instruct-Q8_0

- **Created / updated**: 2026-12-24 / 2026-12-24
- **Task / library**: audio-text-to-text / transformers
- **Relevance**: 35 pts · Audio & Speech Language Models: audio language model, audio-language model; Music Foundation Models & Representations: music understanding; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M4. audio-cpp/audio.cpp-gguf

- **Created / updated**: 2026-07-14 / 2026-12-24
- **Task / library**: text-to-speech / audio.cpp
- **Relevance**: 24 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), automatic speech recognition; declares license other; community likes 395
- **Adoption signals**: downloads=12182478 · likes=395 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / myned-ai/pocket-tts-greek, KittenML/kitten-tts-2-mini, KittenML/kitten-tts-mini-0.8, ASLP-lab/YingMusic-Singer-Plus, Ekam/Libra-TTS
- **Variants in family**: —

#### M5. zenlm/zen3-tts-custom-voice

- **Created / updated**: 2026-05-30 / 2026-12-24
- **Task / library**: text-to-speech / transformers
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=55 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice
- **Variants in family**: —

#### M6. zenlm/zen3-tts

- **Created / updated**: 2026-05-30 / 2026-12-24
- **Task / library**: text-to-speech / transformers
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=8 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-1.7B-Base
- **Variants in family**: —

#### M7. MHkhan50/voiceguard-wavlm-l6-mlp

- **Created / updated**: 2026-11-28 / 2026-12-24
- **Task / library**: audio-classification / onnx
- **Relevance**: 19 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake, speech deepfake; declares license mit
- **Adoption signals**: downloads=41 · likes=2 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M8. thetemirbolatov/kora-v2

- **Created / updated**: 2026-11-28 / 2026-12-24
- **Task / library**: audio-classification / transformers
- **Relevance**: 17 pts · Speech Generation, Recognition & Dialogue: speech synthesis, voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=175 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / thetemirbolatov/kora-v1
- **Variants in family**: —

#### M9. Neurobrix/Voxtral-Mini-3B-2507-nbx

- **Created / updated**: 2026-11-13 / 2026-12-24
- **Task / library**: audio-text-to-text / neurobrix
- **Relevance**: 17 pts · Audio & Speech Language Models: audio llm; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=704 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / gated
- **Related papers**: —
- **Datasets / base models**: unknown / mistralai/Voxtral-Mini-3B-2507
- **Variants in family**: —

#### M10. audio-cpp/Yue2-3B-GGUF

- **Created / updated**: 2026-09-10 / 2026-12-24
- **Task / library**: text-to-audio / audio.cpp
- **Relevance**: 15 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag); declares license cc-by-nc-4.0; community likes 113
- **Adoption signals**: downloads=253443 · likes=113 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / m-a-p/YuE2-3B
- **Variants in family**: —

#### M11. litert-community/Audio8-TTS-Preview-0.6b

- **Created / updated**: 2026-09-28 / 2026-12-24
- **Task / library**: text-to-speech / litert
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=588 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Edge0/Audio8-TTS-Preview-0.6b
- **Variants in family**: —

#### M12. li-Chronicle/Chronicle-Gander

- **Created / updated**: 2026-12-24 / 2026-12-24
- **Task / library**: audio-to-audio / transformers
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: full duplex speech; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M13. mimba/mimba-tune

- **Created / updated**: 2026-11-07 / 2026-12-24
- **Task / library**: text-to-audio / peft
- **Relevance**: 14 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / gated
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Step/Ace-Step1.5
- **Variants in family**: —

#### M14. laion/ACE-Step-1.5-25Hz-LM-4B-DPO

- **Created / updated**: 2026-12-24 / 2026-12-24
- **Task / library**: text-to-audio / unknown
- **Relevance**: 14 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / laion/ACE-Step-1.5-25Hz-LM-4B
- **Variants in family**: —

#### M15. laion/ACE-Step-1.5-25Hz-LM-4B

- **Created / updated**: 2026-12-24 / 2026-12-24
- **Task / library**: text-to-audio / unknown
- **Relevance**: 14 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Step/acestep-5Hz-lm-4B
- **Variants in family**: —

#### M16. laion/ACE-Step-1.5-XL-25Hz-DiT-FlowDPO

- **Created / updated**: 2026-12-24 / 2026-12-24
- **Task / library**: text-to-audio / unknown
- **Relevance**: 14 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Step/acestep-v15-xl-base-diffusers
- **Variants in family**: —

#### M17. CorxLabs/Tristream-V2-SVS

- **Created / updated**: 2026-10-21 / 2026-12-24
- **Task / library**: audio-to-audio / helix-lm
- **Relevance**: 13 pts · Speech Generation, Recognition & Dialogue: voice cloning; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=34 · likes=2 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / gated
- **Related papers**: —
- **Datasets / base models**: unknown / CorxLabs/TriStream-SVS-300M
- **Variants in family**: —

#### M18. Soulfate24/d1-Omni-2B-Paretrix-GGUF

- **Created / updated**: 2026-11-15 / 2026-12-24
- **Task / library**: audio-text-to-text / transformers
- **Relevance**: 13 pts · Audio Understanding & Reasoning: audio-text (pipeline tag), multimodal audio; declares license other
- **Adoption signals**: downloads=4149 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / LiquidAI/d1-Omni-2B
- **Variants in family**: —

#### M19. litert-community/DAC-16kHz-LiteRT

- **Created / updated**: 2026-09-22 / 2026-12-24
- **Task / library**: audio-to-audio / litert
- **Relevance**: 13 pts · Generative Music & Audio: neural audio codec; declares license mit
- **Adoption signals**: downloads=70 · likes=1 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / descript/dac_16khz
- **Variants in family**: —

#### M20. Tamarillo/voice-deepfake-guard-small-en

- **Created / updated**: 2026-11-26 / 2026-12-24
- **Task / library**: audio-classification / transformers
- **Relevance**: 13 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; declares license apache-2.0
- **Adoption signals**: downloads=618 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: Tamarillo/voice-deepfake-codecs-2026, jungjee/asvspoof5, SpeechAntiSpoofingBenchmarks/CD-ADD, SpeechAntiSpoofingBenchmarks/CVoiceFake_small, edinburghcstr/ami / facebook/hubert-base-ls960
- **Variants in family**: —

#### M21. Tamarillo/voice-deepfake-guard-base

- **Created / updated**: 2026-11-26 / 2026-12-24
- **Task / library**: audio-classification / transformers
- **Relevance**: 13 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; declares license apache-2.0
- **Adoption signals**: downloads=600 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: Tamarillo/voice-deepfake-codecs-2026, jungjee/asvspoof5, SpeechAntiSpoofingBenchmarks/CD-ADD, SpeechAntiSpoofingBenchmarks/CVoiceFake_small, edinburghcstr/ami / facebook/wav2vec2-xls-r-300m
- **Variants in family**: —

#### M22. Tamarillo/voice-deepfake-guard-tiny-en

- **Created / updated**: 2026-11-26 / 2026-12-24
- **Task / library**: audio-classification / transformers
- **Relevance**: 13 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; declares license apache-2.0
- **Adoption signals**: downloads=376 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: Tamarillo/voice-deepfake-codecs-2026, jungjee/asvspoof5, SpeechAntiSpoofingBenchmarks/CD-ADD, SpeechAntiSpoofingBenchmarks/CVoiceFake_small, edinburghcstr/ami / ntu-spml/distilhubert
- **Variants in family**: —

#### M23. mlboydaisuke/DAC-16kHz-LiteRT

- **Created / updated**: 2026-06-24 / 2026-12-24
- **Task / library**: audio-to-audio / litert
- **Relevance**: 13 pts · Generative Music & Audio: neural audio codec; declares license mit
- **Adoption signals**: downloads=75 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M24. superretrosfx/RVC-MODEL

- **Created / updated**: 2025-12-11 / 2026-12-24
- **Task / library**: audio-to-audio / keras-hub
- **Relevance**: 13 pts · Speech Generation, Recognition & Dialogue: voice cloning; declares license mit
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: openbmb/UltraData-SFT-Agent-2609, openbmb/UltraData-RL-2609 / nex-agi/Nex-N2.5-mini
- **Variants in family**: —

#### M25. CullPen/Qwen3.5-2B-Audio

- **Created / updated**: 2026-12-23 / 2026-12-23
- **Task / library**: audio-text-to-text / transformers
- **Relevance**: 13 pts · Audio Understanding & Reasoning: audio-text (pipeline tag), multimodal audio; declares license other
- **Adoption signals**: downloads=16 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3.5-2B, nvidia/stt_en_fastconformer_ctc_large
- **Variants in family**: —

#### M26. zenlm/zen3-tts-voice-design

- **Created / updated**: 2026-05-30 / 2026-12-24
- **Task / library**: text-to-speech / transformers
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=17 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign
- **Variants in family**: —

#### M27. zenlm/zen3-tts-0.6B

- **Created / updated**: 2026-05-30 / 2026-12-24
- **Task / library**: text-to-speech / transformers
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=11 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-0.6B-Base
- **Variants in family**: —

#### M28. KittenML/multimodal.cpp-ggufs

- **Created / updated**: 2026-12-11 / 2026-12-24
- **Task / library**: text-to-speech / gguf
- **Relevance**: 9 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), automatic speech recognition; declares license other
- **Adoption signals**: downloads=96255 · likes=3 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / ai4bharat/indic-conformer-600m-multilingual, ampixa/sanoTTS, black-forest-labs/flux-3-image-klein, black-forest-labs/FLUX.2-klein-4B, BreezeBlue/Breeze-TTS-2
- **Variants in family**: —

#### M29. litert-community/PANNs-CNN14-AudioSet-LiteRT

- **Created / updated**: 2026-06-30 / 2026-12-24
- **Task / library**: audio-classification / LiteRT
- **Relevance**: 7 pts · Audio Understanding & Reasoning: sound event detection; declares license cc-by-4.0
- **Adoption signals**: downloads=182 · likes=1 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M30. mlboydaisuke/S2-Bonk-2B-LiteRT

- **Created / updated**: 2026-12-22 / 2026-12-24
- **Task / library**: audio-classification / litert
- **Relevance**: 7 pts · Audio Understanding & Reasoning: sound event detection; declares license apache-2.0
- **Adoption signals**: downloads=14 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / superwhisper/s2-bonk
- **Variants in family**: —

## Research signals

- Speech Generation, Recognition & Dialogue: 8 papers
- Audio & Speech Language Models: 3 papers

## Quick scan

| # | Paper | Date | Score | Topics | Code |
|---:|---|---|---:|---|---|
| 1 | [ExpCritic: A Human-Aligned Judge Model for Speech Expressiveness via Bidirectional Synthetic Preference Augmentation](https://arxiv.org/abs/2612.38581) | 2026-12-23 | 16 | Audio & Speech Language Models, Speech Generation, Recognition & Dialogue | [repo](https://github.com/QwenAudio/FunResearch) |
| 2 | [Text-Only Self-Training for Arabic Dialect Speech Synthesis: Where an ASR Verifier Helps and Where It Cannot](https://arxiv.org/abs/2612.38800) | 2026-12-23 | 14 | Speech Generation, Recognition & Dialogue | — |
| 3 | [Acoustic Evidence Captioning with Audio-Language Models for Depression-Related Speech Analysis.](https://www.semanticscholar.org/paper/94b02dd4a7ce8798237e93ed9135d987fb227a9c) | 2026-12-22 | 14 | Audio & Speech Language Models | — |
| 4 | [Caesura 1.3: Adapting Conversational Text-to-Speech to Kazakh, Russian, and Code-Switched Speech](https://arxiv.org/abs/2612.38790) | 2026-12-23 | 13 | Speech Generation, Recognition & Dialogue | [repo](https://github.com/Manifestro/caesura) |
| 5 | [LeanTTS: Compact Zero-Shot Text-to-Speech for Real-Time Streaming](https://arxiv.org/abs/2612.38755) | 2026-12-23 | 11 | Speech Generation, Recognition & Dialogue | — |
| 6 | [The VoicePrivacy 2026 Challenge: Advancing Privacy and Utility in Multilingual Voice Anonymization](https://arxiv.org/abs/2612.38528) | 2026-12-23 | 9 | Speech Generation, Recognition & Dialogue | — |
| 7 | [PromptDub: Multimodal Director Prompts for Expressive Dubbing Resynthesis](https://arxiv.org/abs/2612.29967) | 2026-12-18 | 7 | Audio & Speech Language Models | — |
| 8 | [Search-ASR: Training Speech Agents to Search for Entity-Aware Speech Recognition](https://arxiv.org/abs/2612.38649) | 2026-12-23 | 6 | Speech Generation, Recognition & Dialogue | [repo](https://github.com/QwenAudio/FunResearch) |
| 9 | [NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents](https://arxiv.org/abs/2612.39541) | 2026-12-23 | 6 | Speech Generation, Recognition & Dialogue | [repo](https://github.com/zhivita/NextDuplex) |
| 10 | [Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent](https://arxiv.org/abs/2612.36607) | 2026-12-22 | 6 | Speech Generation, Recognition & Dialogue | [repo](https://github.com/Skywalker-yqz/Skydive-Neo) |

## Paper cards

### 1. ExpCritic: A Human-Aligned Judge Model for Speech Expressiveness via Bidirectional Synthetic Preference Augmentation

- **Authors**: Runchuan Ye, Weiqin Li, Haoxu Wang, Bajian Xiang, Jiawei Jin, Cheng Wen, Han Zhao, Xiangang Li et al.
- **Date / sources**: 2026-12-23 · arxiv, semantic_scholar
- **Relevance**: 16 pts · Audio & Speech Language Models: audio large language model; Speech Generation, Recognition & Dialogue: text-to-speech; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.38581) · [PDF](https://arxiv.org/pdf/2612.38581v1) · [Code 1](https://github.com/QwenAudio/FunResearch)

Reinforcement learning (RL) post-training can effectively align text-to-speech with human preferences, yet extending it to speech expressiveness leaves two open questions: can we automatically construct expressiveness preferences to augment human annotations, thereby training a reliable judge, and can we deploy such a judge as a reward model to guide RL post-training? To answer both questions, we introduce…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 2. Text-Only Self-Training for Arabic Dialect Speech Synthesis: Where an ASR Verifier Helps and Where It Cannot

- **Authors**: Zeyad Asayed, Hossam Elsafty, Farizeh Aldabbas, David Berghaus, Rafet Sifa
- **Date / sources**: 2026-12-23 · arxiv, semantic_scholar
- **Relevance**: 14 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.38800) · [PDF](https://arxiv.org/pdf/2612.38800v1)

Open text-to-speech (TTS) models now accept Arabic dialect tags, but their output is still often hard to understand. We test a simple, data-light fix: the model reads dialect transcripts (text only), an off-the-shelf speech recognizer (ASR) keeps the best of four takes per sentence, and the model is fine-tuned on its own kept takes. We apply this to five dialects (Egyptian, Saudi, Gulf, Moroccan, Tunisian), two…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 3. Acoustic Evidence Captioning with Audio-Language Models for Depression-Related Speech Analysis.

- **Authors**: Shuang-Hong Huang, Chong Feng, You-Chao Zhou, Ge Shi, Xia Liu
- **Date / sources**: 2026-12-22 · semantic_scholar
- **Relevance**: 14 pts · Audio & Speech Language Models: audio-language model
- **Links**: [Paper](https://www.semanticscholar.org/paper/94b02dd4a7ce8798237e93ed9135d987fb227a9c)

Speech-based depression assessment commonly produces labels or scores that do not directly communicate the acoustic characteristics of a recording. Audio-language models offer an opportunity to describe these characteristics in natural language. In this study, we investigate acoustic-behavioral caption generation for depression-related speech analysis. We construct C-ADD, a Mandarin speech-text dataset containing…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 4. Caesura 1.3: Adapting Conversational Text-to-Speech to Kazakh, Russian, and Code-Switched Speech

- **Authors**: Bagzhan Karl, Alizhan Karl
- **Date / sources**: 2026-12-23 · arxiv, semantic_scholar
- **Relevance**: 13 pts · Speech Generation, Recognition & Dialogue: text-to-speech; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.38790) · [PDF](https://arxiv.org/pdf/2612.38790v1) · [Code 1](https://github.com/Manifestro/caesura)

Caesura is an English text-to-speech model that learned to talk from conversation before it learned to read. We teach it Kazakh, Russian and mixed speech without changing its architecture: Cyrillic words get their own BPE tokens, Cyrillic letters serve as phoneme symbols, and a language tag opens the text. Version 1.2 is fine-tuned from the English weights on 2,004 hours of speech, 698 of them Kazakh podcast…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 5. LeanTTS: Compact Zero-Shot Text-to-Speech for Real-Time Streaming

- **Authors**: Xin Jin, Biao Liu, Haoyuan Xie, Zengqiang Shang, Pengyuan Zhang
- **Date / sources**: 2026-12-23 · arxiv, semantic_scholar
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: text-to-speech; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.38755) · [PDF](https://arxiv.org/pdf/2612.38755v1)

Real-time zero-shot text-to-speech must preserve the voice of an unseen speaker while delivering audio fast enough for continuous playback. We present LeanTTS, a 58M-parameter model for streaming English and Mandarin synthesis. LeanTTS uses chunkwise flow matching to generate acoustic latents conditioned on the target text, a short reference recording, and previously generated chunks. Each completed chunk is decoded…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 6. The VoicePrivacy 2026 Challenge: Advancing Privacy and Utility in Multilingual Voice Anonymization

- **Authors**: Xiaoxiao Miao, Natalia Tomashenko, Xin Wang, Michele Panariello, Ridwan Arefeen, Sarina Meyer, Emmanuel Vincent, Nicholas Evans et al.
- **Date / sources**: 2026-12-23 · arxiv, semantic_scholar
- **Relevance**: 9 pts · Speech Generation, Recognition & Dialogue: text-to-speech, automatic speech recognition; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.38528) · [PDF](https://arxiv.org/pdf/2612.38528v1)

The 2026 edition of the VoicePrivacy Challenge evaluates voice anonymization while preserving linguistic content and emotion. The challenge comprises an English track and a new multilingual track covering English, French, German, and Spanish. We describe the tasks, evaluation protocol, baselines, and 23 systems submitted by 13 teams, and report the organizers' reproduced results under stronger, domain-aware…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 7. PromptDub: Multimodal Director Prompts for Expressive Dubbing Resynthesis

- **Authors**: Waris Quamer, Fanjie Kong
- **Date / sources**: 2026-12-18 · arxiv, semantic_scholar
- **Relevance**: 7 pts · Audio & Speech Language Models: audio language model; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.29967) · [PDF](https://arxiv.org/pdf/2612.29967v1)

Expressive dubbing resynthesis requires speech that mirrors the emotional arc and delivery style of the original performance. Many expressive TTS systems use static emotion labels, text-only prompts, or utterance-level style cues that overlook the visual and acoustic context human dubbing artists naturally use. We introduce PromptDub, a multimodal dubbing-director pipeline that converts video, audio, and script into…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 8. Search-ASR: Training Speech Agents to Search for Entity-Aware Speech Recognition

- **Authors**: Yuezhang Peng, Hao-Xiang Xu, Yuxin Liu, Yunchong Xiao, Jiajun He, Wupeng Wang, Peixin Chen, Zhifu Gao et al.
- **Date / sources**: 2026-12-23 · arxiv, semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: automatic speech recognition; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.38649) · [PDF](https://arxiv.org/pdf/2612.38649v1) · [Code 1](https://github.com/QwenAudio/FunResearch)

Large language models have advanced automatic speech recognition (ASR), improving multilingual and dialectal recognition and contextual understanding. However, despite accurately transcribing most of an utterance, ASR systems still struggle with emerging and long-tail entities owing to static parametric knowledge and limited coverage of prebuilt hotword retrieval resources. This paper introduces Search-Augmented…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 9. NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents

- **Authors**: NextDuplex Team, Zheqian Chen, Jiaqiang Hong, Zhicheng Huang, Xinghua Jiang, Yuanyang Jin, Dongsen Liu, Qing Sun et al.
- **Date / sources**: 2026-12-23 · arxiv, semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: automatic speech recognition; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.39541) · [PDF](https://arxiv.org/pdf/2612.39541v1) · [Code 1](https://github.com/zhivita/NextDuplex)

Telephone customer-service agents operate over narrowband channels with background bystander speech, mid-utterance pauses, overlapping turns, and strict real-time latency budgets. Isolated module tests miss real-time cross-module interactions, while adaptive multi-turn simulations diverge once two agents respond differently, preventing matched turn-level comparisons. We present NextDuplex, a three-tier benchmark for…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 10. Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent

- **Authors**: Qize Yu, Yue Chen, Hongming Chen, Ziteng Cui, Minghua He, Haojun Zhang, Jiarui Lu, Ji Xie et al.
- **Date / sources**: 2026-12-22 · arxiv, semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: automatic speech recognition; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.36607) · [PDF](https://arxiv.org/pdf/2612.36607v1) · [Code 1](https://github.com/Skywalker-yqz/Skydive-Neo)

Full-duplex interaction matters. It lets a computer-use agent (CUA) listen, perceive a live graphical user interface (GUI), and act without turn-locked waiting. OpenAI's recent release of Skydive demonstrated a major leap in desktop agency by uniting native voice interaction, live mid-task voice steering, and near-instantaneous action responsiveness, yet it remains closed-source while open efforts only wrap…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_
