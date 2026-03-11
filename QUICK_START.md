# 🚀 快速启动指南 - 5 分钟开始构建

## ⚡ 超简单步骤（新手推荐）

### 第 1 步：上传到 GitHub（2 分钟）

```bash
# 在 PowerShell 中执行以下命令
git init
git add .
git commit -m "Initial commit"

# 在 GitHub 创建新仓库后，执行：
git remote add origin https://github.com/YOUR_USERNAME/ios-portal.git
git push -u origin main
```

### 第 2 步：注册 Codemagic（1 分钟）

1. 访问：https://codemagic.io/
2. 点击 **"Sign Up"**
3. 用 GitHub 账号登录
4. 授权访问你的仓库

### 第 3 步：配置自动签名（2 分钟）

1. 在 Codemagic 找到你的项目
2. 点击 **"App Settings"** → **"Code Signing"**
3. 选择 **"iOS"** 标签
4. 点击 **"Add Apple ID"**
5. 输入你的 Apple ID（免费的就可以）
6. 完成验证

### 第 4 步：开始构建（等待 8 分钟）

1. 返回项目主页
2. 点击 **"Start build"**
3. 选择 `main` 分支
4. 点击开始

### 第 5 步：下载和安装（2 分钟）

**构建成功后：**

1. 进入构建详情页
2. 下载 `.ipa` 文件
3. 使用以下方法之一安装：

#### Windows 用户推荐：
- **爱思助手** (i4.cn)
- **PP 助手**

#### Mac 用户推荐：
- **Apple Configurator 2**

---

## 🎯 关键配置检查清单

在开始构建前，确保：

- [ ] 已注册 GitHub 账号
- [ ] 项目已推送到 GitHub
- [ ] 已注册 Codemagic 账号
- [ ] 已有 Apple ID（免费即可）
- [ ] 已在 Codemagic 添加 Apple ID
- [ ] iPhone UDID 已添加到描述文件（如果需要真机测试）

---

## ⚠️ 常见问题速查

### 问题 1：构建失败，提示 "No provisioning profiles found"

**解决：**
1. 进入 Codemagic → App Settings → Code Signing
2. 确保已添加 Apple ID
3. 重新触发构建

### 问题 2：安装后应用闪退

**解决：**
1. iPhone 设置 → 通用 → VPN 与设备管理
2. 找到你的开发者证书
3. 点击"信任"

### 问题 3：无法安装 IPA

**解决：**
- 确保 iPhone UDID 已添加到 Apple Developer 后台
- 重新构建并下载新的 IPA

---

## 📱 获取 iPhone UDID

### 方法 1：使用爱思助手（Windows/Mac）

1. 下载安装爱思助手
2. 连接 iPhone
3. 在设备信息中找到 UDID
4. 点击复制

### 方法 2：使用 iTunes（Windows）

1. 打开 iTunes
2. 连接 iPhone
3. 点击设备图标
4. 点击序列号区域（会切换显示 UDID）
5. 右键复制

### 添加到 Apple Developer

1. 访问：https://developer.apple.com/account/resources/devices/list
2. 点击 **"+"** 
3. 粘贴 UDID
4. 命名设备
5. 点击继续

---

## 💡 重要提示

### 关于 Apple ID

- **免费 Apple ID**：每 7 天需要重新签名，只能在自己设备上运行
- **付费 Apple ID（$99/年）**：有效期 1 年，可以分发到任意设备

### 关于 Codemagic

- **免费计划**：每月 500 分钟 Mac mini M1 构建时间
- **足够个人使用**：大约可以构建 50-60 次

### 关于 Bundle ID

默认的 Bundle ID 是：`ai.droidrun.droidrun-ios-portal`

如果需要修改，编辑：
- `droidrun-ios-portal.xcodeproj/project.pbxproj`
- 搜索 `PRODUCT_BUNDLE_IDENTIFIER`

---

## 🎉 成功标志

如果你看到：

✅ 构建状态显示 "Build finished successfully"  
✅ 成功下载了 `.ipa` 文件  
✅ IPA 文件成功安装到 iPhone  
✅ 应用可以正常打开  

恭喜你！构建流程已经完全打通！🚀

---

## 📞 需要更多帮助？

查看完整文档：[CODEMAGIC_GUIDE.md](./CODEMAGIC_GUIDE.md)

或者访问：
- Codemagic 官方文档：https://docs.codemagic.io/
- Codemagic YouTube 教程：https://www.youtube.com/c/CodemagicCI
