# Claude Code AI 日记系统

> 基于 Claude Code Subagent 的智能日记框架，保留个人风格的同时提供 AI 增强功能

## 🎯 系统特色

**真实 + AI增强**：不改变你的个人风格，只是让表达更流畅，让回忆更生动  
**隐私优先**：所有处理都在本地完成，个人内容完全受保护  
**苹果生态集成**：与备忘录无缝同步，随时随地记录想法  
**长期价值导向**：帮你区分有意义的努力和瞎忙，追踪个人成长

## 🤖 四个专业 Subagent

### 📝 diary-optimizer - 内容优化师
将随手记录润色成流畅日记，严格保留个人语气和情感。

### 🧠 diary-analyzer - 情感分析师  
智能提取情感状态、生活主题、重要程度标签，为长期回顾提供数据支持。

### 📊 diary-reviewer - 回顾生成师
识别生活模式，区分有意义的努力与瞎忙，生成个人成长洞察。

### 🔄 sync-manager - 同步管理师
处理苹果备忘录与本地系统之间的双向数据同步，基于AppleScript实现。

## 📁 项目架构

### 公开部分 (本仓库)
```
diary/
├── .claude/agents/          # 四个专业subagent定义
│   ├── diary-optimizer.md
│   ├── diary-analyzer.md
│   ├── diary-reviewer.md  
│   └── sync-manager.md
├── CLAUDE.md                # Claude Code 项目配置
├── README.md                # 使用文档
└── .gitignore               # Git配置
```

### 私有部分 (需要单独创建私有仓库)
```
diary-raw/                   # 建议创建私有仓库管理
├── raw/                     # 原始日记内容
├── processed/               # AI处理后的日记
├── analysis/                # 分析报告和标签数据
└── memories/                # 精选回忆片段
```

## 🚀 快速开始

### 1. 克隆系统框架
```bash
git clone https://github.com/threadshare/diary.git
cd diary
```

### 2. 创建私有内容目录
```bash
# 在同级目录创建私有仓库
cd ..
git clone https://github.com/YOUR_USERNAME/YOUR_PRIVATE_REPO.git diary-raw
cd diary-raw

# 创建必要目录
mkdir raw processed analysis memories
```

### 3. 在 Claude Code 中使用
```bash
cd diary  # 进入公开仓库目录
code .    # 使用 Claude Code 打开
```

## 📖 使用方法

### 基础日记写作
直接在 Claude Code 中输入日记内容：

```
今天心情有点复杂，项目又有新bug，感觉总是在救火...
```

系统会自动：
1. 🤖 调用 diary-optimizer 优化表达（保留你的语气）
2. 🧠 调用 diary-analyzer 分析情感和主题
3. 💾 保存到私有仓库的对应目录
4. 📊 显示完整的处理结果

### 高级功能
- `生成本月总结` → 自动调用 diary-reviewer
- `同步到备忘录` → 自动调用 sync-manager
- `从备忘录导入` → 自动导入新内容处理

## 🍎 苹果生态集成

### 备忘录设置
1. 在备忘录中创建名为"日记"的普通文件夹
2. 在移动端快速记录时保存到此文件夹
3. 使用 sync-manager 导入进行 AI 处理
4. 可选择将优化后内容同步回备忘录

## 🔧 自定义配置

每个 subagent 都可以根据个人偏好调整，编辑 `.claude/agents/` 中的对应文件即可。

## 🛡️ 隐私说明

- **双仓库分离**：系统代码公开，个人内容私有
- **本地处理**：所有AI处理都在本地进行
- **数据控制**：完全控制个人数据的存储和使用
- **可选同步**：可以选择性地与其他平台同步

## 🎉 开始使用

1. Fork 这个仓库获得系统框架
2. 创建你的私有内容仓库
3. 在 Claude Code 中开始写作
4. 让 AI 助手团队处理剩余工作

## 📄 开源协议

MIT License - 欢迎使用、修改和分享这个系统框架

---

*Built with ❤️ using Claude Code Subagents*