# Music / Audio Foundation Model Research Radar — 2026-12-19

> Lookback window: 2026-12-12 to 2026-12-19 · New papers: 9 · New models: 30 · relevant papers/models in window: 42/112 · raw papers/models: 166/392

Sources: arxiv=89 · semantic_scholar=77 · huggingface_models=392

## Hugging Face model signals

> Activity is not research quality; downloads/likes are adoption signals only — model cards, licenses, benchmarks, and linked papers still need manual review.

| # | Model family | Updated | Task | Score | Variants | Downloads | Likes | License |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | [666SOUNDSDESIGN/MiniMax-Music3](https://huggingface.co/666SOUNDSDESIGN/MiniMax-Music3) | 2026-12-19 | text-to-audio | 46 | 1 | 9 | 0 | unknown |
| 2 | [goldhub/YuE2-RS-FTW-4.6B_v2](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B_v2) | 2026-12-19 | text-to-audio | 43 | 3 | 136567 | 445 | cc-by-nc-sa-4.0 |
| 3 | [Yigelubiande1/ACE-Music-V1-Flash](https://huggingface.co/Yigelubiande1/ACE-Music-V1-Flash) | 2026-12-19 | text-to-audio | 42 | 1 | 0 | 0 | other |
| 4 | [adventists-ai/Sophon-Realtime-v2-29B](https://huggingface.co/adventists-ai/Sophon-Realtime-v2-29B) | 2026-12-19 | audio-to-audio | 41 | 1 | 1322 | 268 | apache-2.0 |
| 5 | [Hashim-Bhagad/voiceguard-xlsr-aasist-indic](https://huggingface.co/Hashim-Bhagad/voiceguard-xlsr-aasist-indic) | 2026-12-19 | audio-classification | 27 | 1 | 0 | 2 | cc-by-nc-4.0 |
| 6 | [ICTNLP/LiveAct](https://huggingface.co/ICTNLP/LiveAct) | 2026-12-19 | audio-to-audio | 27 | 2 | 0 | 0 | apache-2.0 |
| 7 | [ayousanz/Hojo-TTS-Light-V2-ja](https://huggingface.co/ayousanz/Hojo-TTS-Light-V2-ja) | 2026-12-19 | text-to-speech | 25 | 1 | 16 | 2 | apache-2.0 |
| 8 | [themohal/saraiki-vits-tts](https://huggingface.co/themohal/saraiki-vits-tts) | 2026-12-19 | text-to-speech | 25 | 1 | 62 | 0 | cc-by-nc-4.0 |
| 9 | [agbalu/Matoub-4B](https://huggingface.co/agbalu/Matoub-4B) | 2026-12-18 | text-to-speech | 23 | 1 | 63 | 1 | other |
| 10 | [themohal/lfm2.5-audio-saraiki](https://huggingface.co/themohal/lfm2.5-audio-saraiki) | 2026-12-19 | audio-to-audio | 22 | 1 | 0 | 0 | unknown |
| 11 | [shyngys879/KazakhTTS-OmniVoice](https://huggingface.co/shyngys879/KazakhTTS-OmniVoice) | 2026-12-18 | text-to-speech | 22 | 1 | 168 | 5 | unknown |
| 12 | [Athspi-ai/aitranslate](https://huggingface.co/Athspi-ai/aitranslate) | 2026-12-19 | audio-to-audio | 21 | 1 | 0 | 1 | cc-by-nc-4.0 |
| 13 | [adventists-ai/DuplexJev-27B](https://huggingface.co/adventists-ai/DuplexJev-27B) | 2026-12-19 | audio-text-to-text | 19 | 1 | 442 | 9 | apache-2.0 |
| 14 | [sunpebble/voices](https://huggingface.co/sunpebble/voices) | 2026-12-19 | text-to-speech | 17 | 1 | 0 | 0 | cc-by-4.0 |
| 15 | [Athspi/VoxCPM2](https://huggingface.co/Athspi/VoxCPM2) | 2026-12-19 | text-to-speech | 17 | 1 | 0 | 0 | apache-2.0 |
| 16 | [mahbubslt/mms-tts-syl-onnx](https://huggingface.co/mahbubslt/mms-tts-syl-onnx) | 2026-12-19 | text-to-speech | 17 | 1 | 0 | 0 | cc-by-nc-4.0 |
| 17 | [AshmithaRaja/mms-tts-tam-onnx](https://huggingface.co/AshmithaRaja/mms-tts-tam-onnx) | 2026-12-19 | text-to-speech | 17 | 1 | 0 | 0 | cc-by-nc-4.0 |
| 18 | [peerax11/peera-drama3-thai-gguf](https://huggingface.co/peerax11/peera-drama3-thai-gguf) | 2026-12-19 | text-to-speech | 15 | 1 | 2119 | 4 | other |
| 19 | [SpeechAntiSpoofingBenchmarks/DF_Arena_1B_V_1](https://huggingface.co/SpeechAntiSpoofingBenchmarks/DF_Arena_1B_V_1) | 2026-12-19 | audio-classification | 15 | 1 | 354 | 1 | other |
| 20 | [SpeechAntiSpoofingBenchmarks/XLS-R-1B-AntiDeepfake-NDA](https://huggingface.co/SpeechAntiSpoofingBenchmarks/XLS-R-1B-AntiDeepfake-NDA) | 2026-12-19 | audio-classification | 15 | 1 | 186 | 1 | cc-by-nc-sa-4.0 |
| 21 | [SpeechAntiSpoofingBenchmarks/MMS-300M-AntiDeepfake](https://huggingface.co/SpeechAntiSpoofingBenchmarks/MMS-300M-AntiDeepfake) | 2026-12-19 | audio-classification | 15 | 1 | 566 | 0 | cc-by-nc-sa-4.0 |
| 22 | [SpeechAntiSpoofingBenchmarks/Wav2Vec2-Large-AntiDeepfake](https://huggingface.co/SpeechAntiSpoofingBenchmarks/Wav2Vec2-Large-AntiDeepfake) | 2026-12-19 | audio-classification | 15 | 1 | 350 | 0 | cc-by-nc-sa-4.0 |
| 23 | [SpeechAntiSpoofingBenchmarks/Wav2Vec2-Small-AntiDeepfake](https://huggingface.co/SpeechAntiSpoofingBenchmarks/Wav2Vec2-Small-AntiDeepfake) | 2026-12-19 | audio-classification | 15 | 1 | 287 | 0 | cc-by-nc-sa-4.0 |
| 24 | [muhib-karim/shobdo-v3-tts](https://huggingface.co/muhib-karim/shobdo-v3-tts) | 2026-12-19 | text-to-speech | 15 | 1 | 235 | 0 | apache-2.0 |
| 25 | [SpeechAntiSpoofingBenchmarks/XLS-R-1B-AntiDeepfake](https://huggingface.co/SpeechAntiSpoofingBenchmarks/XLS-R-1B-AntiDeepfake) | 2026-12-19 | audio-classification | 15 | 1 | 234 | 0 | cc-by-nc-sa-4.0 |
| 26 | [SpeechAntiSpoofingBenchmarks/Wav2Vec2-Small-AntiDeepfake-NDA](https://huggingface.co/SpeechAntiSpoofingBenchmarks/Wav2Vec2-Small-AntiDeepfake-NDA) | 2026-12-19 | audio-classification | 15 | 1 | 225 | 0 | cc-by-nc-sa-4.0 |
| 27 | [SpeechAntiSpoofingBenchmarks/MMS-300M-AntiDeepfake-NDA](https://huggingface.co/SpeechAntiSpoofingBenchmarks/MMS-300M-AntiDeepfake-NDA) | 2026-12-19 | audio-classification | 15 | 1 | 218 | 0 | cc-by-nc-sa-4.0 |
| 28 | [SpeechAntiSpoofingBenchmarks/DF_Arena_500M_V_1](https://huggingface.co/SpeechAntiSpoofingBenchmarks/DF_Arena_500M_V_1) | 2026-12-19 | audio-classification | 15 | 1 | 218 | 0 | other |
| 29 | [SpeechAntiSpoofingBenchmarks/HuBERT-XL-AntiDeepfake](https://huggingface.co/SpeechAntiSpoofingBenchmarks/HuBERT-XL-AntiDeepfake) | 2026-12-19 | audio-classification | 15 | 1 | 212 | 0 | cc-by-nc-sa-4.0 |
| 30 | [SpeechAntiSpoofingBenchmarks/MMS-1B-AntiDeepfake-NDA](https://huggingface.co/SpeechAntiSpoofingBenchmarks/MMS-1B-AntiDeepfake-NDA) | 2026-12-19 | audio-classification | 15 | 1 | 210 | 0 | cc-by-nc-sa-4.0 |

### Model cards

#### M1. 666SOUNDSDESIGN/MiniMax-Music3

- **Created / updated**: 2026-12-19 / 2026-12-19
- **Task / library**: text-to-audio / diffusers
- **Relevance**: 46 pts · Generative Music & Audio: text-to-music, text to music, music generation
- **Adoption signals**: downloads=9 · likes=0 · trending=0.0
- **License / access**: unknown / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M2. goldhub/YuE2-RS-FTW-4.6B_v2

- **Created / updated**: 2026-10-22 / 2026-12-19
- **Task / library**: text-to-audio / unknown
- **Relevance**: 43 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license cc-by-nc-sa-4.0; community likes 21
- **Adoption signals**: downloads=136567 · likes=445 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / m-a-p/YuE2-3B
- **Variants in family**: goldhub/YuE2-RS-FTW-4.6B, goldhub/YuE2-RS-Finetunes

#### M3. Yigelubiande1/ACE-Music-V1-Flash

- **Created / updated**: 2026-12-19 / 2026-12-19
- **Task / library**: text-to-audio / ace-music
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3.5-2B-Base
- **Variants in family**: —

#### M4. adventists-ai/Sophon-Realtime-v2-29B

- **Created / updated**: 2026-12-05 / 2026-12-19
- **Task / library**: audio-to-audio / vllm
- **Relevance**: 41 pts · Speech Generation, Recognition & Dialogue: speech generation, voice cloning, speech-to-speech; model card links an arXiv paper; declares license apache-2.0; community likes 268
- **Adoption signals**: downloads=1322 · likes=268 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2612.12517](https://arxiv.org/abs/2612.12517) · [arXiv:2612.14317](https://arxiv.org/abs/2612.14317)
- **Datasets / base models**: unknown / adventists-ai/DuplexJev-27B
- **Variants in family**: —

#### M5. Hashim-Bhagad/voiceguard-xlsr-aasist-indic

- **Created / updated**: 2026-11-17 / 2026-12-19
- **Task / library**: audio-classification / onnx
- **Relevance**: 27 pts · Speech Generation, Recognition & Dialogue: voice cloning; Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=2 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: [arXiv:2110.01200](https://arxiv.org/abs/2110.01200) · [arXiv:2202.12233](https://arxiv.org/abs/2202.12233)
- **Datasets / base models**: garystafford/deepfake-audio-detection, mueller91/In-The-Wild, ai4bharat/IndicVoices, mueller91/MLAAD / facebook/wav2vec2-xls-r-300m
- **Variants in family**: —

#### M6. ICTNLP/LiveAct

- **Created / updated**: 2026-12-17 / 2026-12-19
- **Task / library**: audio-to-audio / peft
- **Relevance**: 27 pts · Speech Generation, Recognition & Dialogue: speech-to-speech, full duplex speech; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / openbmb/MiniCPM-o-4_5
- **Variants in family**: ICTNLP/CueDuet

#### M7. ayousanz/Hojo-TTS-Light-V2-ja

- **Created / updated**: 2026-12-18 / 2026-12-19
- **Task / library**: text-to-speech / unknown
- **Relevance**: 25 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license apache-2.0
- **Adoption signals**: downloads=16 · likes=2 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2612.20795](https://arxiv.org/abs/2612.20795)
- **Datasets / base models**: unknown / HojoAI/Hojo-TTS-Light-V2
- **Variants in family**: —

#### M8. themohal/saraiki-vits-tts

- **Created / updated**: 2026-10-31 / 2026-12-19
- **Task / library**: text-to-speech / transformers
- **Relevance**: 25 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=62 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / gated
- **Related papers**: —
- **Datasets / base models**: themohal/saraiki-s2s-dataset / facebook/mms-tts-urd-script_arabic
- **Variants in family**: —

#### M9. agbalu/Matoub-4B

- **Created / updated**: 2026-11-05 / 2026-12-18
- **Task / library**: text-to-speech / transformers
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=63 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M10. themohal/lfm2.5-audio-saraiki

- **Created / updated**: 2026-11-01 / 2026-12-19
- **Task / library**: audio-to-audio / liquid-audio
- **Relevance**: 22 pts · Speech Generation, Recognition & Dialogue: text-to-speech, speech-to-speech
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: unknown / gated
- **Related papers**: —
- **Datasets / base models**: themohal/saraiki-s2s-dataset / LiquidAI/LFM2.5-Audio-1.5B
- **Variants in family**: —

#### M11. shyngys879/KazakhTTS-OmniVoice

- **Created / updated**: 2026-07-09 / 2026-12-18
- **Task / library**: text-to-speech / omnivoice
- **Relevance**: 22 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning
- **Adoption signals**: downloads=168 · likes=5 · trending=0.0
- **License / access**: unknown / gated
- **Related papers**: —
- **Datasets / base models**: ai4kazakh/ISSAI_KazakhTTS2 / k2-fsa/OmniVoice
- **Variants in family**: —

#### M12. Athspi-ai/aitranslate

- **Created / updated**: 2026-12-16 / 2026-12-19
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 21 pts · Speech Generation, Recognition & Dialogue: speech translation, speech-to-speech; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M13. adventists-ai/DuplexJev-27B

- **Created / updated**: 2026-12-05 / 2026-12-19
- **Task / library**: audio-text-to-text / vllm
- **Relevance**: 19 pts · Audio & Speech Language Models: speech llm; model card links an arXiv paper; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=442 · likes=9 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2610.02638](https://arxiv.org/abs/2610.02638)
- **Datasets / base models**: unknown / Qwen/Qwen3.8-27B
- **Variants in family**: —

#### M14. sunpebble/voices

- **Created / updated**: 2026-12-19 / 2026-12-19
- **Task / library**: text-to-speech / unknown
- **Relevance**: 17 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license cc-by-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-4.0 / public
- **Related papers**: [arXiv:2306.10097](https://arxiv.org/abs/2306.10097)
- **Datasets / base models**: unknown / kyutai/pocket-tts-without-voice-cloning, myned-ai/pocket-tts-greek
- **Variants in family**: —

#### M15. Athspi/VoxCPM2

- **Created / updated**: 2026-12-19 / 2026-12-19
- **Task / library**: text-to-speech / voxcpm
- **Relevance**: 17 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2509.24650](https://arxiv.org/abs/2509.24650)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M16. mahbubslt/mms-tts-syl-onnx

- **Created / updated**: 2026-12-19 / 2026-12-19
- **Task / library**: text-to-speech / transformers.js
- **Relevance**: 17 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / facebook/mms-tts-syl
- **Variants in family**: —

#### M17. AshmithaRaja/mms-tts-tam-onnx

- **Created / updated**: 2026-12-19 / 2026-12-19
- **Task / library**: text-to-speech / transformers.js
- **Relevance**: 17 pts · Generative Music & Audio: text-to-audio; Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / facebook/mms-tts-tam
- **Variants in family**: —

#### M18. peerax11/peera-drama3-thai-gguf

- **Created / updated**: 2026-12-18 / 2026-12-19
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=2119 · likes=4 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/drama-3
- **Variants in family**: —

#### M19. SpeechAntiSpoofingBenchmarks/DF_Arena_1B_V_1

- **Created / updated**: 2026-06-25 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license other
- **Adoption signals**: downloads=354 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2603.06164](https://arxiv.org/abs/2603.06164)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M20. SpeechAntiSpoofingBenchmarks/XLS-R-1B-AntiDeepfake-NDA

- **Created / updated**: 2026-06-09 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=186 · likes=1 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: [arXiv:2506.21090](https://arxiv.org/abs/2506.21090)
- **Datasets / base models**: unknown / nii-yamagishilab/xls-r-1b-anti-deepfake-nda
- **Variants in family**: —

#### M21. SpeechAntiSpoofingBenchmarks/MMS-300M-AntiDeepfake

- **Created / updated**: 2026-06-09 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=566 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: [arXiv:2506.21090](https://arxiv.org/abs/2506.21090)
- **Datasets / base models**: unknown / nii-yamagishilab/mms-300m-anti-deepfake
- **Variants in family**: —

#### M22. SpeechAntiSpoofingBenchmarks/Wav2Vec2-Large-AntiDeepfake

- **Created / updated**: 2026-06-09 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=350 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: [arXiv:2506.21090](https://arxiv.org/abs/2506.21090)
- **Datasets / base models**: unknown / nii-yamagishilab/wav2vec-large-anti-deepfake
- **Variants in family**: —

#### M23. SpeechAntiSpoofingBenchmarks/Wav2Vec2-Small-AntiDeepfake

- **Created / updated**: 2026-06-09 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=287 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: [arXiv:2506.21090](https://arxiv.org/abs/2506.21090)
- **Datasets / base models**: unknown / nii-yamagishilab/wav2vec-small-anti-deepfake
- **Variants in family**: —

#### M24. muhib-karim/shobdo-v3-tts

- **Created / updated**: 2026-12-17 / 2026-12-19
- **Task / library**: text-to-speech / qwen-tts
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=235 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: SUST-CSE-Speech/SUBAK.KO, SPRINGLab/IndicTTS_Bengali / Qwen/Qwen3-TTS-12Hz-0.6B-Base
- **Variants in family**: —

#### M25. SpeechAntiSpoofingBenchmarks/XLS-R-1B-AntiDeepfake

- **Created / updated**: 2026-06-09 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=234 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: [arXiv:2506.21090](https://arxiv.org/abs/2506.21090)
- **Datasets / base models**: unknown / nii-yamagishilab/xls-r-1b-anti-deepfake
- **Variants in family**: —

#### M26. SpeechAntiSpoofingBenchmarks/Wav2Vec2-Small-AntiDeepfake-NDA

- **Created / updated**: 2026-06-09 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=225 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: [arXiv:2506.21090](https://arxiv.org/abs/2506.21090)
- **Datasets / base models**: unknown / nii-yamagishilab/wav2vec-small-anti-deepfake-nda
- **Variants in family**: —

#### M27. SpeechAntiSpoofingBenchmarks/MMS-300M-AntiDeepfake-NDA

- **Created / updated**: 2026-06-09 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=218 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: [arXiv:2506.21090](https://arxiv.org/abs/2506.21090)
- **Datasets / base models**: unknown / nii-yamagishilab/mms-300m-anti-deepfake-nda
- **Variants in family**: —

#### M28. SpeechAntiSpoofingBenchmarks/DF_Arena_500M_V_1

- **Created / updated**: 2026-06-25 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license other
- **Adoption signals**: downloads=218 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2603.06164](https://arxiv.org/abs/2603.06164)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M29. SpeechAntiSpoofingBenchmarks/HuBERT-XL-AntiDeepfake

- **Created / updated**: 2026-06-09 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=212 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: [arXiv:2506.21090](https://arxiv.org/abs/2506.21090)
- **Datasets / base models**: unknown / nii-yamagishilab/hubert-xlarge-anti-deepfake
- **Variants in family**: —

#### M30. SpeechAntiSpoofingBenchmarks/MMS-1B-AntiDeepfake-NDA

- **Created / updated**: 2026-06-09 / 2026-12-19
- **Task / library**: audio-classification / unknown
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=210 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: [arXiv:2506.21090](https://arxiv.org/abs/2506.21090)
- **Datasets / base models**: unknown / nii-yamagishilab/mms-1b-anti-deepfake-nda
- **Variants in family**: —

## Research signals

- Speech Generation, Recognition & Dialogue: 5 papers
- Audio Understanding & Reasoning: 3 papers
- Evaluation, Alignment, Safety & Copyright: 2 papers
- Generative Music & Audio: 2 papers
- Audio & Speech Language Models: 1 papers

## Quick scan

| # | Paper | Date | Score | Topics | Code |
|---:|---|---|---:|---|---|
| 1 | [ReplayBench: Can Audio Large Language Models Detect Speech Deepfakes and Replay Attacks?](https://arxiv.org/abs/2612.20888) | 2026-12-13 | 35 | Audio & Speech Language Models, Audio Understanding & Reasoning, Evaluation, Alignment, Safety & Copyright | — |
| 2 | [BED: Boundary and Expansion Driven Framework for Accelerating Speech Generation](https://arxiv.org/abs/2612.21896) | 2026-12-14 | 16 | Speech Generation, Recognition & Dialogue | — |
| 3 | [AASIST4: A Large-Scale Study of Speech Deepfake Detection across Foundation Models, Data and Benchmarks](https://arxiv.org/abs/2612.23279) | 2026-12-14 | 15 | Evaluation, Alignment, Safety & Copyright | [repo](https://github.com/lab260ai/AASIST4) |
| 4 | [Fish Audio Realtime1-Mini Technical Report](https://arxiv.org/abs/2612.21664) | 2026-12-14 | 14 | Audio Understanding & Reasoning, Speech Generation, Recognition & Dialogue | [repo](https://github.com/fishaudio/fish-realtime) |
| 5 | [Audio Event Retrieval using Latent Sparse Terms](https://arxiv.org/abs/2612.20996) | 2026-12-13 | 13 | Generative Music & Audio, Audio Understanding & Reasoning | — |
| 6 | [Legal Ontologies and the Reconfiguration of Property Rights in AI Voice Cloning](https://www.semanticscholar.org/paper/13f119d7a89be028f0dd6c3b2c20fde967da5441) | 2026-12-15 | 12 | Speech Generation, Recognition & Dialogue | — |
| 7 | [Evaluating the quality of AI-generated simultaneous interpreting](https://www.semanticscholar.org/paper/a2d9b63f19cc341c2d274d8955cb5090ef774039) | 2026-12-16 | 10 | Speech Generation, Recognition & Dialogue | — |
| 8 | [STOMA: a multi-speaker Greek speech corpus](https://www.semanticscholar.org/paper/eaa24c53d5574fcfb25ac95dd83bc20ad0b84990) | 2026-12-17 | 9 | Speech Generation, Recognition & Dialogue | — |
| 9 | [Music Emotion Recognition Using Interpretable MIDI Features: An Empirical Study of 6,000 XMIDI Files](https://arxiv.org/abs/2612.28653) | 2026-12-17 | 6 | Generative Music & Audio | — |

## Paper cards

### 1. ReplayBench: Can Audio Large Language Models Detect Speech Deepfakes and Replay Attacks?

- **Authors**: Yuankun Xie, Xiaoxuan Guo, Shaole Li, Siqing Qin, Xiaopeng Wang, Kong Aik Lee
- **Date / sources**: 2026-12-13 · arxiv, semantic_scholar
- **Relevance**: 35 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake, speech deepfake; Audio & Speech Language Models: audio large language model; Audio Understanding & Reasoning: audio question answering; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.20888) · [PDF](https://arxiv.org/pdf/2612.20888v2)

Audio large language models (ALLMs) enable real-time, full-duplex dialogue. Before acting on sensitive requests, voice assistants must verify the speaker's identity without interrupting the conversation. Can ALLMs support this check by detecting spoofed speech directly? Prior studies have evaluated ALLMs on audio deepfake detection (ADD), but few have examined replay attack detection (RAD). Both human and synthetic…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 2. BED: Boundary and Expansion Driven Framework for Accelerating Speech Generation

- **Authors**: Dongfu Song, Zhiyu Cui, Mingyu Zhao, Yixuan Zhou, Zijian Lin, Zhiyong Wu
- **Date / sources**: 2026-12-14 · arxiv, semantic_scholar
- **Relevance**: 16 pts · Speech Generation, Recognition & Dialogue: speech generation, text-to-speech; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.21896) · [PDF](https://arxiv.org/pdf/2612.21896v1)

Diffusion and flow matching based text-to-speech (TTS) models have achieved strong generation quality across both non-autoregressive and autoregressive architectures, yet their iterative sampling process remains a major latency bottleneck. Average velocity modeling serves as an effective acceleration mechanism for flow-matching-based TTS models, while current methodologies typically rely on instantaneous velocity…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 3. AASIST4: A Large-Scale Study of Speech Deepfake Detection across Foundation Models, Data and Benchmarks

- **Authors**: Kirill Borodin, Maxim Maslov, Vasilii Kudryavtsev, German Berezin, Ksenia Lysikova, Nikita Vasiliev, Ivan Viakhirev, Grach Mkrtchian
- **Date / sources**: 2026-12-14 · arxiv, semantic_scholar
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: speech deepfake; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.23279) · [PDF](https://arxiv.org/pdf/2612.23279v1) · [Code 1](https://github.com/lab260ai/AASIST4)

Speech deepfake detectors that look solved on their own benchmark break down on audio from new generators, languages and channels, which is exactly where they are needed. We present AASIST4, a speech deepfake detector that generalises: a W2V-BERT 2.0 front-end with a scaled, deeper AASIST graph back-end, trained on 26,000 hours from 42 corpora in more than 40 languages. We evaluate it on 15 public test benchmarks,…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 4. Fish Audio Realtime1-Mini Technical Report

- **Authors**: Yifan Cheng, Shijia Liao, Jiahua Liu, Qingzheng Wang, Chang Zeng, Haoyang Zhang, Xiangyu Zhang, Xin Chen et al.
- **Date / sources**: 2026-12-14 · arxiv, semantic_scholar
- **Relevance**: 14 pts · Speech Generation, Recognition & Dialogue: speech-to-speech; Audio Understanding & Reasoning: audio-text; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.21664) · [PDF](https://arxiv.org/pdf/2612.21664v1) · [Code 1](https://github.com/fishaudio/fish-realtime)

We present Fish Audio Realtime1-Mini, the speech-in, text-out reasoning model behind Fish Audio's full-duplex real-time voice agent. It pairs a causal streaming audio encoder with Realtime1-Mini-Thinker, a 35B-A3B hybrid linear-attention mixture-of-experts language model that reasons in an explicit thinking block before it replies or calls a tool. We convert a pre-trained non-causal audio encoder into a causal one,…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 5. Audio Event Retrieval using Latent Sparse Terms

- **Authors**: Reihaneh Iranmanesh, Debashish Chakraborty, Andrew Yates, Eugene Yang, William Walden, Reno Kriz, Alexander Martin, Ophir Frieder et al.
- **Date / sources**: 2026-12-13 · arxiv, semantic_scholar
- **Relevance**: 13 pts · Generative Music & Audio: text-to-audio; Audio Understanding & Reasoning: audio-text; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.20996) · [PDF](https://arxiv.org/pdf/2612.20996v1)

Text-to-audio event retrieval matches natural-language queries against audio recordings. Current systems rely on dense embeddings, which standard inverted-index search cannot serve. We introduce Retrieval Over Audio using latent Sparse Terms, a post-hoc method that extracts a shared sparse vocabulary from a frozen audio-text encoder. We train a top-k sparse autoencoder (SAE) on the encoder's embeddings and read each…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 6. Legal Ontologies and the Reconfiguration of Property Rights in AI Voice Cloning

- **Authors**: Shi-Xing Li, Shuo Zhang
- **Date / sources**: 2026-12-15 · semantic_scholar
- **Relevance**: 12 pts · Speech Generation, Recognition & Dialogue: voice cloning
- **Links**: [Paper](https://www.semanticscholar.org/paper/13f119d7a89be028f0dd6c3b2c20fde967da5441) · [PDF](https://journal.innoviair.cn/index.php/AAIR/article/download/143/101)

Voice cloning detaches a voice from its producer and makes the detached signal transactable at scale. Courts answer by analogy, forcing the clone into the nearest inherited category: likeness, property, or copyright. Drawing on Hohfeld's decomposition of jural relations, this article argues that the analogical method misdescribes the artefact. A clone is neither the person nor a recording but a modelled capacity to…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 7. Evaluating the quality of AI-generated simultaneous interpreting

- **Authors**: Ghada Chadarevian, Lucía Ruiz Rosendo, Maider Nieves Sobrado
- **Date / sources**: 2026-12-16 · semantic_scholar
- **Relevance**: 10 pts · Speech Generation, Recognition & Dialogue: speech translation, speech-to-speech
- **Links**: [Paper](https://www.semanticscholar.org/paper/a2d9b63f19cc341c2d274d8955cb5090ef774039)

As technologies in speech recognition and machine translation continue to advance, their possible application in conference interpreting has attracted growing interest. This study adopted a mixed-methods approach to evaluate the automatic simultaneous interpreting produced by an AI-powered real-time platform for speeches delivered at the 77th World Health Assembly. The results show that the platform is not effective…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 8. STOMA: a multi-speaker Greek speech corpus

- **Authors**: Michail Raptakis, Stavroula Maria Moutzouri, C. Giannaros, Anastasia Kechagia, Olympia Simantiraki, Alexandros Angelakis, Y. Stylianou, George P. Kafentzis et al.
- **Date / sources**: 2026-12-17 · semantic_scholar
- **Relevance**: 9 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech
- **Links**: [Paper](https://www.semanticscholar.org/paper/eaa24c53d5574fcfb25ac95dd83bc20ad0b84990) · [PDF](https://doi.org/10.1007/s10579-026-09973-1)

This paper introduces STOMA, a new multi-speaker Greek speech corpus designed to advance research in text-to-speech synthesis and related speech technologies for Greek, an under-resourced language. The corpus comprises approximately 23 hours of controlled, studio-recorded read speech from six native speakers (three male and three female), captured under controlled studio conditions using a dual-booth setup to ensure…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 9. Music Emotion Recognition Using Interpretable MIDI Features: An Empirical Study of 6,000 XMIDI Files

- **Authors**: Abiola Mayokun Aderoju, Great Linus Etim, Adekunle Oyewumi Ojewande, Mba Obasi Odim
- **Date / sources**: 2026-12-17 · arxiv, semantic_scholar
- **Relevance**: 6 pts · Generative Music & Audio: music generation; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.28653) · [PDF](https://arxiv.org/pdf/2612.28653v1)

Background: Music conveys emotions such as joy, sadness and fear, and machine learning can help recognise them for music recommendation, film scoring and music generation. However, many models work on audio, where the musical cues behind a prediction are hard to identify. MIDI files record notes, timing, loudness and instruments directly, making interpretable analysis possible. This study examined whether machine…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_
