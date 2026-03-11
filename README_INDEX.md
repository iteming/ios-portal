# 📚 Codemagic iOS 构建完整教程索引

欢迎使用 Codemagic 构建 iOS 项目！本索引将帮助你快速找到所需资源。

---

## 🎯 推荐学习路径

### 如果你是第一次使用：

**按顺序阅读以下文档：**

1. **[QUICK_START.md](./QUICK_START.md)** ⭐ 开始这里！
   - 5 分钟快速启动指南
   - 超简单的 5 个步骤
   - 适合想快速看到结果的你

2. **[VISUAL_GUIDE.md](./VISUAL_GUIDE.md)** 📸 
   - 图文教程，详细截图说明
   - 每一步都有预期结果
   - 适合喜欢跟着操作的你

3. **[BUILD_CHECKLIST.md](./BUILD_CHECKLIST.md)** ✅
   - 构建前检查清单
   - 确保万无一失
   - 操作前务必核对

4. **[CODEMAGIC_GUIDE.md](./CODEMAGIC_GUIDE.md)** 📖
   - 完整技术文档
   - 深入理解原理
   - 故障排除大全

---

## 📋 文档用途说明

### QUICK_START.md（快速启动）

**适合场景：**
- 想尽快看到应用运行
- 不喜欢读长篇大论
- 已经有一定开发经验

**包含内容：**
- 5 步快速流程
- 关键配置检查
- 常见问题速查

**预计用时：** 15 分钟

---

### VISUAL_GUIDE.md（图文教程）

**适合场景：**
- 第一次使用 Codemagic
- 喜欢跟着步骤操作
- 需要详细的视觉指引

**包含内容：**
- 7 个详细步骤
- 每步的预期结果
- 截图位置说明

**预计用时：** 30 分钟

---

### BUILD_CHECKLIST.md（检查清单）

**适合场景：**
- 准备开始构建前
- 遇到构建问题时
- 确保没有遗漏步骤

**包含内容：**
- 必须完成的项目列表
- 验证命令
- 故障排除方案

**预计用时：** 10 分钟（检查）

---

### CODEMAGIC_GUIDE.md（完整指南）

**适合场景：**
- 想深入了解原理
- 遇到复杂问题
- 需要高级功能配置

**包含内容：**
- 完整的理论讲解
- 多种签名方案
- 高级配置选项
- 详细故障排除

**预计用时：** 60 分钟（通读）

---

## 🗂️ 项目文件说明

### 已创建的配置文件

```
ios-portal/
├── codemagic.yaml              # Codemagic 构建配置（核心）
├── codemagic/
│   └── ExportOptions.plist     # IPA 导出配置（需修改）
├── .gitignore                  # Git 忽略文件
├── QUICK_START.md              # 快速启动指南
├── VISUAL_GUIDE.md             # 图文教程
├── BUILD_CHECKLIST.md          # 检查清单
├── CODEMAGIC_GUIDE.md          # 完整指南
└── README_INDEX.md             # 本文件
```

### 各文件作用

#### codemagic.yaml
- **作用**：定义整个构建流程
- **内容**：环境配置、构建脚本、产物导出
- **修改**：通常不需要修改

#### codemagic/ExportOptions.plist
- **作用**：配置如何导出 IPA 文件
- **内容**：Team ID、Bundle ID、签名方式
- **修改**：**必须修改** Team ID 字段！

#### .gitignore
- **作用**：避免提交不必要的文件
- **内容**：Xcode 缓存、构建产物等
- **修改**：根据需要调整

---

## 🚀 快速行动指南

### 立即开始（最快路径）

```bash
# 1. 上传到 GitHub（2 分钟）
cd d:\worker\ios-portal
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/ios-portal.git
git push -u origin main

# 2. 访问 Codemagic（1 分钟）
# https://codemagic.io/

# 3. 配置签名（2 分钟）
# App Settings → Code Signing → Add Apple ID

# 4. 开始构建（8 分钟）
# 点击 "Start build"

# 5. 下载安装（2 分钟）
# 下载 IPA → 爱思助手安装
```

**总计用时：** 约 15 分钟

---

## 🎓 分步学习法

### 第一阶段：理解概念（10 分钟）

阅读内容：
- 什么是 Codemagic？
- 为什么需要云构建？
- iOS 代码签名原理

推荐阅读：[CODEMAGIC_GUIDE.md](./CODEMAGIC_GUIDE.md) 的前两章

### 第二阶段：动手实践（30 分钟）

跟随操作：
- [VISUAL_GUIDE.md](./VISUAL_GUIDE.md) 的 7 个步骤
- 确保每步都成功

### 第三阶段：验证测试（10 分钟）

检查清单：
- [BUILD_CHECKLIST.md](./BUILD_CHECKLIST.md) 所有项目打勾

### 第四阶段：深入学习（可选）

进阶内容：
- 自动构建配置
- TestFlight 分发
- CI/CD 集成

---

## ❓ 常见问题索引

### 按问题类型查找

#### 账号相关

**Q: 需要付费的 Apple Developer 账号吗？**
- A: 不需要，免费账号即可（但有限制）
- 详见：[CODEMAGIC_GUIDE.md](./CODEMAGIC_GUIDE.md#费用说明)

**Q: Codemagic 免费额度够用吗？**
- A: 每月 500 分钟，约可构建 50-60 次
- 详见：[QUICK_START.md](./QUICK_START.md#关于-codemagic)

#### 构建相关

**Q: 构建失败怎么办？**
- A: 查看日志 → 定位错误 → 对照故障排除
- 详见：[BUILD_CHECKLIST.md](./BUILD_CHECKLIST.md#故障排除)

**Q: 构建需要多长时间？**
- A: 首次约 10 分钟，后续有缓存约 5 分钟
- 详见：[VISUAL_GUIDE.md](./VISUAL_GUIDE.md#步骤-62查看构建进度)

#### 安装相关

**Q: Windows 如何安装 IPA？**
- A: 使用爱思助手或 PP 助手
- 详见：[VISUAL_GUIDE.md](./VISUAL_GUIDE.md#步骤-72安装到-iphone-windows)

**Q: 应用闪退怎么回事？**
- A: 通常是证书未信任或描述文件问题
- 详见：[BUILD_CHECKLIST.md](./BUILD_CHECKLIST.md#应用闪退)

#### 配置相关

**Q: Team ID 在哪里找？**
- A: Apple Developer 后台 → Membership
- 详见：[VISUAL_GUIDE.md](./VISUAL_GUIDE.md#步骤-51获取-team-id)

**Q: Bundle ID 是什么？**
- A: 项目的唯一标识符，格式：com.company.appname
- 本项目默认：`ai.droidrun.droidrun-ios-portal`

---

## 🛠️ 工具和资源

### 必需的工具

1. **Git** - 版本控制
   - 下载：https://git-scm.com/

2. **GitHub 账号** - 代码托管
   - 注册：https://github.com/signup

3. **Apple ID** - 代码签名
   - 已有 Apple 账号即可

### 推荐的工具

1. **爱思助手** (Windows)
   - 安装 IPA 到 iPhone
   - 下载：https://www.i4.cn/

2. **iTunes** (Windows)
   - 获取设备 UDID
   - 从 Microsoft Store 下载

3. **VS Code** - 编辑配置文件
   - 下载：https://code.visualstudio.com/

### 在线资源

1. **Codemagic 官方文档**
   - https://docs.codemagic.io/

2. **Apple Developer**
   - https://developer.apple.com/

3. **Codemagic YouTube**
   - https://www.youtube.com/c/CodemagicCI

---

## 📞 获取帮助的途径

### 遇到问题时的解决顺序

1. **首先查阅文档**
   - 90% 的问题都能在这里找到答案
   - 使用本文档索引快速定位

2. **搜索错误信息**
   - Google/Bing 搜索错误关键词
   - 加上 "Codemagic iOS" 前缀

3. **查看官方文档**
   - Codemagic Docs
   - Apple Developer Forums

4. **寻求社区帮助**
   - Codemagic Slack
   - Stack Overflow
   - GitHub Issues

---

## 🎯 成功标准

完成本教程后，你应该能够：

- ✅ 独立使用 Codemagic 构建 iOS 项目
- ✅ 理解 iOS 代码签名的基本原理
- ✅ 将 IPA 安装到 iPhone 进行测试
- ✅ 排查常见的构建和安装问题
- ✅ 配置自动构建和分发流程

---

## 📈 进阶路线

掌握基础后，可以学习：

1. **TestFlight 分发**
   - 内部测试员
   - 外部测试员
   - 自动化提交

2. **CI/CD 集成**
   - 自动测试
   - 自动构建
   - 自动部署

3. **多环境管理**
   - Development
   - Staging
   - Production

4. **性能优化**
   - 减少构建时间
   - 优化缓存策略
   - 并行构建

---

## 🌟 小贴士

### 节省时间

- 启用缓存（已在配置中）
- 使用 M1 实例（Codemagic 默认）
- 只修改必要的文件

### 避免常见错误

- 仔细核对 Team ID
- 确认 Bundle ID 匹配
- 确保 UDID 已添加

### 最佳实践

- 保持配置文件简洁
- 使用环境变量存储敏感信息
- 定期更新依赖
- 记录构建问题和解决方案

---

## 📝 反馈和贡献

如果你发现文档有问题或有改进建议：

1. 提交 Issue
2. 提交 Pull Request
3. 分享你的使用经验

---

**祝你构建顺利！** 🎉

记住：每个开发者都是从第一步开始的，遇到问题很正常。关键是耐心阅读文档，一步步解决问题。

加油！💪
