# 音频与声音

本分类收录配音、声音设计、对白表演、音乐生成、音效和音频后期。

## 实际收录统计

- **14 个完整 Skill 包 / 14 个 Skill 入口**。
- **10 个上游来源仓库**：Emily2040/seedance-2.0、Runware/runware-skills、NanmiCoder/creator-pipeline、awesome-genmedia/skills、AlterLab-IEU/AlterLab-FC-Skills、calesthio/generative-media-skills、Barty-Bart/motion-graphics、MiniMax-AI/skills、crazynomad/skills。

## Skill 清单

| Skill 入口 | 功能 | 上游来源 | 许可证 |
|---|---|---|---|
| [seedance-audio](./Emily2040__seedance-2.0/seedance-audio/SKILL.md) | Seedance 音频生成与声音提示词 | Emily2040/seedance-2.0 | MIT |
| [voiceover](./Runware__runware-skills/voiceover/SKILL.md) | 单人配音、旁白、情绪和语速控制 | Runware/runware-skills | MIT |
| [dialogue-audio](./Runware__runware-skills/dialogue-audio/SKILL.md) | 双人对白、访谈与多说话人对话 | Runware/runware-skills | MIT |
| [voice-cloning](./Runware__runware-skills/voice-cloning/SKILL.md) | 定制音色设计与声音克隆 | Runware/runware-skills | MIT |
| [music](./Runware__runware-skills/music/SKILL.md) | 歌曲、纯音乐、配乐和 Jingle | Runware/runware-skills | MIT |
| [add-audio-to-video](./Runware__runware-skills/add-audio-to-video/SKILL.md) | 为视频补充同步音效、旁白或音乐 | Runware/runware-skills | MIT |
| [voice-clone-tts](./NanmiCoder__creator-pipeline/voice-clone-tts/SKILL.md) | 用户授权参考音频驱动的配音与音色克隆，输出音频、字幕和时间轴 | NanmiCoder/creator-pipeline | MIT |
| [music-generation](./awesome-genmedia__skills/music-generation/SKILL.md) | 按场景、流派、情绪、BPM 与乐器生成器乐和配乐 | awesome-genmedia/skills | MIT |
| [alterlab-genai-voice-designer](./AlterLab-IEU__AlterLab-FC-Skills/alterlab-genai-voice-designer/SKILL.md) | ElevenLabs 音色设计、情绪表演与语音导演 | AlterLab-IEU/AlterLab-FC-Skills | MIT |
| [elevenlabs-tts](./calesthio__generative-media-skills/elevenlabs-tts/SKILL.md) | TTS 生产、发音、分段/流式生成、质量与权利检查 | calesthio/generative-media-skills | MIT |
| [minimax-music-gen](./MiniMax-AI__skills/minimax-music-gen/SKILL.md) | 人声歌曲、纯音乐、歌词优化与参考音频翻唱 | MiniMax-AI/skills | MIT |
| [tts](./crazynomad__skills/tts/SKILL.md) | Apple Silicon/MLX 本地 TTS、STT 与音色克隆 | crazynomad/skills | MIT |
| [sound-effects](./Barty-Bart__motion-graphics/sound-effects/SKILL.md) | 视频剪辑声音设计、节拍对齐、音效铺设与响度检查；包含 109 个逐项列出来源的 CC0 OGG | Barty-Bart/motion-graphics | MIT (code/docs) + CC0 1.0 (bundled OGG) |
| [tts-production](./Galbaz1__video-research-mcp/tts-production/skills/tts-production/SKILL.md) | ElevenLabs 旁白/TTS 生产、试听、时间戳、FFmpeg 混音与质量检查 | Galbaz1/video-research-mcp | MIT |

## 运行依赖

Runware 的五个结果型 Skill 依赖 [Agent Tools 分类中的基础 Skill](../10-agent-tools/README.md)：runware-run、runware-models 和 runware-prompting。需要 Runware 账号、API Key 和可用模型。仓库只完成静态镜像，没有调用付费服务。

## 新增 Skill 的运行说明

`music-generation` 的上游目录只包含 `SKILL.md`；公开包同时保留仓库根目录 MIT LICENSE 与 `UPSTREAM.md`。该 Skill 使用远程 each::sense 音乐生成服务，使用者需自行配置服务访问与凭据；本仓库没有包含凭据，也未调用远程生成服务。

## 新增语音 Skill 说明

- 两个新包分别覆盖音色身份/表演设计与 TTS 生产工程；上游根 MIT LICENSE 与各自 UPSTREAM.md 已保留。
- ElevenLabs TTS 的评估者专用 `EVAL.md` 未公开发布；上游 Skill 的模型和 API 信息需以当前官方文档为准。

## Sound effects package notes

- The package contains 109 bundled OGG assets. The upstream `LICENSES.md` records a source URL and CC0 1.0 declaration for each file; the 103 alternatives are also marked CC0 in `sfx/manifest.json`. The upstream maintainer states the Freesound entries were checked on 2026-10-12; this repository preserves that evidence but does not claim to have independently re-opened all 109 source pages.
- Mixkit sounds are external runtime downloads under the Mixkit Free License and are not included here. The optional 4.88 MB demo GIF was not mirrored; the package README links to its immutable upstream URL.
- See the package `UPSTREAM.md` for the fixed source commit, file counts, synchronization time and exact scope.


## Runtime dependencies

- MiniMax Music Generation requires the separately installed `mmx` CLI and a user-provided MiniMax API key. Neither credentials nor model weights are included.
- Crazynomad TTS uses the external [3Craft/tts Vox CLI](https://github.com/3Craft/tts). The CLI and model weights are not bundled; review that dependency's own license and platform requirements.


## TTS Production package notes

- The package preserves the TTS entry Skill, its FFmpeg audio reference, the linked narration-audition reference under the original sibling path, the upstream root MIT LICENSE and `UPSTREAM.md`. It is a functional Skill package, not a clone of the MCP application. No API keys, voice identifiers, audio samples or generated media are included.
