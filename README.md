# Grok Imagine 中文提示词助手

一个给 Grok Bot 用的 skill：你用一句中文随口说出想拍的视频，它帮你写成一段可以直接粘贴到 Grok Imagine 的专业视频提示词。

## 它能做什么

- 把"赛博朋克雨夜街头的猫"这样一句话，扩写成**按时间段分镜**的提示词（默认 15 秒，也支持 6 秒、10 秒）。
- 提示词里写清楚：**第一帧画面、每段的动作、运镜、光线、风格、声音/台词**，以及少量"保持不变"的说明。
- 同时给出**英文提示词和中文对照**：英文版直接复制去用，中文版方便你看懂、修改。
- 附带 **3 个风格变体**（比如电影写实、动漫、水墨）和**参考图 / 首尾帧小贴士**。

写提示词的方法参考了 xAI 官方文档：文字生视频会先根据提示词画第一帧再让它动起来，所以提示词开头要先把主体和画面写清楚；官方也建议写清楚运镜、光线和声音。详见文末的[参考资料](#参考资料)。

## 前后对比

**输入：**

```text
赛博朋克雨夜街头的猫
```

**输出（节选，完整版见 [examples/01-cyberpunk-rainy-cat.md](examples/01-cyberpunk-rainy-cat.md)）：**

> 方案：15 秒 16:9：雨夜的赛博朋克小巷，一只橘猫从霓虹灯下慢慢走过，抬头看头顶闪烁的全息锦鲤，最后跳上一只木箱，回头望向镜头。

```text
15s, 16:9.
First frame: low-angle medium shot of one orange tabby cat with wet fur sitting on wet asphalt in a narrow cyberpunk alley at night, steam rising from a street vent, glowing pink and cyan neon signs on both sides, rain falling through the light.
0–3s: The cat stands up and walks slowly toward the camera, paws splashing in shallow puddles. Slow, low tracking shot moving backward in front of the cat.
3–8s: A flickering cyan holographic koi fish swims across the air above the alley. The cat stops and looks up, ears turning toward it. Slow tilt up from the cat to the hologram, then back down.
8–15s: The cat leaps onto a wooden crate beside a noodle stall and sits, tail curled around its paws, looking back at the camera as rain keeps falling. Slow push-in to a close-up of the cat's face.
Style: cinematic, realistic fur and rain, neon color palette of pink, cyan, and deep blue.
Sound: steady rain, distant traffic hum, soft electronic synth pads, small splashes from the cat's paws. No dialogue.
Keep: only one cat, with the same orange tabby markings throughout.
```

## 怎么安装到 Grok Bot

1. 打开本仓库里的 [SKILL.md](SKILL.md)，复制全部内容。
2. 在 Grok Bot 的对话里，把内容发给它，并说："**请把这个保存为一个 skill**"。

就这么简单，不需要写代码。

## 怎么使用

安装好以后，直接用中文说出你的视频想法就行，例如：

- "帮我写一个 Grok Imagine 提示词：奶奶在厨房包饺子"
- "一瓶香水的广告视频，发小红书用，竖屏"
- "武侠竹林打斗，要帅一点，10 秒"

它会按这个顺序回复你：

1. **方案一句话**：时长、比例、故事梗概
2. **最终提示词**：英文版（复制用）+ 中文对照
3. **设置建议**：时长、画面比例、分辨率
4. **风格变体**：3 个可以替换的风格
5. **参考图 / 首尾帧小贴士**

然后把英文提示词粘贴到 Grok Imagine，按设置建议选好时长和比例，就可以生成了。

不满意的话，可以接着说："换成动漫风"、"改成 10 秒"、"加一句台词"，它会在原来的基础上修改。

## 示例

| 示例 | 输入 |
| --- | --- |
| [01 赛博朋克雨夜街头的猫](examples/01-cyberpunk-rainy-cat.md) | 赛博朋克雨夜街头的猫 |
| [02 奶奶在厨房包饺子](examples/02-grandma-dumplings.md) | 奶奶在厨房包饺子 |
| [03 电商：一瓶香水的广告](examples/03-perfume-product-ad.md) | 帮我做一瓶香水的广告视频，发小红书用 |
| [04 武侠竹林打斗](examples/04-wuxia-bamboo-fight.md) | 武侠竹林打斗，要帅一点 |

这些都是示例输出，用来展示效果。

## 小提示

- **英文还是中文提示词？** xAI 官方没有说明哪种语言的提示词效果更好，官方示例都是英文，所以默认给英文版 + 中文对照。欢迎你两种都试一下，在 Issues 里分享结果。
- **避免清单不要太长。** xAI 的图片提示词指南提到，很长的"不要……"清单容易被忽略。所以这个 skill 用 `Keep:` 写正面的"保持什么不变"。
- **功能以实际为准。** 参考图、首尾帧等功能在不同平台（网页、App、API）上的入口可能不一样，请以你使用的界面为准。

## 参考资料

- xAI 文档：Video overview（文字生视频：描述镜头，包括运镜、光线和声音；1.5 先画第一帧再让它动起来）— https://docs.x.ai/developers/model-capabilities/video/overview
- xAI 文档：Reference-to-video（参考图、首尾帧、关键帧，以及用 `<IMAGE_0>` 引用参考图）— https://docs.x.ai/developers/model-capabilities/video/reference-to-video
- xAI 文档：Image prompting guide（先写主体；避免清单要短）— https://docs.x.ai/developers/model-capabilities/images/prompting-guide
- xAI 官方示例：xai-cookbook — https://github.com/xai-org/xai-cookbook

## 许可证

[MIT](LICENSE) © 2026 Brandon Liu

---

# English

## Grok Imagine Chinese Prompt Assistant

A Grok Bot skill that turns one casual Chinese sentence describing a video idea into a professional, ready-to-paste **Grok Imagine** video prompt.

### What it does

- Expands a short idea like "赛博朋克雨夜街头的猫" (a cat on a cyberpunk street on a rainy night) into a **time-segmented** prompt (15 s by default, also 6 s or 10 s).
- Spells out the **first frame, the action in each segment, camera movement, lighting, style, sound/dialogue**, and a short "keep unchanged" note.
- Outputs the **English prompt plus a Chinese translation**, side by side (top and bottom).
- Adds **3 style variants** and **tips on reference images / first and last frames**.

The prompt structure follows xAI's official docs: on `grok-imagine-video-1.5`, text-to-video renders a first frame from the prompt and then animates it, and the docs advise describing the shot, including camera movement, lighting, and sound.

### Install in Grok Bot

1. Open [SKILL.md](SKILL.md) and copy all of it.
2. Paste it into a chat with your Grok Bot and say: "**Please save this as a skill.**"

No coding needed.

### Use

Just describe your video idea in Chinese. The skill replies with: (1) a one-line plan, (2) the final prompt in English with a Chinese translation, (3) suggested settings (duration, aspect ratio, resolution), (4) style variants, and (5) reference-image tips. Paste the English prompt into Grok Imagine and generate.

### Examples

See the [examples/](examples/) folder: a cyberpunk rainy-night cat, a grandmother making dumplings, a perfume ad, and a wuxia bamboo-forest fight. They are sample outputs.

### Notes

- xAI does not say whether English or Chinese prompts work better; its examples are in English, so English is the default output.
- Keep avoid-lists short: xAI's image prompting guide notes that long avoid lists are easy to ignore.
- Reference images and pinned frames may be available differently across the web app, mobile apps, and API.

### Sources

- https://docs.x.ai/developers/model-capabilities/video/overview
- https://docs.x.ai/developers/model-capabilities/video/reference-to-video
- https://docs.x.ai/developers/model-capabilities/images/prompting-guide
- https://github.com/xai-org/xai-cookbook

### License

[MIT](LICENSE) © 2026 Brandon Liu
