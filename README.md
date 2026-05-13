# TRAE 配置同步仓库

这个仓库用于在多设备间同步 TRAE IDE 的配置，包括 Skills、Rules 和 MCP 配置。

## 📦 已配置的内容

### Skills（技能）
- `find-skills` - 技能发现和安装助手
- `document-translation` - 文档翻译技能，支持中英文对照翻译

### Rules（规则）
- `workflow.md` - 工作流程规则，定义输出格式、效率原则等
- `translation.md` - 翻译专项规则，包含翻译流程、质量检查等

## 🚀 在另一台电脑上使用

### 第一步：克隆仓库
```bash
git clone https://github.com/wc8287194/TRAEsettings.git
cd TRAEsettings
```

### 第二步：开始使用
打开 TRAE IDE，配置会自动生效！

## 📋 目录结构
```
TRAEsettings/
├── .trae/
│   ├── skills/
│   │   ├── find-skills/
│   │   │   └── SKILL.md
│   │   └── document-translation/
│   │       └── SKILL.md
│   └── rules/
│       ├── workflow.md
│       └── translation.md
└── .gitignore
```

## 🔄 更新和同步

### 拉取最新配置
```bash
git pull origin main
```

### 推送新配置
```bash
git add .trae/
git commit -m "更新配置"
git push origin main
```

## 📖 相关文档
- 配置指南 - 见 `配置指南.md`
- TRAE 官方文档：https://docs.trae.cn/

## 📄 许可证
MIT License
