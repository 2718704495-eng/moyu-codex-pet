# 墨羽 Moyu — Codex 桌面 Q 版宠物

![Moyu animation overview](assets/contact-sheet.png)

一个为 Codex Desktop 制作的原创动漫风 Q 版桌面宠物。墨羽会根据任务状态切换动作：安静待机、左右移动、挥手、工作、等待选择、复核结果，以及成功或失败反馈。

> 非官方社区项目，与 OpenAI 或任何动漫作品、出版社、动画制作委员会无关。

## 亮点

- 8×11、共 88 格的 Codex v2 精灵图集
- 9 组任务状态动画与 16 个注视方向
- 左跑采用逐帧镜像，保持正确步态顺序
- 三段式工作反馈：思考、处理、确认
- 三段式等待选择反馈
- 成功轻跳与失败失落动作
- 多段待机：呼吸、眨眼、低头与侧看
- 透明背景、边缘去溢和自动图集验证

## 安装

1. 下载本仓库。
2. 将 `pet/moyu` 复制到：

   ```text
   ~/.codex/pets/moyu
   ```

3. 重启 Codex Desktop，或在宠物选择器中重新选择“墨羽”。

macOS/Linux 示例：

```bash
mkdir -p ~/.codex/pets/moyu
cp -R pet/moyu/. ~/.codex/pets/moyu/
```

安装前建议备份已有的同名目录。

## 状态映射

| 状态 | 动画 |
|---|---|
| `idle` | 呼吸、眨眼、低头、侧看 |
| `running-right` | 向右移动 |
| `running-left` | 向左移动 |
| `waving` | 挥手问候 |
| `jumping` | 成功后的开心轻跳 |
| `failed` | 惊讶、泄气、低头失落 |
| `waiting` | 三种等待用户选择姿势 |
| `running` | 思考、处理、确认 |
| `review` | 扫视、检查、轻微点头 |
| `look` | 16 个方向注视 |

Codex 的状态触发由应用内部控制。当前 `pet.json` 不支持额外的随机动画组，因此多种动作被编排在每个标准状态的帧循环中。

## 规格与验证

- Sprite contract: Codex pet v2
- Atlas: `1536 × 2288`
- Grid: `8 × 11`
- Cell: `192 × 208`
- Format: lossless WebP with alpha
- Validation: passed with no structural errors or transparent RGB residue

验证结果保存在 [`qa/validation.json`](qa/validation.json)。

## 项目定位与权利说明

墨羽以原创名称公开，角色外观采用常见的动漫 Q 版设计语言。本项目不宣称、暗示或获得任何第三方动漫角色授权，也不使用第三方角色名进行宣传。

当前仓库未授予精灵图的再分发、商品化或训练用途许可。安装供个人使用不代表获得对素材的商业授权。若要二次发布、制作周边或用于商业产品，请先完成独立的版权审查。

## Contributing

欢迎提交问题、动作建议和兼容性反馈。请勿提交官方动漫截图、受保护角色素材、Logo、台词或未经许可的衍生资源。

如果这个小宠物让你的 Codex 工作区更有陪伴感，欢迎点一个 Star。

---

## English

Moyu is an original anime-inspired chibi desktop pet for Codex Desktop. It includes nine task-state animations, sixteen look directions, expressive idle and work loops, clean left/right movement, and success/failure reactions.

Copy `pet/moyu` to `~/.codex/pets/moyu`, then restart Codex Desktop or reselect the pet.

This is an unofficial community project and is not affiliated with OpenAI or any anime franchise. No redistribution or commercial license is granted for the sprite artwork.
