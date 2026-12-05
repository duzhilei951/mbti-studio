# MBTI·研析室 · Cherry Studio 小程序

融合开源标准 93 题映射体系（`zcw576020095/mbti-test`）与七级李克特量表及信度自检方法（`tianxingleo/ACGTI`），并接入 Cherry Studio 原生 `window.cherry.ai.chat` 能力，提供**量表实测 + 临界边界双型提示 + AI 多轮对话复核解读**的一体化桌面小程序。

## 核心能力

1. **双轨科学测评**：40 题七级连续量表（5 正向 + 5 反向平衡，防默认同意偏差）与经典 93 题二选一（已修复 TF=15 区间边界 Bug）自由切换。
2. **测量信度与临界边界自检**：输出维内作答一致性、中立选择率，46%–54% 边界维度标注相邻候选类型。
3. **AI 对话复核解读实验室**：基于你的四维净分、临界维度、8 维认知功能与关键作答题项，调用宿主大模型进行流式深度复核，支持多轮追问（如出 3 道反事实情景题二次核验类型）。
4. **双轨离线容灾**：在 Cherry Studio 内调用 `window.cherry.ai / storage / theme / clipboard`；在普通浏览器中自动降级为 `localStorage` 与离线仿真轨，不报错不白屏。

## 打包与发布

```bash
python F:/智能体开发/.agents/skills/HA-miniapp-creator/scripts/validate_miniapp.py F:/智能体开发/miniapps/mbti-studio
python F:/智能体开发/.agents/skills/HA-miniapp-creator/scripts/package_miniapp.py F:/智能体开发/miniapps/mbti-studio --release
```
