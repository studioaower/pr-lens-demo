# PR-Lens · 交互式语音代码导读 Demo

> 用「真人语音导读 + 实体小红点逐行指示 + 右栏分层架构动画 + 左侧实时文件列表」，把一个大型跨模块 PR 讲透。

## 🌐 在线体验网址

- **GitHub Pages 展示页**：https://studioaower.github.io/pr-lens-demo/
- **对应原 PR（GitCode）**：https://gitcode.com/Ascend/MindIE-Motor/merge_requests/1622/diffs  
  （`Ascend/MindIE-Motor !1622` · 【feature】增加池化数据迁移特性：K8s 主动缩容 KV 保留 & 整实例故障重配置）

## ✨ 核心体验亮点

- **🎧 语音导读 + 60fps 实体小红点**：基于《卡字》声学停顿与起音对齐算法，先将小红点落在 `def ...` 函数声明再滑入核心实现，周围代码保持 100% 清晰不变暗。
- **🎬 右栏常驻 5 级分层动画**：开场先用总架构动画建立心智模型，随后按讲解自动切换至入口 `prestop.py`、底层 `memcache/migration.py`、控制面 `scale_in_migration.py` 与故障抢救 `kv_migration_service.py` 分层动画。
- **📁 左侧实时变更文件列表 + 阶段拆解树**：完整列出本次 PR 全部 7 个变更文件，随语音切换自动点亮红点与 `当前` 标记，也可随时点击任意文件查看 Diff。
- **⌨️ 交互快捷键 & 移动端适配**：
  - `Space`：随时暂停 / 继续播放
  - `E`：暂停播放、隐藏右栏动画并打开疑问/修改建议框，一键复制 **AI 二轮修订 Prompt**
  - `Esc`：关闭修订框并返回实时动画
  - 自适应桌面端、半屏平板与手机端浏览
