# Music / Audio Foundation Model Research Radar — 2026-12-18

> Lookback window: 2026-12-11 to 2026-12-18 · New papers: 12 · New models: 30 · relevant papers/models in window: 44/94 · raw papers/models: 159/393

Sources: arxiv=94 · semantic_scholar=65 · huggingface_models=393

## Hugging Face model signals

> Activity is not research quality; downloads/likes are adoption signals only — model cards, licenses, benchmarks, and linked papers still need manual review.

| # | Model family | Updated | Task | Score | Variants | Downloads | Likes | License |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | [MusicForge/ace-music-v1-flash-mlx-4bit](https://huggingface.co/MusicForge/ace-music-v1-flash-mlx-4bit) | 2026-12-18 | text-to-audio | 42 | 1 | 0 | 0 | other |
| 2 | [jayPark777/AXON-Labs-YuE2-RS-FTW-4.6B-INT8-HiFi](https://huggingface.co/jayPark777/AXON-Labs-YuE2-RS-FTW-4.6B-INT8-HiFi) | 2026-12-18 | text-to-audio | 42 | 1 | 0 | 0 | cc-by-nc-sa-4.0 |
| 3 | [valdj/Heartmula-LORA-Script](https://huggingface.co/valdj/Heartmula-LORA-Script) | 2026-12-18 | text-to-audio | 42 | 1 | 0 | 0 | apache-2.0 |
| 4 | [edwixx/realtime1-nano-0.9b-omni](https://huggingface.co/edwixx/realtime1-nano-0.9b-omni) | 2026-12-18 | audio-text-to-text | 41 | 2 | 106 | 1 | other |
| 5 | [Zyphra/ZONOS3-Mini](https://huggingface.co/Zyphra/ZONOS3-Mini) | 2026-12-18 | text-to-speech | 40 | 1 | 370920 | 502 | apache-2.0 |
| 6 | [Nikhil-kumar22/indic-ultravox-bridge](https://huggingface.co/Nikhil-kumar22/indic-ultravox-bridge) | 2026-12-18 | audio-text-to-text | 31 | 1 | 15 | 0 | other |
| 7 | [KonoyoBC/TWNM](https://huggingface.co/KonoyoBC/TWNM) | 2026-12-18 | audio-text-to-text | 31 | 1 | 0 | 0 | apache-2.0 |
| 8 | [swmt/duplex-noise-bench-heads](https://huggingface.co/swmt/duplex-noise-bench-heads) | 2026-12-18 | audio-classification | 29 | 1 | 0 | 1 | apache-2.0 |
| 9 | [edwixx/halo-1.1b-mlx-8bit](https://huggingface.co/edwixx/halo-1.1b-mlx-8bit) | 2026-12-18 | audio-text-to-text | 29 | 2 | 0 | 0 | apache-2.0 |
| 10 | [JDlondon/Realtime1-mini-Thinker-NVFP4-W4A16](https://huggingface.co/JDlondon/Realtime1-mini-Thinker-NVFP4-W4A16) | 2026-12-18 | audio-text-to-text | 29 | 1 | 0 | 0 | other |
| 11 | [kkcc-x/Alice-Live](https://huggingface.co/kkcc-x/Alice-Live) | 2026-12-18 | text-to-speech | 28 | 1 | 1253 | 26 | other |
| 12 | [infosave/Haru-4B-cmf](https://huggingface.co/infosave/Haru-4B-cmf) | 2026-12-18 | audio-to-audio | 27 | 1 | 739 | 4 | apache-2.0 |
| 13 | [BricksDisplay/chatterbox-multilingual-ONNX](https://huggingface.co/BricksDisplay/chatterbox-multilingual-ONNX) | 2026-12-18 | text-to-speech | 25 | 1 | 24 | 0 | mit |
| 14 | [ayousanz/Hojo-TTS-Light-V2-ja](https://huggingface.co/ayousanz/Hojo-TTS-Light-V2-ja) | 2026-12-18 | text-to-speech | 25 | 1 | 0 | 0 | other |
| 15 | [mradermacher/Clairvoyance-2b-GGUF](https://huggingface.co/mradermacher/Clairvoyance-2b-GGUF) | 2026-12-18 | automatic-speech-recognition | 22 | 1 | 1494 | 1 | other |
| 16 | [Kiraminev/mms-tts-tat-tatartts-120m](https://huggingface.co/Kiraminev/mms-tts-tat-tatartts-120m) | 2026-12-18 | text-to-speech | 19 | 2 | 39 | 0 | cc-by-nc-4.0 |
| 17 | [infosave/VoXtream3-cmf](https://huggingface.co/infosave/VoXtream3-cmf) | 2026-12-18 | text-to-speech | 17 | 1 | 135 | 2 | cc-by-nc-4.0 |
| 18 | [DongLao/DongLao-TTS-v1-q8_0-gguf](https://huggingface.co/DongLao/DongLao-TTS-v1-q8_0-gguf) | 2026-12-18 | text-to-speech | 17 | 4 | 1318 | 0 | mit |
| 19 | [DongLao/DongLao-TTS-v1](https://huggingface.co/DongLao/DongLao-TTS-v1) | 2026-12-18 | text-to-speech | 17 | 1 | 0 | 0 | mit |
| 20 | [keochansothea/VoxCPM2](https://huggingface.co/keochansothea/VoxCPM2) | 2026-12-18 | text-to-speech | 17 | 1 | 0 | 0 | apache-2.0 |
| 21 | [peerax11/peera-drama3-thai-gguf](https://huggingface.co/peerax11/peera-drama3-thai-gguf) | 2026-12-18 | text-to-speech | 15 | 1 | 0 | 4 | other |
| 22 | [MLOpsMENA/Masry-Speech](https://huggingface.co/MLOpsMENA/Masry-Speech) | 2026-12-18 | text-to-speech | 15 | 1 | 197 | 3 | apache-2.0 |
| 23 | [infosave/OmniVoice-cmf](https://huggingface.co/infosave/OmniVoice-cmf) | 2026-12-18 | text-to-speech | 15 | 1 | 2007 | 2 | cc-by-nc-4.0 |
| 24 | [mradermacher/Qwen3-TTS-12Hz-1.7B-Vi-1.1-GGUF](https://huggingface.co/mradermacher/Qwen3-TTS-12Hz-1.7B-Vi-1.1-GGUF) | 2026-12-18 | text-to-speech | 15 | 1 | 0 | 0 | cc-by-nc-4.0 |
| 25 | [lab260/spectra_0](https://huggingface.co/lab260/spectra_0) | 2026-12-17 | audio-classification | 15 | 3 | 1569 | 22 | cc-by-nc-4.0 |
| 26 | [neumosys/neume-singer-flash](https://huggingface.co/neumosys/neume-singer-flash) | 2026-12-18 | text-to-audio | 14 | 1 | 0 | 2 | cc-by-nc-4.0 |
| 27 | [mimba/mimba-tune](https://huggingface.co/mimba/mimba-tune) | 2026-12-18 | text-to-audio | 14 | 1 | 0 | 0 | other |
| 28 | [liam2828/Talos-Voice-7B](https://huggingface.co/liam2828/Talos-Voice-7B) | 2026-12-18 | audio-to-audio | 13 | 1 | 6 | 1 | other |
| 29 | [Tamarillo/voice-deepfake-guard-small-en](https://huggingface.co/Tamarillo/voice-deepfake-guard-small-en) | 2026-12-18 | audio-classification | 13 | 1 | 373 | 0 | apache-2.0 |
| 30 | [Tamarillo/voice-deepfake-guard-base](https://huggingface.co/Tamarillo/voice-deepfake-guard-base) | 2026-12-18 | audio-classification | 13 | 1 | 295 | 0 | apache-2.0 |

### Model cards

#### M1. MusicForge/ace-music-v1-flash-mlx-4bit

- **Created / updated**: 2026-12-18 / 2026-12-18
- **Task / library**: text-to-audio / mlx
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Music/ACE-Music-V1-Flash
- **Variants in family**: —

#### M2. jayPark777/AXON-Labs-YuE2-RS-FTW-4.6B-INT8-HiFi

- **Created / updated**: 2026-12-13 / 2026-12-18
- **Task / library**: text-to-audio / comfyui
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / goldhub/YuE2-RS-FTW-4.6B, m-a-p/YuE2-3B
- **Variants in family**: —

#### M3. valdj/Heartmula-LORA-Script

- **Created / updated**: 2026-12-18 / 2026-12-18
- **Task / library**: text-to-audio / pytorch
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / HeartMuLa/HeartMuLa-oss-3B
- **Variants in family**: —

#### M4. edwixx/realtime1-nano-0.9b-omni

- **Created / updated**: 2026-12-16 / 2026-12-18
- **Task / library**: audio-text-to-text / unknown
- **Relevance**: 41 pts · Audio & Speech Language Models: audio language model, audio-language model; Speech Generation, Recognition & Dialogue: full duplex speech; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license other
- **Adoption signals**: downloads=106 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3.5-0.8B, CohereLabs/cohere-transcribe-2.0-nano
- **Variants in family**: edwixx/halo-1.1b

#### M5. Zyphra/ZONOS3-Mini

- **Created / updated**: 2026-11-09 / 2026-12-18
- **Task / library**: text-to-speech / zonos3
- **Relevance**: 40 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; Generative Music & Audio: text-to-audio; model card links an arXiv paper; declares license apache-2.0
- **Adoption signals**: downloads=370920 · likes=502 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2611.16525](https://arxiv.org/abs/2611.16525)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M6. Nikhil-kumar22/indic-ultravox-bridge

- **Created / updated**: 2026-12-17 / 2026-12-18
- **Task / library**: audio-text-to-text / unknown
- **Relevance**: 31 pts · Audio & Speech Language Models: audio language model, audio-language model; model card links an arXiv paper; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license other
- **Adoption signals**: downloads=15 · likes=0 · trending=0.0
- **License / access**: other / gated
- **Related papers**: [arXiv:2208.11761](https://arxiv.org/abs/2208.11761) · [arXiv:2402.06619](https://arxiv.org/abs/2402.06619) · [arXiv:2401.15006](https://arxiv.org/abs/2401.15006)
- **Datasets / base models**: ai4bharat/kathbath, openslr/librispeech_asr, CohereForAI/aya_dataset, ai4bharat/indic-instruct-data-v0.1 / krutrim-ai-labs/Krutrim-1-instruct, ai4bharat/IndicConformer
- **Variants in family**: —

#### M7. KonoyoBC/TWNM

- **Created / updated**: 2026-12-16 / 2026-12-18
- **Task / library**: audio-text-to-text / pytorch
- **Relevance**: 31 pts · Audio & Speech Language Models: audio language model, audio-language model; model card links an arXiv paper; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2601.02954](https://arxiv.org/abs/2601.02954)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M8. swmt/duplex-noise-bench-heads

- **Created / updated**: 2026-11-30 / 2026-12-18
- **Task / library**: audio-classification / pytorch
- **Relevance**: 29 pts · Speech Generation, Recognition & Dialogue: full duplex speech; Audio & Speech Language Models: speech llm; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M9. edwixx/halo-1.1b-mlx-8bit

- **Created / updated**: 2026-12-18 / 2026-12-18
- **Task / library**: audio-text-to-text / mlx
- **Relevance**: 29 pts · Audio & Speech Language Models: audio language model, audio-language model; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / edwixx/halo-1.1b
- **Variants in family**: edwixx/halo-1.1b-mlx-4bit

#### M10. JDlondon/Realtime1-mini-Thinker-NVFP4-W4A16

- **Created / updated**: 2026-12-18 / 2026-12-18
- **Task / library**: audio-text-to-text / unknown
- **Relevance**: 29 pts · Audio & Speech Language Models: audio language model, audio-language model; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/realtime1-mini-thinker
- **Variants in family**: —

#### M11. kkcc-x/Alice-Live

- **Created / updated**: 2026-12-13 / 2026-12-18
- **Task / library**: text-to-speech / unknown
- **Relevance**: 28 pts · Speech Generation, Recognition & Dialogue: speech generation, text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license other; community likes 26
- **Adoption signals**: downloads=1253 · likes=26 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2612.28911](https://arxiv.org/abs/2612.28911)
- **Datasets / base models**: unknown / fishaudio/s2-pro, FacebookAI/xlm-roberta-base
- **Variants in family**: —

#### M12. infosave/Haru-4B-cmf

- **Created / updated**: 2026-11-14 / 2026-12-18
- **Task / library**: audio-to-audio / cortiq
- **Relevance**: 27 pts · Speech Generation, Recognition & Dialogue: speech-to-speech, full duplex speech; declares license apache-2.0
- **Adoption signals**: downloads=739 · likes=4 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / higurashi-ai/Haru-4B
- **Variants in family**: —

#### M13. BricksDisplay/chatterbox-multilingual-ONNX

- **Created / updated**: 2026-05-31 / 2026-12-18
- **Task / library**: text-to-speech / chatterbox
- **Relevance**: 25 pts · Speech Generation, Recognition & Dialogue: speech generation, text-to-speech (pipeline tag), voice cloning; declares license mit
- **Adoption signals**: downloads=24 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / ResembleAI/chatterbox
- **Variants in family**: —

#### M14. ayousanz/Hojo-TTS-Light-V2-ja

- **Created / updated**: 2026-12-18 / 2026-12-18
- **Task / library**: text-to-speech / unknown
- **Relevance**: 25 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / gated
- **Related papers**: [arXiv:2612.20795](https://arxiv.org/abs/2612.20795) · [arXiv:2501.15907](https://arxiv.org/abs/2501.15907) · [arXiv:2305.18802](https://arxiv.org/abs/2305.18802) · [arXiv:2010.11567](https://arxiv.org/abs/2010.11567) · [arXiv:2205.12446](https://arxiv.org/abs/2205.12446)
- **Datasets / base models**: unknown / HojoAI/Hojo-TTS-Light-V2
- **Variants in family**: —

#### M15. mradermacher/Clairvoyance-2b-GGUF

- **Created / updated**: 2026-12-09 / 2026-12-18
- **Task / library**: automatic-speech-recognition / transformers
- **Relevance**: 22 pts · Audio Understanding & Reasoning: audio-text, multimodal audio; declares license other; Speech Generation, Recognition & Dialogue: automatic speech recognition (pipeline tag)
- **Adoption signals**: downloads=1494 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: facebook/voxpopuli / sumergoconicio/Clairvoyance-2b
- **Variants in family**: —

#### M16. Kiraminev/mms-tts-tat-tatartts-120m

- **Created / updated**: 2026-12-11 / 2026-12-18
- **Task / library**: text-to-speech / transformers
- **Relevance**: 19 pts · Generative Music & Audio: text-to-audio; model card links an arXiv paper; Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag); declares license cc-by-nc-4.0
- **Adoption signals**: downloads=39 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: [arXiv:2305.13516](https://arxiv.org/abs/2305.13516)
- **Datasets / base models**: issai/TatarTTS / facebook/mms-tts-tat
- **Variants in family**: Kiraminev/mms-tts-tat-onnx

#### M17. infosave/VoXtream3-cmf

- **Created / updated**: 2026-12-08 / 2026-12-18
- **Task / library**: text-to-speech / cortiq
- **Relevance**: 17 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=135 · likes=2 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: [arXiv:2612.07804](https://arxiv.org/abs/2612.07804)
- **Datasets / base models**: unknown / herimor/voxtream3
- **Variants in family**: —

#### M18. DongLao/DongLao-TTS-v1-q8_0-gguf

- **Created / updated**: 2026-12-17 / 2026-12-18
- **Task / library**: text-to-speech / donglaotts
- **Relevance**: 17 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license mit
- **Adoption signals**: downloads=1318 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: [arXiv:2104.09864](https://arxiv.org/abs/2104.09864) · [arXiv:2306.06546](https://arxiv.org/abs/2306.06546) · [arXiv:2406.11838](https://arxiv.org/abs/2406.11838) · [arXiv:2505.16932](https://arxiv.org/abs/2505.16932) · [arXiv:2505.18825](https://arxiv.org/abs/2505.18825) · [arXiv:2506.04152](https://arxiv.org/abs/2506.04152) · [arXiv:2509.06926](https://arxiv.org/abs/2509.06926)
- **Datasets / base models**: DongLao/DongLaoAudio-Vi-5000h, DongLao/DongLaoAudio-Vi-En-2000h / DongLao/DongLao-TTS-v1
- **Variants in family**: DongLao/DongLao-TTS-v1-f16-gguf, DongLao/DongLao-TTS-v1-f32-gguf, DongLao/DongLao-TTS-v1-onnx

#### M19. DongLao/DongLao-TTS-v1

- **Created / updated**: 2026-12-17 / 2026-12-18
- **Task / library**: text-to-speech / donglaotts
- **Relevance**: 17 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license mit
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: [arXiv:2509.06926](https://arxiv.org/abs/2509.06926) · [arXiv:2306.06546](https://arxiv.org/abs/2306.06546) · [arXiv:2505.18825](https://arxiv.org/abs/2505.18825) · [arXiv:2406.11838](https://arxiv.org/abs/2406.11838) · [arXiv:2104.09864](https://arxiv.org/abs/2104.09864) · [arXiv:2505.16932](https://arxiv.org/abs/2505.16932) · [arXiv:2506.04152](https://arxiv.org/abs/2506.04152)
- **Datasets / base models**: DongLao/DongLaoAudio-Vi-5000h, DongLao/DongLaoAudio-Vi-En-2000h / unknown
- **Variants in family**: —

#### M20. keochansothea/VoxCPM2

- **Created / updated**: 2026-12-18 / 2026-12-18
- **Task / library**: text-to-speech / voxcpm
- **Relevance**: 17 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; model card links an arXiv paper; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2509.24650](https://arxiv.org/abs/2509.24650)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M21. peerax11/peera-drama3-thai-gguf

- **Created / updated**: 2026-12-18 / 2026-12-18
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=0 · likes=4 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/drama-3
- **Variants in family**: —

#### M22. MLOpsMENA/Masry-Speech

- **Created / updated**: 2026-10-03 / 2026-12-18
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=197 · likes=3 · trending=0.0
- **License / access**: apache-2.0 / gated
- **Related papers**: —
- **Datasets / base models**: unknown / openbmb/VoxCPM2
- **Variants in family**: —

#### M23. infosave/OmniVoice-cmf

- **Created / updated**: 2026-11-15 / 2026-12-18
- **Task / library**: text-to-speech / cortiq
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=2007 · likes=2 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / k2-fsa/OmniVoice
- **Variants in family**: —

#### M24. mradermacher/Qwen3-TTS-12Hz-1.7B-Vi-1.1-GGUF

- **Created / updated**: 2026-12-18 / 2026-12-18
- **Task / library**: text-to-speech / transformers
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / beyoru/Qwen3-TTS-12Hz-1.7B-Vi-1.1
- **Variants in family**: —

#### M25. lab260/spectra_0

- **Created / updated**: 2026-01-18 / 2026-12-17
- **Task / library**: audio-classification / pytorch
- **Relevance**: 15 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; model card links an arXiv paper; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=1569 · likes=22 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: [arXiv:2612.23279](https://arxiv.org/abs/2612.23279)
- **Datasets / base models**: unknown / facebook/wav2vec2-xls-r-300m
- **Variants in family**: lab260/Spectra-AASIST3, lab260/Spectra-AASIST

#### M26. neumosys/neume-singer-flash

- **Created / updated**: 2026-12-14 / 2026-12-18
- **Task / library**: text-to-audio / pytorch
- **Relevance**: 14 pts · Generative Music & Audio: text-to-audio (pipeline tag), singing voice synthesis; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=2 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M27. mimba/mimba-tune

- **Created / updated**: 2026-11-07 / 2026-12-18
- **Task / library**: text-to-audio / peft
- **Relevance**: 14 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / gated
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Step/Ace-Step1.5
- **Variants in family**: —

#### M28. liam2828/Talos-Voice-7B

- **Created / updated**: 2026-12-17 / 2026-12-18
- **Task / library**: audio-to-audio / moshi
- **Relevance**: 13 pts · Speech Generation, Recognition & Dialogue: speech-to-speech; declares license other
- **Adoption signals**: downloads=6 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / nvidia/personaplex-7b-v1
- **Variants in family**: —

#### M29. Tamarillo/voice-deepfake-guard-small-en

- **Created / updated**: 2026-11-26 / 2026-12-18
- **Task / library**: audio-classification / transformers
- **Relevance**: 13 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; declares license apache-2.0
- **Adoption signals**: downloads=373 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: Tamarillo/voice-deepfake-codecs-2026, jungjee/asvspoof5, SpeechAntiSpoofingBenchmarks/CD-ADD, SpeechAntiSpoofingBenchmarks/CVoiceFake_small, edinburghcstr/ami / facebook/hubert-base-ls960
- **Variants in family**: —

#### M30. Tamarillo/voice-deepfake-guard-base

- **Created / updated**: 2026-11-26 / 2026-12-18
- **Task / library**: audio-classification / transformers
- **Relevance**: 13 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake; declares license apache-2.0
- **Adoption signals**: downloads=295 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: Tamarillo/voice-deepfake-codecs-2026, jungjee/asvspoof5, SpeechAntiSpoofingBenchmarks/CD-ADD, SpeechAntiSpoofingBenchmarks/CVoiceFake_small, edinburghcstr/ami / facebook/wav2vec2-xls-r-300m
- **Variants in family**: —

## Research signals

- Audio & Speech Language Models: 9 papers
- Speech Generation, Recognition & Dialogue: 5 papers
- Evaluation, Alignment, Safety & Copyright: 4 papers
- Audio Understanding & Reasoning: 1 papers
- Music Foundation Models & Representations: 1 papers

## Quick scan

| # | Paper | Date | Score | Topics | Code |
|---:|---|---|---:|---|---|
| 1 | [Ungrounded Spans and Unverified Claims: Auditing and Aligning Explain-then-Decide Models for Partial Audio Deepfake Detection](https://arxiv.org/abs/2612.28147) | 2026-12-17 | 25 | Audio & Speech Language Models, Evaluation, Alignment, Safety & Copyright | — |
| 2 | [WaveRL: Reinforcement Learning for Expressive Speech Distillation in Large Audio Language Models](https://arxiv.org/abs/2612.18324) | 2026-12-11 | 23 | Audio & Speech Language Models, Speech Generation, Recognition & Dialogue | — |
| 3 | [Irodori-TTS v5 Technical Report](https://arxiv.org/abs/2612.20156) | 2026-12-12 | 20 | Audio & Speech Language Models, Speech Generation, Recognition & Dialogue | [repo](https://github.com/Aratako/Irodori-TTS) |
| 4 | [Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling](https://arxiv.org/abs/2612.28948) | 2026-12-17 | 19 | Audio & Speech Language Models, Speech Generation, Recognition & Dialogue | [repo](https://github.com/Lingxi-mental-health/Omni-PsyBench) |
| 5 | [MMAX-ja: A Japanese Audio Benchmark that Localizes, Extends, and Audits Its Source Benchmarks](https://arxiv.org/abs/2612.28201) | 2026-12-17 | 17 | Audio & Speech Language Models, Audio Understanding & Reasoning, Evaluation, Alignment, Safety & Copyright | — |
| 6 | [Streaming Contextual Biasing for On-Device Speech LLMs](https://arxiv.org/abs/2612.27663) | 2026-12-16 | 17 | Audio & Speech Language Models, Speech Generation, Recognition & Dialogue | — |
| 7 | [AuscultSafe: Learning When Not to Answer in Medical Audio-Language Models](https://arxiv.org/abs/2612.18411) | 2026-12-11 | 17 | Audio & Speech Language Models | [repo](https://github.com/mtilerisoy/AuscultSafe) |
| 8 | [Audio-NSP: Data-Centric Semi-Autoregressive Generation for Large Audio-Language Models](https://arxiv.org/abs/2612.28142) | 2026-12-17 | 14 | Audio & Speech Language Models | — |
| 9 | [Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation](https://arxiv.org/abs/2612.28509) | 2026-12-17 | 12 | Audio & Speech Language Models, Evaluation, Alignment, Safety & Copyright | — |
| 10 | [Stem Fission: Source Separation Using Pre-learned Embeddings](https://arxiv.org/abs/2612.27694) | 2026-12-17 | 8 | Music Foundation Models & Representations | — |
| 11 | [Duplex-Qwen3-4B: A Full-Duplex Language Model That Listens While It Speaks](https://arxiv.org/abs/2612.28729) | 2026-12-17 | 6 | Speech Generation, Recognition & Dialogue | — |
| 12 | [How Much Perceptual Information Does a Question Need? A Cumulative Textual-Information Audit of Multimodal Benchmarks](https://arxiv.org/abs/2612.18841) | 2026-12-11 | 6 | Evaluation, Alignment, Safety & Copyright | — |

## Paper cards

### 1. Ungrounded Spans and Unverified Claims: Auditing and Aligning Explain-then-Decide Models for Partial Audio Deepfake Detection

- **Authors**: Yunlong Wang, Zengqiang Shang, Li Wang, Pengyuan Zhang
- **Date / sources**: 2026-12-17 · arxiv
- **Relevance**: 25 pts · Evaluation, Alignment, Safety & Copyright: audio deepfake, speech deepfake; Audio & Speech Language Models: audio-language model
- **Links**: [Paper](https://arxiv.org/abs/2612.28147) · [PDF](https://arxiv.org/pdf/2612.28147v1)

Standard metrics for partial speech deepfake detection do not assess whether models can recognize a mismatch between reported and actual edit locations. We audited two explain-then-decide audio-language models, VeriSpoof and ThinkOmni. Linear probes distinguished edited from unedited regions using final-layer audio-token representations. Yet on PartialSpoof, even when the first edit lasting at least 200 ms began…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 2. WaveRL: Reinforcement Learning for Expressive Speech Distillation in Large Audio Language Models

- **Authors**: Tianle Liang, Chong Deng, Yifu Chen, Shengpeng Ji, Yijun Chen, Jingyu Lu, Qian Chen, Xiangang Li et al.
- **Date / sources**: 2026-12-11 · arxiv, semantic_scholar
- **Relevance**: 23 pts · Audio & Speech Language Models: audio language model; Speech Generation, Recognition & Dialogue: speech generation, text-to-speech; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.18324) · [PDF](https://arxiv.org/pdf/2612.18324v1)

Large Audio Language Models (LALMs) must not only generate semantically correct responses but also produce natural, appropriate, and expressive speech. However, compared with specialized text-to-speech (TTS) models, current LALMs still lag in acoustic expressiveness. Transferring specialized TTS capabilities to LALMs is therefore an important direction for improving speech expressiveness. On-policy distillation…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 3. Irodori-TTS v5 Technical Report

- **Authors**: Chihiro Arata
- **Date / sources**: 2026-12-12 · arxiv, semantic_scholar
- **Relevance**: 20 pts · Speech Generation, Recognition & Dialogue: text-to-speech, voice cloning; Audio & Speech Language Models: audio language model; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.20156) · [PDF](https://arxiv.org/pdf/2612.20156v1) · [Code 1](https://github.com/Aratako/Irodori-TTS)

We present Irodori-TTS v5, an open Japanese text-to-speech model. It is a diffusion transformer trained with flow matching that generates the continuous latents of an audio variational autoencoder (VAE). A single model supports zero-shot voice cloning from up to 120 seconds of reference audio, voice design from a free-form description of the speaker, style control from a description of the delivery, local control…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 4. Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling

- **Authors**: Shihao Xu, Mingcong Zuo, Xinying Zhang, Zhenlin Zhang, Jiani Cheng, Wenbo Wang, Weiling Chen, Yuqi Zhang et al.
- **Date / sources**: 2026-12-17 · arxiv
- **Relevance**: 19 pts · Audio & Speech Language Models: speech language model; Speech Generation, Recognition & Dialogue: text-to-speech; has open-source code link
- **Links**: [Paper](https://arxiv.org/abs/2612.28948) · [PDF](https://arxiv.org/pdf/2612.28948v1) · [Code 1](https://github.com/Lingxi-mental-health/Omni-PsyBench)

Large language models (LLMs) are increasingly deployed for mental-health support. Most existing benchmarks, however, focus on single-session dialogues, static reconstructions, or text-only interactions, falling short of evaluating therapeutic continuity across a full course of care. We introduce Omni-PsyBench, a Chinese-language benchmark for evaluating both text and speech language models in simulated multi-session…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 5. MMAX-ja: A Japanese Audio Benchmark that Localizes, Extends, and Audits Its Source Benchmarks

- **Authors**: Daisuke Niizumi, Yukiya Hono, Haesung Jeon, Ryo Sato, Hayato Futami, Quentin Jodelet, Yu Nakagome, Yuki Ito et al.
- **Date / sources**: 2026-12-17 · arxiv
- **Relevance**: 17 pts · Evaluation, Alignment, Safety & Copyright: audio benchmark; Audio & Speech Language Models: audio-language model; Audio Understanding & Reasoning: audio understanding
- **Links**: [Paper](https://arxiv.org/abs/2612.28201) · [PDF](https://arxiv.org/pdf/2612.28201v1)

Standard benchmarks broadly evaluate large audio-language models (LALMs). However, regional audio understanding falls outside their scope. This paper proposes MMAX-ja, a Japanese audio understanding benchmark suite that extends MMAU, MMAU-Pro, and MMAR with regional sounds. MMAX-ja localizes the three benchmarks into Japanese (7305 items) to test universal audio understanding, and extends them with 775 items using…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 6. Streaming Contextual Biasing for On-Device Speech LLMs

- **Authors**: Mohammad Sadegh Rasooli, Chao-Wei Huang, Suwon Shon
- **Date / sources**: 2026-12-16 · arxiv
- **Relevance**: 17 pts · Audio & Speech Language Models: speech llm; Speech Generation, Recognition & Dialogue: automatic speech recognition
- **Links**: [Paper](https://arxiv.org/abs/2612.27663) · [PDF](https://arxiv.org/pdf/2612.27663v1)

Prompt-based contextual biasing, which gives a speech large language model (speech LLM) a list of relevant names in its prompt, improves automatic speech recognition, but current models are too large and too slow with long lists for devices such as wearables. We bring prompt-based biasing to a small streaming speech LLM through two parallel efforts. For accuracy, biasing supervised fine-tuning (SFT) on lists that…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 7. AuscultSafe: Learning When Not to Answer in Medical Audio-Language Models

- **Authors**: Mustafa Talha İlerisoy, Tsai-Ning Wang, Mathias Funk, Mykola Pechenizkiy, Aaqib Saeed
- **Date / sources**: 2026-12-11 · arxiv, semantic_scholar
- **Relevance**: 17 pts · Audio & Speech Language Models: audio-language model; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.18411) · [PDF](https://arxiv.org/pdf/2612.18411v1) · [Code 1](https://github.com/mtilerisoy/AuscultSafe)

As audio-language models move from classification toward open-ended clinical text generation, reliability becomes central: a system must not only produce an answer, but also judge whether that answer can be trusted. We study this in medical auscultation, where the question is not if the output is uncertain but where reliability breaks down. A fluent response may fail because the recording is unusable, because the…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 8. Audio-NSP: Data-Centric Semi-Autoregressive Generation for Large Audio-Language Models

- **Authors**: Liang Cao, Xize Cheng, Dongjie Fu, Weihao Wu, Fuming You, Zhiyong Wu, Haifeng Hu
- **Date / sources**: 2026-12-17 · arxiv
- **Relevance**: 14 pts · Audio & Speech Language Models: audio-language model
- **Links**: [Paper](https://arxiv.org/abs/2612.28142) · [PDF](https://arxiv.org/pdf/2612.28142v1)

Large Audio-Language Models (LALMs) suffer from high latency due to the autoregressive decoding of long audio sequences. We propose Audio-NSP (Next Sequence Prediction), a framework that activates semi-autoregressive parallel generation in pre-trained LALMs solely through data-centric Supervised Fine-Tuning. By restructuring training sequences with blockwise attention, Audio-NSP enables simultaneous multi-token…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 9. Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation

- **Authors**: Zekai Sun, Huanjie Wang, Yuhua Wen, Keqi Chen, Huijun Lian, Yingming Gao, Ya Li
- **Date / sources**: 2026-12-17 · arxiv
- **Relevance**: 12 pts · Audio & Speech Language Models: audio-language model; Evaluation, Alignment, Safety & Copyright: audio benchmark
- **Links**: [Paper](https://arxiv.org/abs/2612.28509) · [PDF](https://arxiv.org/pdf/2612.28509v1)

Recent audio-language models show strong performance on long-form audio tasks, and large language model (LLM)-based judges are widely used to evaluate such benchmarks. However, a subtle but critical flaw undermines the reliability of this evaluation pipeline: as generated text lengthens, both generator and judge models become increasingly reliant on language-model priors while gradually detaching from the actual…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 10. Stem Fission: Source Separation Using Pre-learned Embeddings

- **Authors**: Reuben Dunn, Labinot Polisi, Zhentian Qian, Jiahui Cheng, Gene-Ping Yang
- **Date / sources**: 2026-12-17 · arxiv
- **Relevance**: 8 pts · Music Foundation Models & Representations: music foundation model
- **Links**: [Paper](https://arxiv.org/abs/2612.27694) · [PDF](https://arxiv.org/pdf/2612.27694v1)

Music source separation is conventionally formulated as a purely supervised learning problem, where models train on mixtures paired with ground-truth isolated stems. However, high-quality multitrack recordings with separated stems are scarce compared to the vast corpora of mixed audio available for self-supervised representation learning. We introduce Stem Fission, a music source separation architecture that…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 11. Duplex-Qwen3-4B: A Full-Duplex Language Model That Listens While It Speaks

- **Authors**: Aradhye Agarwal
- **Date / sources**: 2026-12-17 · arxiv
- **Relevance**: 6 pts · Speech Generation, Recognition & Dialogue: speech-to-speech
- **Links**: [Paper](https://arxiv.org/abs/2612.28729) · [PDF](https://arxiv.org/pdf/2612.28729v1)

Spoken conversation is not a sequence of turns. People start before the other has finished, stop when they are interrupted, say "mm-hmm" without taking the floor, and wait through a pause when a sentence is unfinished. We present Duplex-Qwen3-4B, a full-duplex language model built from Qwen3-4B-Instruct-2507 that runs on an 80 ms clock. In every frame it reads one token from the other side, whose words arrive as…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 12. How Much Perceptual Information Does a Question Need? A Cumulative Textual-Information Audit of Multimodal Benchmarks

- **Authors**: Xiaosha Li, Qihui Yang, Christodoulos Benetatos, Junfei Liu, Pan Li, Yongyi Zang
- **Date / sources**: 2026-12-11 · arxiv, semantic_scholar
- **Relevance**: 6 pts · Evaluation, Alignment, Safety & Copyright: audio benchmark; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.18841) · [PDF](https://arxiv.org/pdf/2612.18841v1)

A multimodal benchmark score mixes questions that need the image or audio with questions that can be answered without it. Benchmarks that screen out text-answerable questions treat this as a yes-or-no check; they do not tell how much of the image or audio a question needs. We measure this for each question by giving text-only language models more and more description of the media: none, the words it contains (OCR or…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_
