# Music / Audio Foundation Model Research Radar — 2026-12-20

> Lookback window: 2026-12-13 to 2026-12-20 · New papers: 11 · New models: 30 · relevant papers/models in window: 45/99 · raw papers/models: 159/386

Sources: arxiv=82 · semantic_scholar=77 · huggingface_models=386

## Hugging Face model signals

> Activity is not research quality; downloads/likes are adoption signals only — model cards, licenses, benchmarks, and linked papers still need manual review.

| # | Model family | Updated | Task | Score | Variants | Downloads | Likes | License |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | [orz99/realtime1-mini-thinker](https://huggingface.co/orz99/realtime1-mini-thinker) | 2026-12-20 | audio-text-to-text | 48 | 1 | 11 | 0 | other |
| 2 | [Raitzi56/king-balance-preview-comfyui](https://huggingface.co/Raitzi56/king-balance-preview-comfyui) | 2026-12-20 | text-to-audio | 42 | 1 | 0 | 0 | other |
| 3 | [Harsha001/Haru-4B-ROCmFPX](https://huggingface.co/Harsha001/Haru-4B-ROCmFPX) | 2026-12-20 | audio-to-audio | 27 | 1 | 3534 | 0 | apache-2.0 |
| 4 | [themohal/saraiki-vits-tts](https://huggingface.co/themohal/saraiki-vits-tts) | 2026-12-20 | text-to-speech | 25 | 1 | 67 | 0 | cc-by-nc-4.0 |
| 5 | [audio-cpp/audio.cpp-gguf](https://huggingface.co/audio-cpp/audio.cpp-gguf) | 2026-12-20 | text-to-speech | 24 | 1 | 11711891 | 388 | other |
| 6 | [freococo/F5-Myanmar-TTS](https://huggingface.co/freococo/F5-Myanmar-TTS) | 2026-12-20 | text-to-speech | 23 | 1 | 2491 | 10 | cc-by-nc-4.0 |
| 7 | [themohal/lfm2.5-audio-saraiki](https://huggingface.co/themohal/lfm2.5-audio-saraiki) | 2026-12-20 | audio-to-audio | 22 | 1 | 0 | 0 | unknown |
| 8 | [slpr-lab/HourGlass-8B](https://huggingface.co/slpr-lab/HourGlass-8B) | 2026-12-20 | text-to-speech | 21 | 1 | 177 | 0 | other |
| 9 | [peerax11/peera-drama3-thai-gguf](https://huggingface.co/peerax11/peera-drama3-thai-gguf) | 2026-12-20 | text-to-speech | 15 | 1 | 2595 | 5 | other |
| 10 | [algerian-nlp/EL-HARRACHI](https://huggingface.co/algerian-nlp/EL-HARRACHI) | 2026-12-20 | text-to-speech | 15 | 1 | 1233 | 0 | other |
| 11 | [ArifiLabs/Breeze-TTS-2-GGUF](https://huggingface.co/ArifiLabs/Breeze-TTS-2-GGUF) | 2026-12-20 | text-to-speech | 15 | 1 | 1159 | 0 | other |
| 12 | [ArifiLabs/OmniVoice-GGUF](https://huggingface.co/ArifiLabs/OmniVoice-GGUF) | 2026-12-20 | text-to-speech | 15 | 1 | 730 | 0 | apache-2.0 |
| 13 | [ArifiLabs/Reverb-TTS-GGUF](https://huggingface.co/ArifiLabs/Reverb-TTS-GGUF) | 2026-12-20 | text-to-speech | 15 | 1 | 385 | 0 | cc-by-nc-4.0 |
| 14 | [Mysticmacbro/XTTS_V2_Finetuned_Voice_Cloning](https://huggingface.co/Mysticmacbro/XTTS_V2_Finetuned_Voice_Cloning) | 2026-12-20 | text-to-speech | 15 | 1 | 0 | 0 | cc0-1.0 |
| 15 | [lab260/AASIST4](https://huggingface.co/lab260/AASIST4) | 2026-12-19 | audio-classification | 15 | 1 | 104 | 7 | cc-by-nc-4.0 |
| 16 | [Lucasgitguy-co/LvW-Music-f4](https://huggingface.co/Lucasgitguy-co/LvW-Music-f4) | 2026-12-20 | text-to-audio | 14 | 1 | 0 | 1 | other |
| 17 | [dbralios/elastic-time](https://huggingface.co/dbralios/elastic-time) | 2026-12-20 | audio-to-audio | 14 | 1 | 0 | 0 | unknown |
| 18 | [mimba/mimba-tune](https://huggingface.co/mimba/mimba-tune) | 2026-12-20 | text-to-audio | 14 | 1 | 0 | 0 | other |
| 19 | [giddynaya/Chopstick-v1](https://huggingface.co/giddynaya/Chopstick-v1) | 2026-12-20 | audio-to-audio | 13 | 1 | 991 | 0 | other |
| 20 | [Tamarillo/voice-deepfake-guard-small-en](https://huggingface.co/Tamarillo/voice-deepfake-guard-small-en) | 2026-12-20 | audio-classification | 13 | 1 | 500 | 0 | apache-2.0 |
| 21 | [Tamarillo/voice-deepfake-guard-base](https://huggingface.co/Tamarillo/voice-deepfake-guard-base) | 2026-12-20 | audio-classification | 13 | 1 | 382 | 0 | apache-2.0 |
| 22 | [Tamarillo/voice-deepfake-guard-tiny-en](https://huggingface.co/Tamarillo/voice-deepfake-guard-tiny-en) | 2026-12-20 | audio-classification | 13 | 1 | 300 | 0 | apache-2.0 |
| 23 | [SpeechAntiSpoofingBenchmarks/Kora-v2](https://huggingface.co/SpeechAntiSpoofingBenchmarks/Kora-v2) | 2026-12-20 | audio-classification | 13 | 1 | 0 | 0 | apache-2.0 |
| 24 | [SupraLabs/Supra-Talk](https://huggingface.co/SupraLabs/Supra-Talk) | 2026-12-19 | audio-to-audio | 13 | 1 | 0 | 7 | apache-2.0 |
| 25 | [DeepFense/ASV19_Wav2Vec2_AASIST_RawBoost5_Seed42](https://huggingface.co/DeepFense/ASV19_Wav2Vec2_AASIST_RawBoost5_Seed42) | 2026-12-20 | audio-classification | 12 | 1 | 0 | 0 | unknown |
| 26 | [DeepFense/ASV19_Wav2Vec2_AASIST_RawBoost5_Seed240](https://huggingface.co/DeepFense/ASV19_Wav2Vec2_AASIST_RawBoost5_Seed240) | 2026-12-20 | audio-classification | 12 | 1 | 0 | 0 | unknown |
| 27 | [DeepFense/ASV19_Wav2Vec2_AASIST_RawBoost5_Seed2](https://huggingface.co/DeepFense/ASV19_Wav2Vec2_AASIST_RawBoost5_Seed2) | 2026-12-20 | audio-classification | 12 | 1 | 0 | 0 | unknown |
| 28 | [Piecrust/Spike-Omni-V4.1-Flash](https://huggingface.co/Piecrust/Spike-Omni-V4.1-Flash) | 2026-12-20 | audio-text-to-text | 11 | 1 | 40 | 1 | apache-2.0 |
| 29 | [Piecrust/Spike-Audio-Adapter-V4.1-Flash](https://huggingface.co/Piecrust/Spike-Audio-Adapter-V4.1-Flash) | 2026-12-20 | audio-text-to-text | 11 | 1 | 0 | 1 | apache-2.0 |
| 30 | [nextbigapp/Nilly-Nano-TTS](https://huggingface.co/nextbigapp/Nilly-Nano-TTS) | 2026-12-20 | text-to-speech | 11 | 1 | 0 | 0 | other |

### Model cards

#### M1. orz99/realtime1-mini-thinker

- **Created / updated**: 2026-12-20 / 2026-12-20
- **Task / library**: audio-text-to-text / unknown
- **Relevance**: 48 pts · Audio & Speech Language Models: audio language model, audio-language model; Audio Understanding & Reasoning: audio reasoning, audio understanding, audio-text (pipeline tag); Speech Generation, Recognition & Dialogue: speech synthesis; declares license other
- **Adoption signals**: downloads=11 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3.5-35B-A3B, Qwen/Qwen3-Omni-30B-A3B-Captioner
- **Variants in family**: —

#### M2. Raitzi56/king-balance-preview-comfyui

- **Created / updated**: 2026-12-20 / 2026-12-20
- **Task / library**: text-to-audio / ace-music
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Music/ACE-Music-V1-Flash
- **Variants in family**: —

#### M3. Harsha001/Haru-4B-ROCmFPX

- **Created / updated**: 2026-11-18 / 2026-12-20
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 27 pts · Speech Generation, Recognition & Dialogue: speech-to-speech, full duplex speech; declares license apache-2.0
- **Adoption signals**: downloads=3534 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / higurashi-ai/Haru-4B
- **Variants in family**: —

#### M4. themohal/saraiki-vits-tts

- **Created / updated**: 2026-10-31 / 2026-12-20
- **Task / library**: text-to-speech / transformers
- **Relevance**: 25 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=67 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / gated
- **Related papers**: —
- **Datasets / base models**: themohal/saraiki-s2s-dataset / facebook/mms-tts-urd-script_arabic
- **Variants in family**: —

#### M5. audio-cpp/audio.cpp-gguf

- **Created / updated**: 2026-07-14 / 2026-12-20
- **Task / library**: text-to-speech / audio.cpp
- **Relevance**: 24 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), automatic speech recognition; declares license other; community likes 388
- **Adoption signals**: downloads=11711891 · likes=388 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / myned-ai/pocket-tts-greek, KittenML/kitten-tts-2-mini, KittenML/kitten-tts-mini-0.8, ASLP-lab/YingMusic-Singer-Plus, Ekam/Libra-TTS
- **Variants in family**: —

#### M6. freococo/F5-Myanmar-TTS

- **Created / updated**: 2026-09-05 / 2026-12-20
- **Task / library**: text-to-speech / f5-tts
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; Audio & Speech Language Models: speech foundation model; declares license cc-by-nc-4.0; community likes 10
- **Adoption signals**: downloads=2491 · likes=10 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M7. themohal/lfm2.5-audio-saraiki

- **Created / updated**: 2026-11-01 / 2026-12-20
- **Task / library**: audio-to-audio / liquid-audio
- **Relevance**: 22 pts · Speech Generation, Recognition & Dialogue: text-to-speech, speech-to-speech
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: unknown / gated
- **Related papers**: —
- **Datasets / base models**: themohal/saraiki-s2s-dataset / LiquidAI/LFM2.5-Audio-1.5B
- **Variants in family**: —

#### M8. slpr-lab/HourGlass-8B

- **Created / updated**: 2026-12-08 / 2026-12-20
- **Task / library**: text-to-speech / transformers
- **Relevance**: 21 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), automatic speech recognition, voice cloning; declares license other
- **Adoption signals**: downloads=177 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / GSAI-ML/iLLaDA-8B-Base
- **Variants in family**: —

#### M9. peerax11/peera-drama3-thai-gguf

- **Created / updated**: 2026-12-18 / 2026-12-20
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=2595 · likes=5 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/drama-3
- **Variants in family**: —

#### M10. algerian-nlp/EL-HARRACHI

- **Created / updated**: 2026-09-23 / 2026-12-20
- **Task / library**: text-to-speech / f5-tts
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=1233 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: oddadmix/arabic-audio-collection-algerian-kahwa-postcast, oddadmix/arabic-audio-collection-algerian-loubna-stories, oddadmix/arabic-audio-collection-algerian-rawi / unknown
- **Variants in family**: —

#### M11. ArifiLabs/Breeze-TTS-2-GGUF

- **Created / updated**: 2026-12-16 / 2026-12-20
- **Task / library**: text-to-speech / gguf
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=1159 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / BreezeBlue/Breeze-TTS-2
- **Variants in family**: —

#### M12. ArifiLabs/OmniVoice-GGUF

- **Created / updated**: 2026-12-12 / 2026-12-20
- **Task / library**: text-to-speech / gguf
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=730 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / k2-fsa/OmniVoice
- **Variants in family**: —

#### M13. ArifiLabs/Reverb-TTS-GGUF

- **Created / updated**: 2026-12-17 / 2026-12-20
- **Task / library**: text-to-speech / gguf
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=385 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / software-mansion/Reverb-TTS
- **Variants in family**: —

#### M14. Mysticmacbro/XTTS_V2_Finetuned_Voice_Cloning

- **Created / updated**: 2026-12-20 / 2026-12-20
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc0-1.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc0-1.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / coqui/XTTS-v2
- **Variants in family**: —

#### M15. lab260/AASIST4

- **Created / updated**: 2026-11-27 / 2026-12-19
- **Task / library**: audio-classification / pytorch
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=104 · likes=7 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: [arXiv:2612.23279](https://arxiv.org/abs/2612.23279)
- **Datasets / base models**: unknown / facebook/w2v-bert-2.0
- **Variants in family**: —

#### M16. Lucasgitguy-co/LvW-Music-f4

- **Created / updated**: 2026-12-14 / 2026-12-20
- **Task / library**: text-to-audio / ace-music
- **Relevance**: 14 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Music/ACE-Music-V1-Flash
- **Variants in family**: —

#### M17. dbralios/elastic-time

- **Created / updated**: 2026-12-20 / 2026-12-20
- **Task / library**: audio-to-audio / pytorch
- **Relevance**: 14 pts · Generative Music & Audio: neural audio codec; model card links an arXiv paper
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: unknown / public
- **Related papers**: [arXiv:2606.27320](https://arxiv.org/abs/2606.27320)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M18. mimba/mimba-tune

- **Created / updated**: 2026-11-07 / 2026-12-20
- **Task / library**: text-to-audio / peft
- **Relevance**: 14 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / gated
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Step/Ace-Step1.5
- **Variants in family**: —

#### M19. giddynaya/Chopstick-v1

- **Created / updated**: 2026-12-18 / 2026-12-20
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 13 pts · Speech Generation, Recognition & Dialogue: speech-to-speech; declares license other
- **Adoption signals**: downloads=991 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / LiquidAI/LFM2.5-1.2B-Instruct, gradium/phonon-31m-en
- **Variants in family**: —

#### M20. Tamarillo/voice-deepfake-guard-small-en

- **Created / updated**: 2026-11-26 / 2026-12-20
- **Task / library**: audio-classification / transformers
- **Relevance**: 13 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; declares license apache-2.0
- **Adoption signals**: downloads=500 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: Tamarillo/voice-deepfake-codecs-2026, jungjee/asvspoof5, SpeechAntiSpoofingBenchmarks/CD-ADD, SpeechAntiSpoofingBenchmarks/CVoiceFake_small, edinburghcstr/ami / facebook/hubert-base-ls960
- **Variants in family**: —

#### M21. Tamarillo/voice-deepfake-guard-base

- **Created / updated**: 2026-11-26 / 2026-12-20
- **Task / library**: audio-classification / transformers
- **Relevance**: 13 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; declares license apache-2.0
- **Adoption signals**: downloads=382 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: Tamarillo/voice-deepfake-codecs-2026, jungjee/asvspoof5, SpeechAntiSpoofingBenchmarks/CD-ADD, SpeechAntiSpoofingBenchmarks/CVoiceFake_small, edinburghcstr/ami / facebook/wav2vec2-xls-r-300m
- **Variants in family**: —

#### M22. Tamarillo/voice-deepfake-guard-tiny-en

- **Created / updated**: 2026-11-26 / 2026-12-20
- **Task / library**: audio-classification / transformers
- **Relevance**: 13 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; declares license apache-2.0
- **Adoption signals**: downloads=300 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: Tamarillo/voice-deepfake-codecs-2026, jungjee/asvspoof5, SpeechAntiSpoofingBenchmarks/CD-ADD, SpeechAntiSpoofingBenchmarks/CVoiceFake_small, edinburghcstr/ami / ntu-spml/distilhubert
- **Variants in family**: —

#### M23. SpeechAntiSpoofingBenchmarks/Kora-v2

- **Created / updated**: 2026-12-20 / 2026-12-20
- **Task / library**: audio-classification / transformers
- **Relevance**: 13 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / thetemirbolatov/kora-v2
- **Variants in family**: —

#### M24. SupraLabs/Supra-Talk

- **Created / updated**: 2026-12-19 / 2026-12-19
- **Task / library**: audio-to-audio / pytorch
- **Relevance**: 13 pts · Speech Generation, Recognition & Dialogue: speech-to-speech; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=7 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M25. DeepFense/ASV19_Wav2Vec2_AASIST_RawBoost5_Seed42

- **Created / updated**: 2026-12-20 / 2026-12-20
- **Task / library**: audio-classification / pytorch
- **Relevance**: 12 pts · Evaluation, Alignment, Safety & Copyright: speech deepfake
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: unknown / public
- **Related papers**: —
- **Datasets / base models**: DeepFense/ASVSpoof19 / unknown
- **Variants in family**: —

#### M26. DeepFense/ASV19_Wav2Vec2_AASIST_RawBoost5_Seed240

- **Created / updated**: 2026-12-20 / 2026-12-20
- **Task / library**: audio-classification / pytorch
- **Relevance**: 12 pts · Evaluation, Alignment, Safety & Copyright: speech deepfake
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: unknown / public
- **Related papers**: —
- **Datasets / base models**: DeepFense/ASVSpoof19 / unknown
- **Variants in family**: —

#### M27. DeepFense/ASV19_Wav2Vec2_AASIST_RawBoost5_Seed2

- **Created / updated**: 2026-12-20 / 2026-12-20
- **Task / library**: audio-classification / pytorch
- **Relevance**: 12 pts · Evaluation, Alignment, Safety & Copyright: speech deepfake
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: unknown / public
- **Related papers**: —
- **Datasets / base models**: DeepFense/ASVSpoof19 / unknown
- **Variants in family**: —

#### M28. Piecrust/Spike-Omni-V4.1-Flash

- **Created / updated**: 2026-12-17 / 2026-12-20
- **Task / library**: audio-text-to-text / transformers
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech translation; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=40 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Piecrust/DeepSeek-V4.1-Flash-1214-Abliterated, Qwen/Qwen3-ASR-1.7B, Piecrust/Spike-Audio-Adapter-V4.1-Flash
- **Variants in family**: —

#### M29. Piecrust/Spike-Audio-Adapter-V4.1-Flash

- **Created / updated**: 2026-12-16 / 2026-12-20
- **Task / library**: audio-text-to-text / transformers
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech translation; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Piecrust/DeepSeek-V4.1-Flash-1214-Abliterated, deepseek-ai/DeepSeek-V4.1-Flash-1214, Qwen/Qwen3-ASR-1.7B
- **Variants in family**: —

#### M30. nextbigapp/Nilly-Nano-TTS

- **Created / updated**: 2026-12-17 / 2026-12-20
- **Task / library**: text-to-speech / unknown
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

## Research signals

- Speech Generation, Recognition & Dialogue: 9 papers
- Evaluation, Alignment, Safety & Copyright: 2 papers
- Audio Understanding & Reasoning: 1 papers

## Quick scan

| # | Paper | Date | Score | Topics | Code |
|---:|---|---|---:|---|---|
| 1 | [From voice cloning to voter manipulation: audio deepfakes and the verification challenge for radio journalists](https://www.semanticscholar.org/paper/393802d666cedc910dc38cc12a2f990e47aa203e) | 2026-12-18 | 24 | Speech Generation, Recognition & Dialogue, Evaluation, Alignment, Safety & Copyright | — |
| 2 | [Deepfakes, Voice Cloning and Personality Rights in India : An Overview](https://www.semanticscholar.org/paper/4e52b62e477d681c10f6e295123bb0cd7ba5c32f) | 2026-12-18 | 12 | Speech Generation, Recognition & Dialogue | — |
| 3 | [Accurate but not ‘alive’: AI voice cloning and authenticity in news podcasting](https://www.semanticscholar.org/paper/fef2a16bfaf985c8698d47de5bc5aff45045abfd) | 2026-12-17 | 12 | Speech Generation, Recognition & Dialogue | — |
| 4 | [LIVoice-Simul Technical Report](https://arxiv.org/abs/2612.26159) | 2026-12-16 | 11 | Speech Generation, Recognition & Dialogue | — |
| 5 | [Cloning the voice: Laurie Anderson’s What you mean we? And postgenomic anti-essentialism](https://www.semanticscholar.org/paper/32534084d8fd445bf3145303197a3f2ed621c14f) | 2026-12-18 | 10 | Speech Generation, Recognition & Dialogue | — |
| 6 | [Improving Student Engagement Through Audio-Text Announcements](https://www.semanticscholar.org/paper/757c9dd70245638e6773612221d02cde33877499) | 2026-12-17 | 10 | Audio Understanding & Reasoning | — |
| 7 | [RAPTAN: what role in the AI Terminology?](https://www.semanticscholar.org/paper/b1c45beb345c4ab11f9308d6ef0a16a0754c92cd) | 2026-12-16 | 7 | Speech Generation, Recognition & Dialogue | — |
| 8 | [Religious Authority, Deepfakes, and the Crisis of Hadith Validation in the Age of Artificial Intelligence](https://www.semanticscholar.org/paper/55068595c81c21baf5e4febf191fd3769f61b28a) | 2026-12-18 | 6 | Speech Generation, Recognition & Dialogue | — |
| 9 | [O USO DA INTELIGÊNCIA ARTIFICIAL GENERATIVA EM ATAQUES DE PHISHING](https://www.semanticscholar.org/paper/59d0aae60b5495f722ce30520b98e77d2a50ff8e) | 2026-12-18 | 6 | Evaluation, Alignment, Safety & Copyright | — |
| 10 | [Self-Similarity in Immersive Human-Virtual Agent Interaction: A Systematic Review](https://www.semanticscholar.org/paper/9b31377a18fea9f15546a64882f37c4b440b46d0) | 2026-12-17 | 6 | Speech Generation, Recognition & Dialogue | — |
| 11 | [A cross-dataset evaluation of gender, age, and regional disparities in automatic speech recognition for Luganda](https://www.semanticscholar.org/paper/db3f0c6547c6381e90b79cf07c0516153a64653f) | 2026-12-17 | 6 | Speech Generation, Recognition & Dialogue | — |

## Paper cards

### 1. From voice cloning to voter manipulation: audio deepfakes and the verification challenge for radio journalists

- **Authors**: Ricardo Morais, Ana Sofia Paiva
- **Date / sources**: 2026-12-18 · semantic_scholar
- **Relevance**: 24 pts · Speech Generation, Recognition & Dialogue: voice cloning; Evaluation, Alignment, Safety & Copyright: audio deepfake
- **Links**: [Paper](https://www.semanticscholar.org/paper/393802d666cedc910dc38cc12a2f990e47aa203e) · [PDF](https://doi.org/10.14195/0870-4112_3_12_10)

Deepfakes have drawn major attention for generating highly realistic fake multimedia content, raising serious concerns about defamation, election interference and privacy violations. While video deepfakes dominate debate, audio deepfakes are becoming a significant threat, particularly during recent elections in several countries. This article examines the dangers of audio deepfakes and explores emerging detection…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 2. Deepfakes, Voice Cloning and Personality Rights in India : An Overview

- **Authors**: Chitra Bt, Reddicherla Korlakota Anjali, L. L., Yashaswi Chandrasheka
- **Date / sources**: 2026-12-18 · semantic_scholar
- **Relevance**: 12 pts · Speech Generation, Recognition & Dialogue: voice cloning
- **Links**: [Paper](https://www.semanticscholar.org/paper/4e52b62e477d681c10f6e295123bb0cd7ba5c32f)

No abstract

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 3. Accurate but not ‘alive’: AI voice cloning and authenticity in news podcasting

- **Authors**: A. Misri, Dmitry Mironov, Sheena Rossiter
- **Date / sources**: 2026-12-17 · semantic_scholar
- **Relevance**: 12 pts · Speech Generation, Recognition & Dialogue: voice cloning
- **Links**: [Paper](https://www.semanticscholar.org/paper/fef2a16bfaf985c8698d47de5bc5aff45045abfd)

No abstract

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 4. LIVoice-Simul Technical Report

- **Authors**: Hao Guo, Wenqiang Liu, Zeyang Song, Haoming Li, Yangjing Zhou, Zihan Li, Zezhong Jin, Zaitian Wang et al.
- **Date / sources**: 2026-12-16 · arxiv, semantic_scholar
- **Relevance**: 11 pts · Speech Generation, Recognition & Dialogue: speech translation, speech-to-speech; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.26159) · [PDF](https://arxiv.org/pdf/2612.26159v1)

We introduce LIVoice-Simul, an open-weight family of end-to-end streaming models for simultaneous speech-to-speech translation. The 0.6B model translates between Chinese and English, and the 4B model supports ten directions across Chinese, English, Japanese, and Korean. Both use a Thinker--Talker architecture with explicit read/write decisions. A gated bridge passes committed text and contextual states to the…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 5. Cloning the voice: Laurie Anderson’s What you mean we? And postgenomic anti-essentialism

- **Authors**: Alejandra Cardenas Pacheco
- **Date / sources**: 2026-12-18 · semantic_scholar
- **Relevance**: 10 pts · Speech Generation, Recognition & Dialogue: speech synthesis, voice cloning
- **Links**: [Paper](https://www.semanticscholar.org/paper/32534084d8fd445bf3145303197a3f2ed621c14f)

The term ‘voice cloning’ names the technical reproduction of a recognisable vocal likeness while carrying a much older cultural promise of cloning as replication from an informational blueprint. This article contends that this operation is based on an essentialist conception of cloning that reduces the complex and contingent phenomenon of the voice into a replicable code. I begin with an analysis of Laurie…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 6. Improving Student Engagement Through Audio-Text Announcements

- **Authors**: Stephanie T. Wynn, Sherri H. Chatman, R. Davis, Lee Hardin
- **Date / sources**: 2026-12-17 · semantic_scholar
- **Relevance**: 10 pts · Audio Understanding & Reasoning: audio-text
- **Links**: [Paper](https://www.semanticscholar.org/paper/757c9dd70245638e6773612221d02cde33877499) · [PDF](https://sehej.raise-network.com/raise/article/download/1491/955)

Student engagement is a critical predictor of academic success across all levels of nursing education; however, fostering meaningful engagement in online learning environments remains a persistent challenge. Although asynchronous learning offers flexibility, it may also contribute to reduced interaction, motivation, and accountability. As online enrollment continues to expand, innovative instructional strategies are…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 7. RAPTAN: what role in the AI Terminology?

- **Authors**: M. M. Mattioda, Vincenzo Lambertini
- **Date / sources**: 2026-12-16 · semantic_scholar
- **Relevance**: 7 pts · Speech Generation, Recognition & Dialogue: automatic speech recognition, speech translation
- **Links**: [Paper](https://www.semanticscholar.org/paper/b1c45beb345c4ab11f9308d6ef0a16a0754c92cd) · [PDF](https://ai-ling.publia.org/ai_ling/article/download/92/68)

This article adopts a critical perspective on the terminology currently used in applied artificial intelligence and aims to examine the relevance of the acronym RAPTAN (Reconnaissance Automatique de la Parole – RAP – and Traduction Automatique Neuronale – TAN), as well as the potential value of its adoption within the multilingual terminology of AI, particularly in French and Italian. One of the starting…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 8. Religious Authority, Deepfakes, and the Crisis of Hadith Validation in the Age of Artificial Intelligence

- **Authors**: Muhammad Akmal Fadhli, Indal Abror, Taufek Abdurrahman
- **Date / sources**: 2026-12-18 · semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: voice cloning
- **Links**: [Paper](https://www.semanticscholar.org/paper/55068595c81c21baf5e4febf191fd3769f61b28a) · [PDF](https://doi.org/10.18326/millati.v11i2.7745)

The rapid advancement of artificial intelligence has transformed the production, dissemination, and consumption of religious knowledge, particularly the transmission of hadith in the digital sphere. Emerging technologies such as deepfakes, voice cloning, and generative language models enable the creation of convincing textual and audiovisual religious content, posing new challenges to hadith authentication and…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 9. O USO DA INTELIGÊNCIA ARTIFICIAL GENERATIVA EM ATAQUES DE PHISHING

- **Authors**: Eduardo José Longhitano, Elton Batistão
- **Date / sources**: 2026-12-18 · semantic_scholar
- **Relevance**: 6 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake
- **Links**: [Paper](https://www.semanticscholar.org/paper/59d0aae60b5495f722ce30520b98e77d2a50ff8e) · [PDF](https://doi.org/10.31510/infa.v23i2.2552)

This article investigates the impact of Generative Artificial Intelligence (AI), highlighting Large Language Models (LLMs), on the evolution of social engineering attacks, specifically focusing on phishing. In the past, phishing attacks were carried out on a mass scale and presented language errors that made them easier for victims to identify. The main objective of this study is to analyze how easy access to AI…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 10. Self-Similarity in Immersive Human-Virtual Agent Interaction: A Systematic Review

- **Authors**: Si-Qi Guo, Fu-Zheng Yang, Di-Xuan Cui, Dominic Kao, Christos Mousas
- **Date / sources**: 2026-12-17 · semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: voice cloning
- **Links**: [Paper](https://www.semanticscholar.org/paper/9b31377a18fea9f15546a64882f37c4b440b46d0) · [PDF](https://doi.org/10.1145/3875009)

Self-similar virtual agents, those that closely resemble specific individuals, such as the user, are gaining popularity due to advances in affordable 3D avatar modeling and voice cloning technologies. Prior research suggests that people tend to respond more favorably to agents who resemble them, reflecting the well-established similarity-attraction effect. Emerging evidence indicates that familiar visual or vocal…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 11. A cross-dataset evaluation of gender, age, and regional disparities in automatic speech recognition for Luganda

- **Authors**: Peter Nabende, Sulaiman Kagumire, Caroline Kantono, J. Nakatumba-Nabende
- **Date / sources**: 2026-12-17 · semantic_scholar
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: automatic speech recognition
- **Links**: [Paper](https://www.semanticscholar.org/paper/db3f0c6547c6381e90b79cf07c0516153a64653f) · [PDF](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2026.2030611/pdf)

Automatic Speech Recognition (ASR) systems often perform unevenly across demographic groups when some groups are poorly represented in the training data. Currently, few ASR evaluations of demographic disparities exist for low-resource African languages. We present a Luganda ASR dataset collected in the four main regions of Uganda from female and male speakers of different ages and first-language backgrounds, and we…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_
