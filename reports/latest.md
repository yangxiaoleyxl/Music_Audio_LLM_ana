# Music / Audio Foundation Model Research Radar — 2026-12-29

> Lookback window: 2026-12-22 to 2026-12-29 · New papers: 3 · New models: 30 · relevant papers/models in window: 29/98 · raw papers/models: 100/357

Sources: arxiv=51 · semantic_scholar=49 · huggingface_models=357

## Hugging Face model signals

> Activity is not research quality; downloads/likes are adoption signals only — model cards, licenses, benchmarks, and linked papers still need manual review.

| # | Model family | Updated | Task | Score | Variants | Downloads | Likes | License |
|---:|---|---|---|---:|---:|---:|---:|---|
| 1 | [laion/Humaneness-Jukebox-1.0](https://huggingface.co/laion/Humaneness-Jukebox-1.0) | 2026-12-28 | text-to-audio | 47 | 1 | 0 | 2 | other |
| 2 | [goldhub/Ruach_Studio_Models_v2](https://huggingface.co/goldhub/Ruach_Studio_Models_v2) | 2026-12-28 | text-to-audio | 45 | 6 | 219851 | 529 | other |
| 3 | [Blackfrost-Research/Realtime1-Mini-Thinker-DERISKED](https://huggingface.co/Blackfrost-Research/Realtime1-Mini-Thinker-DERISKED) | 2026-12-28 | audio-text-to-text | 44 | 1 | 31 | 10 | other |
| 4 | [qibaolib/YuE2-RS-FTW-4.6B_v2](https://huggingface.co/qibaolib/YuE2-RS-FTW-4.6B_v2) | 2026-12-27 | text-to-audio | 42 | 1 | 995 | 0 | cc-by-nc-sa-4.0 |
| 5 | [Felixkrn07/Voxtral-Mini-3B-2507-tool-calling](https://huggingface.co/Felixkrn07/Voxtral-Mini-3B-2507-tool-calling) | 2026-12-24 | audio-text-to-text | 35 | 1 | 7 | 0 | cc-by-nc-4.0 |
| 6 | [mlboydaisuke/Stable-Audio-Open-Small-CoreAI](https://huggingface.co/mlboydaisuke/Stable-Audio-Open-Small-CoreAI) | 2026-12-28 | text-to-audio | 26 | 2 | 614 | 3 | other |
| 7 | [Trelis/streaming-text-to-speech-2](https://huggingface.co/Trelis/streaming-text-to-speech-2) | 2026-12-28 | text-to-speech | 23 | 1 | 305 | 7 | apache-2.0 |
| 8 | [Trelis/streaming-text-to-speech-1](https://huggingface.co/Trelis/streaming-text-to-speech-1) | 2026-12-28 | text-to-speech | 23 | 1 | 251 | 5 | apache-2.0 |
| 9 | [mmmhusto/Regulus](https://huggingface.co/mmmhusto/Regulus) | 2026-12-28 | text-to-speech | 23 | 1 | 515 | 2 | cc-by-sa-4.0 |
| 10 | [HirCoir/piper-checkpoint-es-mx-sol](https://huggingface.co/HirCoir/piper-checkpoint-es-mx-sol) | 2026-12-28 | text-to-audio | 21 | 1 | 0 | 1 | unknown |
| 11 | [claroche1/salmonn-sqa-planb-v3](https://huggingface.co/claroche1/salmonn-sqa-planb-v3) | 2026-12-28 | audio-text-to-text | 19 | 1 | 0 | 1 | apache-2.0 |
| 12 | [bgub/pokka](https://huggingface.co/bgub/pokka) | 2026-12-28 | text-to-speech | 16 | 1 | 0 | 190 | apache-2.0 |
| 13 | [cstr/funasr-mlt-nano-GGUF](https://huggingface.co/cstr/funasr-mlt-nano-GGUF) | 2026-12-28 | automatic-speech-recognition | 16 | 1 | 1161 | 1 | other |
| 14 | [Xylolabs/dots.scribe-NVFP4](https://huggingface.co/Xylolabs/dots.scribe-NVFP4) | 2026-12-28 | automatic-speech-recognition | 16 | 1 | 128 | 0 | apache-2.0 |
| 15 | [mlboydaisuke/OpenVoice-V2-CoreML](https://huggingface.co/mlboydaisuke/OpenVoice-V2-CoreML) | 2026-12-29 | audio-to-audio | 15 | 1 | 147 | 0 | mit |
| 16 | [atasoglu/seda-live-v1](https://huggingface.co/atasoglu/seda-live-v1) | 2026-12-28 | audio-to-audio | 15 | 1 | 2082 | 3 | other |
| 17 | [infosave/Drama-3-cmf](https://huggingface.co/infosave/Drama-3-cmf) | 2026-12-28 | text-to-speech | 15 | 1 | 0 | 2 | other |
| 18 | [knyshukvova/Solod-TTS-CosyVoice3-UK](https://huggingface.co/knyshukvova/Solod-TTS-CosyVoice3-UK) | 2026-12-28 | text-to-speech | 15 | 1 | 186 | 0 | apache-2.0 |
| 19 | [kihahu/qwen3-tts-1.7b-kikuyu](https://huggingface.co/kihahu/qwen3-tts-1.7b-kikuyu) | 2026-12-28 | text-to-speech | 15 | 1 | 66 | 0 | apache-2.0 |
| 20 | [knyshukvova/Solod-TTS-CosyVoice3-UK-mlx](https://huggingface.co/knyshukvova/Solod-TTS-CosyVoice3-UK-mlx) | 2026-12-28 | text-to-speech | 15 | 1 | 31 | 0 | apache-2.0 |
| 21 | [knyshukvova/Solod-TTS-Chatterbox-Multilingual-UK](https://huggingface.co/knyshukvova/Solod-TTS-Chatterbox-Multilingual-UK) | 2026-12-28 | text-to-speech | 15 | 1 | 12 | 0 | apache-2.0 |
| 22 | [peonist-ai/voxcpm2-loom](https://huggingface.co/peonist-ai/voxcpm2-loom) | 2026-12-28 | text-to-speech | 15 | 1 | 0 | 0 | apache-2.0 |
| 23 | [MtinAMD/f5-tts-persian-v1](https://huggingface.co/MtinAMD/f5-tts-persian-v1) | 2026-12-28 | text-to-speech | 15 | 1 | 0 | 0 | cc-by-nc-4.0 |
| 24 | [anshulsc/Fish-S2-Pro-Amharic-v10](https://huggingface.co/anshulsc/Fish-S2-Pro-Amharic-v10) | 2026-12-28 | text-to-speech | 15 | 1 | 0 | 0 | other |
| 25 | [Jamshoot/ZONOS3-Small-3bit-MLX](https://huggingface.co/Jamshoot/ZONOS3-Small-3bit-MLX) | 2026-12-28 | text-to-speech | 15 | 1 | 0 | 0 | apache-2.0 |
| 26 | [OzzyGT/voxcpm2_diffusers](https://huggingface.co/OzzyGT/voxcpm2_diffusers) | 2026-12-28 | text-to-speech | 15 | 2 | 0 | 0 | apache-2.0 |
| 27 | [kreatixdev/tts](https://huggingface.co/kreatixdev/tts) | 2026-12-28 | text-to-speech | 15 | 1 | 0 | 0 | other |
| 28 | [MartinS9001/WS_Cinematic_Glitch_LoRa](https://huggingface.co/MartinS9001/WS_Cinematic_Glitch_LoRa) | 2026-12-28 | text-to-audio | 14 | 1 | 0 | 2 | mit |
| 29 | [Shiro836/IndexTTS-2-Multilingual-LoRA](https://huggingface.co/Shiro836/IndexTTS-2-Multilingual-LoRA) | 2026-12-28 | text-to-speech | 14 | 1 | 0 | 0 | unknown |
| 30 | [mimba/mimba-tune](https://huggingface.co/mimba/mimba-tune) | 2026-12-28 | text-to-audio | 14 | 1 | 0 | 0 | other |

### Model cards

#### M1. laion/Humaneness-Jukebox-1.0

- **Created / updated**: 2026-12-27 / 2026-12-28
- **Task / library**: text-to-audio / unknown
- **Relevance**: 47 pts · Generative Music & Audio: text-to-music, text to music, music generation; Audio Understanding & Reasoning: multimodal audio; declares license other
- **Adoption signals**: downloads=0 · likes=2 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Step/Ace-Step1.5, laion/Humaneness-Jukebox-0.9
- **Variants in family**: —

#### M2. goldhub/Ruach_Studio_Models_v2

- **Created / updated**: 2026-10-04 / 2026-12-28
- **Task / library**: text-to-audio / ggml
- **Relevance**: 45 pts · Generative Music & Audio: text-to-music, text to music, music generation; model card links an arXiv paper; declares license other; community likes 18
- **Adoption signals**: downloads=219851 · likes=529 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2503.08638](https://arxiv.org/abs/2503.08638)
- **Datasets / base models**: unknown / m-a-p/YuE2-3B
- **Variants in family**: goldhub/YuE2-RS-FTW-4.6B_v2, goldhub/YuE2-RS-FTW-4.6B, goldhub/YuE2-RS-FTW-6.3B, goldhub/YuE2-RS-Finetunes, goldhub/Ruach_Studio_LoRAs

#### M3. Blackfrost-Research/Realtime1-Mini-Thinker-DERISKED

- **Created / updated**: 2026-12-28 / 2026-12-28
- **Task / library**: audio-text-to-text / sglang
- **Relevance**: 44 pts · Audio & Speech Language Models: audio language model, audio-language model; Audio Understanding & Reasoning: audio reasoning, audio-text (pipeline tag); declares license other; community likes 10
- **Adoption signals**: downloads=31 · likes=10 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/realtime1-mini-thinker
- **Variants in family**: —

#### M4. qibaolib/YuE2-RS-FTW-4.6B_v2

- **Created / updated**: 2026-12-27 / 2026-12-27
- **Task / library**: text-to-audio / unknown
- **Relevance**: 42 pts · Generative Music & Audio: text-to-music, text to music, music generation; declares license cc-by-nc-sa-4.0
- **Adoption signals**: downloads=995 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-sa-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / m-a-p/YuE2-3B
- **Variants in family**: —

#### M5. Felixkrn07/Voxtral-Mini-3B-2507-tool-calling

- **Created / updated**: 2026-07-11 / 2026-12-24
- **Task / library**: audio-text-to-text / transformers
- **Relevance**: 35 pts · Audio & Speech Language Models: audio language model, audio-language model; Speech Generation, Recognition & Dialogue: automatic speech recognition; model card links an arXiv paper; Audio Understanding & Reasoning: audio-text (pipeline tag)
- **Adoption signals**: downloads=7 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: [arXiv:2510.07978](https://arxiv.org/abs/2510.07978)
- **Datasets / base models**: Felixkrn07/AgentSpeech / mistralai/Voxtral-Mini-3B-2507
- **Variants in family**: —

#### M6. mlboydaisuke/Stable-Audio-Open-Small-CoreAI

- **Created / updated**: 2026-06-30 / 2026-12-28
- **Task / library**: text-to-audio / coreai
- **Relevance**: 26 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag), audio diffusion; declares license other
- **Adoption signals**: downloads=614 · likes=3 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2505.08175](https://arxiv.org/abs/2505.08175)
- **Datasets / base models**: unknown / stabilityai/stable-audio-open-small
- **Variants in family**: mlboydaisuke/Stable-Audio-Open-Small-CoreML

#### M7. Trelis/streaming-text-to-speech-2

- **Created / updated**: 2026-12-23 / 2026-12-28
- **Task / library**: text-to-speech / transformers
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: text-to-speech, voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=305 · likes=7 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice
- **Variants in family**: —

#### M8. Trelis/streaming-text-to-speech-1

- **Created / updated**: 2026-12-21 / 2026-12-28
- **Task / library**: text-to-speech / transformers
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: text-to-speech, voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=251 · likes=5 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Qwen/Qwen3-TTS-12Hz-0.6B-Base
- **Variants in family**: —

#### M9. mmmhusto/Regulus

- **Created / updated**: 2026-11-14 / 2026-12-28
- **Task / library**: text-to-speech / onnx
- **Relevance**: 23 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech (pipeline tag), voice cloning; declares license cc-by-sa-4.0
- **Adoption signals**: downloads=515 · likes=2 · trending=0.0
- **License / access**: cc-by-sa-4.0 / public
- **Related papers**: —
- **Datasets / base models**: streams-sro/trepal, vsisik/voice-dataset-lili, google/fleurs, sarulab-speech/commonvoice22_sidon, MikhailT/hifi-tts / unknown
- **Variants in family**: —

#### M10. HirCoir/piper-checkpoint-es-mx-sol

- **Created / updated**: 2026-12-27 / 2026-12-28
- **Task / library**: text-to-audio / unknown
- **Relevance**: 21 pts · Speech Generation, Recognition & Dialogue: speech synthesis, text-to-speech; Generative Music & Audio: text-to-audio (pipeline tag)
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: unknown / gated
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M11. claroche1/salmonn-sqa-planb-v3

- **Created / updated**: 2026-07-14 / 2026-12-28
- **Task / library**: audio-text-to-text / unknown
- **Relevance**: 19 pts · Audio & Speech Language Models: audio llm; model card links an arXiv paper; Audio Understanding & Reasoning: audio-text (pipeline tag); declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=1 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: [arXiv:2409.16644](https://arxiv.org/abs/2409.16644)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M12. bgub/pokka

- **Created / updated**: 2026-12-11 / 2026-12-28
- **Task / library**: text-to-speech / pokka
- **Relevance**: 16 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0; community likes 190
- **Adoption signals**: downloads=0 · likes=190 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M13. cstr/funasr-mlt-nano-GGUF

- **Created / updated**: 2026-05-20 / 2026-12-28
- **Task / library**: automatic-speech-recognition / ggml
- **Relevance**: 16 pts · Audio & Speech Language Models: speech llm; declares license other; Speech Generation, Recognition & Dialogue: automatic speech recognition (pipeline tag)
- **Adoption signals**: downloads=1161 · likes=1 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / FunAudioLLM/Fun-ASR-MLT-Nano-2512
- **Variants in family**: —

#### M14. Xylolabs/dots.scribe-NVFP4

- **Created / updated**: 2026-12-21 / 2026-12-28
- **Task / library**: automatic-speech-recognition / transformers
- **Relevance**: 16 pts · Generative Music & Audio: text-to-audio; declares license apache-2.0; Speech Generation, Recognition & Dialogue: automatic speech recognition (pipeline tag)
- **Adoption signals**: downloads=128 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / dots-studio/dots.scribe
- **Variants in family**: —

#### M15. mlboydaisuke/OpenVoice-V2-CoreML

- **Created / updated**: 2026-08-03 / 2026-12-29
- **Task / library**: audio-to-audio / coreml
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: voice cloning; model card links an arXiv paper; declares license mit
- **Adoption signals**: downloads=147 · likes=0 · trending=0.0
- **License / access**: mit / public
- **Related papers**: [arXiv:2312.01479](https://arxiv.org/abs/2312.01479)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M16. atasoglu/seda-live-v1

- **Created / updated**: 2026-12-27 / 2026-12-28
- **Task / library**: audio-to-audio / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: speech-to-speech; model card links an arXiv paper; declares license other
- **Adoption signals**: downloads=2082 · likes=3 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2511.07397](https://arxiv.org/abs/2511.07397) · [arXiv:2607.02770](https://arxiv.org/abs/2607.02770)
- **Datasets / base models**: atasoglu/convfill-dataset-tr-10k / google/gemma-4-E2B-it, atasoglu/seda-v0.2, canberkkkkkk/ema-lightning
- **Variants in family**: —

#### M17. infosave/Drama-3-cmf

- **Created / updated**: 2026-12-28 / 2026-12-28
- **Task / library**: text-to-speech / cortiq
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=0 · likes=2 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/drama-3
- **Variants in family**: —

#### M18. knyshukvova/Solod-TTS-CosyVoice3-UK

- **Created / updated**: 2026-12-27 / 2026-12-28
- **Task / library**: text-to-speech / cosyvoice
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=186 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: knyshukvova/Solod-TTS-UK-OpenTTS-Voices-Emotions, knyshukvova/Solod-TTS-UK-Synthetic-Voices-Emotions, Yehor/opentts-uk / FunAudioLLM/Fun-CosyVoice3-0.5B-2512
- **Variants in family**: —

#### M19. kihahu/qwen3-tts-1.7b-kikuyu

- **Created / updated**: 2026-12-21 / 2026-12-28
- **Task / library**: text-to-speech / qwen-tts
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=66 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: karanjaxyz/kikuyu-tts-filtered, MCAA1-MSU/anv_data_ke / Qwen/Qwen3-TTS-12Hz-1.7B-Base
- **Variants in family**: —

#### M20. knyshukvova/Solod-TTS-CosyVoice3-UK-mlx

- **Created / updated**: 2026-12-27 / 2026-12-28
- **Task / library**: text-to-speech / mlx
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=31 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: knyshukvova/Solod-TTS-UK-OpenTTS-Voices-Emotions, knyshukvova/Solod-TTS-UK-Synthetic-Voices-Emotions, Yehor/opentts-uk / FunAudioLLM/Fun-CosyVoice3-0.5B-2512, mlx-community/Fun-CosyVoice3-0.5B-2512-fp16
- **Variants in family**: —

#### M21. knyshukvova/Solod-TTS-Chatterbox-Multilingual-UK

- **Created / updated**: 2026-12-27 / 2026-12-28
- **Task / library**: text-to-speech / chatterbox
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=12 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: knyshukvova/Solod-TTS-UK-OpenTTS-Voices-Emotions, knyshukvova/Solod-TTS-UK-Synthetic-Voices-Emotions, Yehor/opentts-uk / ResembleAI/chatterbox
- **Variants in family**: —

#### M22. peonist-ai/voxcpm2-loom

- **Created / updated**: 2026-12-28 / 2026-12-28
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / openbmb/VoxCPM2
- **Variants in family**: —

#### M23. MtinAMD/f5-tts-persian-v1

- **Created / updated**: 2026-12-27 / 2026-12-28
- **Task / library**: text-to-speech / f5-tts
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license cc-by-nc-4.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: cc-by-nc-4.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / SWivid/F5-TTS
- **Variants in family**: —

#### M24. anshulsc/Fish-S2-Pro-Amharic-v10

- **Created / updated**: 2026-12-28 / 2026-12-28
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: —
- **Datasets / base models**: unknown / fishaudio/s2-pro
- **Variants in family**: —

#### M25. Jamshoot/ZONOS3-Small-3bit-MLX

- **Created / updated**: 2026-12-28 / 2026-12-28
- **Task / library**: text-to-speech / mlx-audio
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / Zyphra/ZONOS3-Small
- **Variants in family**: —

#### M26. OzzyGT/voxcpm2_diffusers

- **Created / updated**: 2026-12-28 / 2026-12-28
- **Task / library**: text-to-speech / diffusers
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning; declares license apache-2.0
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: apache-2.0 / public
- **Related papers**: —
- **Datasets / base models**: unknown / openbmb/VoxCPM2
- **Variants in family**: OzzyGT/voxcpm2_custom_blocks

#### M27. kreatixdev/tts

- **Created / updated**: 2026-12-28 / 2026-12-28
- **Task / library**: text-to-speech / unknown
- **Relevance**: 15 pts · Speech Generation, Recognition & Dialogue: speech generation, text-to-speech (pipeline tag); model card links an arXiv paper; declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / public
- **Related papers**: [arXiv:2610.18010](https://arxiv.org/abs/2610.18010)
- **Datasets / base models**: unknown / unknown
- **Variants in family**: —

#### M28. MartinS9001/WS_Cinematic_Glitch_LoRa

- **Created / updated**: 2026-12-28 / 2026-12-28
- **Task / library**: text-to-audio / unknown
- **Relevance**: 14 pts · Generative Music & Audio: audio generation, text-to-audio (pipeline tag); declares license mit
- **Adoption signals**: downloads=0 · likes=2 · trending=0.0
- **License / access**: mit / public
- **Related papers**: —
- **Datasets / base models**: unknown / SA3-Medium
- **Variants in family**: —

#### M29. Shiro836/IndexTTS-2-Multilingual-LoRA

- **Created / updated**: 2026-12-28 / 2026-12-28
- **Task / library**: text-to-speech / peft
- **Relevance**: 14 pts · Speech Generation, Recognition & Dialogue: text-to-speech (pipeline tag), voice cloning
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: unknown / public
- **Related papers**: —
- **Datasets / base models**: unknown / IndexTeam/IndexTTS-2
- **Variants in family**: —

#### M30. mimba/mimba-tune

- **Created / updated**: 2026-11-07 / 2026-12-28
- **Task / library**: text-to-audio / peft
- **Relevance**: 14 pts · Generative Music & Audio: music generation, text-to-audio (pipeline tag); declares license other
- **Adoption signals**: downloads=0 · likes=0 · trending=0.0
- **License / access**: other / gated
- **Related papers**: —
- **Datasets / base models**: unknown / ACE-Step/Ace-Step1.5
- **Variants in family**: —

## Research signals

- Speech Generation, Recognition & Dialogue: 1 papers
- Generative Music & Audio: 1 papers
- Audio & Speech Language Models: 1 papers

## Quick scan

| # | Paper | Date | Score | Topics | Code |
|---:|---|---|---:|---|---|
| 1 | [Caesura 1.3: Adapting Conversational Text-to-Speech to Kazakh, Russian, and Code-Switched Speech](https://arxiv.org/abs/2612.38790) | 2026-12-23 | 13 | Speech Generation, Recognition & Dialogue | [repo](https://github.com/Manifestro/caesura) |
| 2 | [ACE Music v1 Flash: Loop Is All You Need for SOTA Music Generation](https://arxiv.org/abs/2612.40640) | 2026-12-24 | 11 | Generative Music & Audio | — |
| 3 | [AAC-BENCH: Benchmarking Audio as Context for Proactive Voice Agents](https://arxiv.org/abs/2612.40235) | 2026-12-24 | 7 | Audio & Speech Language Models | — |

## Paper cards

### 1. Caesura 1.3: Adapting Conversational Text-to-Speech to Kazakh, Russian, and Code-Switched Speech

- **Authors**: Bagzhan Karl, Alizhan Karl
- **Date / sources**: 2026-12-23 · arxiv, semantic_scholar
- **Relevance**: 13 pts · Speech Generation, Recognition & Dialogue: text-to-speech; has open-source code link; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.38790) · [PDF](https://arxiv.org/pdf/2612.38790v1) · [Code 1](https://github.com/Manifestro/caesura)

Caesura is an English text-to-speech model that learned to talk from conversation before it learned to read. We teach it Kazakh, Russian and mixed speech without changing its architecture: Cyrillic words get their own BPE tokens, Cyrillic letters serve as phoneme symbols, and a language tag opens the text. Version 1.2 is fine-tuned from the English weights on 2,004 hours of speech, 698 of them Kazakh podcast…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 2. ACE Music v1 Flash: Loop Is All You Need for SOTA Music Generation

- **Authors**: Junmin Gong, Junyan Jiang, Shengyuan Xu, Sen Wang, Yulin Song, Wenxiao Zhao, Jing Guo, Ruibin Yuan
- **Date / sources**: 2026-12-24 · arxiv, semantic_scholar
- **Relevance**: 11 pts · Generative Music & Audio: music generation; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.40640) · [PDF](https://arxiv.org/pdf/2612.40640v1)

We present ACE Music v1 Flash, a text-to-song model that (1) stays small enough for consumer devices without giving up model depth, and (2) streams audio long before the full song is generated. To achieve (1), we use a looped Transformer that, given a user prompt, writes a song plan, an optional ABC score (melody and chords in text notation) and 25 Hz semantic music tokens. By reusing its eight middle layers, a…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_

### 3. AAC-BENCH: Benchmarking Audio as Context for Proactive Voice Agents

- **Authors**: The Hieu Pham, Phuc Huynh, Long Quan Ton, Duc Dung Nguyen
- **Date / sources**: 2026-12-24 · arxiv, semantic_scholar
- **Relevance**: 7 pts · Audio & Speech Language Models: audio language model; found in multiple academic sources
- **Links**: [Paper](https://arxiv.org/abs/2612.40235) · [PDF](https://arxiv.org/pdf/2612.40235v1)

Voice agents powered by Large Audio Language Models (LALMs) have shown strong capabilities in spoken interaction. However, existing benchmarks mainly treat audio as content to recognize, transcribe, or query, leaving underexplored whether agents can use the surrounding acoustic environment as context to adapt their behavior. We introduce AAC-Bench, a benchmark for evaluating Audio as Context: whether environmental…

**Reading notes** (method / data / metrics / reproducibility / transferability): _TODO_
