# 采用的资源

应用内「设置 → 开源与采样」可查看组件声明。感谢以下开发者和录音者。

- [Spotify Basic Pitch，ICASSP 2022](https://github.com/spotify/basic-pitch/tree/fa5997af0a8210982619003269994a1be25eddf3/basic_pitch/saved_models/icassp_2022) 的离线模型。保留 [Apache 2.0 许可](licenses/basic-pitch-LICENSE) 和 [NOTICE](licenses/basic-pitch-NOTICE)。谱笺的推理与后处理在本机运行。
- [Lucide](https://github.com/lucide-icons/lucide/tree/92e9f3192b35c5ef10375626234e68bf29afde52) 的部分图标转换为 Android 矢量资源并调整颜色与描边。[ISC 与 MIT 许可](licenses/lucide.md)。
- [Tonal](https://github.com/tonaljs/tonal/tree/dd6af1ae265d69bd72273d8aeaed07ade632af0a/packages/chord-type) 的和弦音程数据，筛选后用于和弦查询，保留 [MIT 许可](licenses/tonal.md)。
- [Pitchy](https://github.com/ianprime0509/pitchy/tree/d41851e038d05be4352245a4de414997b507cc53) 的音高估计方法，适配为手机短窗听音，保留 [Ian Johnson 许可](licenses/pitchy.md)。
- 节拍器的单次点击音使用 Sound 生成，经过裁剪与电平调整。
- 12 张封面由 ImageGen 生成。界面文案与操作按钮使用安卓控件。

## 新增实录

**琵琶**　Zehui Wu 的 [ElectricPipa-Recordings，第三阶段](https://github.com/ZehuiWU2009/ElectricPipa-Recordings/tree/bab1608d1f87b65f2649151823b1390003bc4ea7/stage-3-position) 收录分弦和分把位的独立单音。谱笺按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 使用其中 30 个音区，保留原始拨弦瞬态，合并声道、截取、淡入淡出、调整电平，经低通滤波转为 32 kHz 单声道 PCM16，按实测音高校准播放。录音授权不涉及整款应用。 [随包许可](licenses/pipa-cc-by-4.0.md)。

**唢呐**　从 [Citizen DJ 中国历史录音](https://citizendj.brianfoo.com/china-laufer/use/) 的编号 2927 和 2932 中选取 8 个稳定短音。网站将 1901–1902 年采集的这批历史录音标为公有领域。保留原声，合并声道、滤波、截取、调平与淡化边界，48 kHz 单声道 PCM16。持续音使用同一原始片段的循环区，能听到历史录音的底噪和音色起伏。

录音来源包括 Citizen DJ Project、Berthold Laufer、Indiana University Bloomington Archives of Traditional Music、American Museum of Natural History 和 Jacob H. Schiff Chinese Expedition (1901–1904)。

## CC0 乐器采样

以下声音素材的来源标注为 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。仅保留单音或独立的稳定音段，合并声道、裁剪、调整电平和淡出，并核对实际音高。部分音高由就近音区移调播放。

| 音色 | 来源 | 单音数 |
| --- | --- | ---: |
| 二胡、二胡短弓 | [sfzinstruments](https://github.com/sfzinstruments/aliexpress-erhu/tree/6615047b2fd06126877483e97b8bb4af9d00b080) | 20、17 |
| 古筝 | [Pufermufin](https://freesound.org/people/Pufermufin/sounds/396868/)、[像素小宝](https://github.com/sparklecatta-lang/XSXB-Band-Samples/blob/4ce222ecff5f6f1e38470b1e8b22eb31b1a3a040/guzheng.sfz) | 13 |
| 竹笛 | [Hypnotriod](https://freesound.org/people/Hypnotriod/packs/21613/)，含移调 | 11 |
| 葫芦丝 | [iluppai](https://freesound.org/people/iluppai/sounds/180239/) | 5 |
| 巴乌 | [Biggertigger2006](https://freesound.org/people/Biggertigger2006/sounds/723979/)，单音移调 | 1 |
| 高音笙 | [S099001](https://commons.wikimedia.org/wiki/File:Soprano_Sheng_Chromatic_Scale.ogg) | 11 |
| 北箫 | [pattingthestar，Raw Běixiāo Audio](https://opengameart.org/content/raw-b%C4%9Bixi%C4%81o-audio)，按实测音高校准 | 10 |
| 立式钢琴、小提琴、长笛 | [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE/tree/6dd651d55dde97fd4028699be9d4481f26917891) | 17、11、7 |

「我的采样」中可导入的录音由使用者自行提供。中国扬琴暂无内置实录。
