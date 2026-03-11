# ✅ Codemagic 构建前检查清单

## 📋 必须完成的项目

### 1. GitHub 准备
- [ ] 已创建 GitHub 账号
- [ ] 已在本地初始化 git 仓库 (`git init`)
- [ ] 已提交所有代码 (`git add .` 和 `git commit -m "Initial commit"`)
- [ ] 已在 GitHub 创建新仓库
- [ ] 已关联远程仓库并推送 (`git push -u origin main`)

**验证命令：**
```bash
git status
git log --oneline
git remote -v
```

### 2. Codemagic 账号
- [ ] 已访问 https://codemagic.io/
- [ ] 已使用 GitHub 账号登录
- [ ] 已授权 Codemagic 访问 GitHub
- [ ] 已在 Codemagic 添加项目（ios-portal）

### 3. Apple ID 配置
- [ ] 已有 Apple ID（免费即可）
- [ ] 已在 Codemagic 的 App Settings → Code Signing → iOS 中添加 Apple ID
- [ ] Apple ID 已通过验证（可能需要输入验证码）

### 4. 设备 UDID（真机测试必需）
- [ ] 已获取 iPhone 的 UDID
  - 方法：使用爱思助手或 iTunes
- [ ] 已将 UDID 添加到 Apple Developer 后台
  - 网址：https://developer.apple.com/account/resources/devices/list
- [ ] 等待描述文件自动更新（Codemagic 会自动处理）

### 5. 项目配置文件
以下文件已创建在项目根目录：

- [x] `codemagic.yaml` - Codemagic 构建配置
- [x] `codemagic/ExportOptions.plist` - IPA 导出配置
- [x] `.gitignore` - Git 忽略文件配置

**需要手动修改的文件：**

#### codemagic/ExportOptions.plist
编辑此文件，替换以下内容：

```xml
<!-- 替换为你的 Team ID -->
<string key="teamID">YOUR_TEAM_ID</string>
```

**如何查找 Team ID：**
1. 访问：https://developer.apple.com/account/#/membership
2. 复制你的 Team/Organization ID（格式类似：XXXXXXXXXX）

### 6. Bundle ID 确认
当前项目的 Bundle ID：`ai.droidrun.droidrun-ios-portal`

- [ ] 确认此 Bundle ID 未被占用（Codemagic 会自动创建）
- [ ] 或已在 Apple Developer 后台注册此 Bundle ID

---

## 🚀 开始构建

当以上所有项目都打勾后，可以开始构建：

### 步骤：

1. **访问 Codemagic 项目页面**
   - https://codemagic.io/apps

2. **找到你的 ios-portal 项目**

3. **点击 "Start build"**

4. **选择分支：`main`**

5. **点击 "Start build" 按钮**

6. **等待构建完成**（约 5-10 分钟）

7. **查看构建日志**
   - 如果有错误，点击查看详情
   - 常见错误见下方故障排除

8. **构建成功后下载 IPA**
   - 进入构建详情页
   - 找到 "Artifacts" 部分
   - 点击下载 `.ipa` 文件

---

## 🔧 故障排除

### ❌ 构建失败：签名错误

**错误信息示例：**
```
No provisioning profiles found
Code signing failed
```

**解决方案：**
1. 返回 Codemagic → App Settings → Code Signing
2. 确认 Apple ID 已正确添加
3. 确认 Bundle ID 正确
4. 重新触发构建

### ❌ 构建失败：Team ID 缺失

**错误信息示例：**
```
error: Please specify a team ID
```

**解决方案：**
1. 打开 `codemagic/ExportOptions.plist`
2. 将 `YOUR_TEAM_ID` 替换为真实的 Team ID
3. 提交并推送到 GitHub
4. 重新构建

### ❌ 无法安装 IPA

**可能原因：**
- 设备 UDID 未添加到描述文件
- 证书不受信任

**解决方案：**
1. 确认 UDID 已添加到 Apple Developer 后台
2. 重新构建获取新的 IPA
3. 在 iPhone 上信任开发者证书

### ❌ 应用闪退

**解决方案：**
1. iPhone 设置 → 通用 → VPN 与设备管理
2. 找到开发者证书
3. 点击"信任"
4. 如果仍然闪退，检查：
   - Bundle ID 是否匹配
   - 描述文件是否包含当前设备
   - 证书是否有效

---

## 📱 安装到 iPhone

### Windows 用户：

#### 使用爱思助手：
1. 下载并安装爱思助手 (https://www.i4.cn/)
2. 连接 iPhone 到电脑
3. 打开爱思助手
4. 进入"应用游戏"
5. 点击"导入 IPA"
6. 选择下载的 IPA 文件
7. 点击安装

### Mac 用户：

#### 使用 Apple Configurator 2：
1. 从 App Store 下载 Apple Configurator 2
2. 连接 iPhone 到 Mac
3. 打开 Apple Configurator 2
4. 将 IPA 文件拖放到设备上

---

## ✅ 验证成功

构建和安装成功的标志：

- [x] Codemagic 显示 "Build finished successfully"
- [x] 成功下载了 `.ipa` 文件
- [x] IPA 文件成功安装到 iPhone
- [x] 应用图标出现在主屏幕
- [x] 应用可以正常打开
- [x] 可以看到 HTTP 服务器启动日志（端口 6643）

---

## 🎯 下一步

构建成功后：

1. **测试应用功能**
   - 访问 `http://localhost:6643` 查看服务状态
   - 测试各个 API 端点

2. **设置自动构建**
   - 每次 push 到 main 分支自动构建
   - 接收构建结果邮件通知

3. **分享给团队成员**
   - 使用 TestFlight 分发
   - 或直接分享 IPA 文件

---

## 📞 获取帮助

如果遇到问题：

1. 查看详细文档：[CODEMAGIC_GUIDE.md](./CODEMAGIC_GUIDE.md)
2. 查看快速指南：[QUICK_START.md](./QUICK_START.md)
3. 访问 Codemagic 官方文档：https://docs.codemagic.io/
4. 加入 Codemagic Slack 社区
5. 查看 YouTube 教程：https://www.youtube.com/c/CodemagicCI

---

**祝你构建成功！** 🎉

如有任何问题，请随时查阅文档或寻求社区帮助。
