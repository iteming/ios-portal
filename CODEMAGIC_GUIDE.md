# Codemagic iOS 构建指南

## 📋 第一步：准备 GitHub 仓库和 Apple Developer 账号

### 1.1 上传项目到 GitHub

```bash
# 初始化 git 仓库（如果还没有）
git init

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: iOS Portal project"

# 关联远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/YOUR_USERNAME/ios-portal.git

# 推送到 main 分支
git push -u origin main
```

### 1.2 注册 Apple Developer 账号

访问：https://developer.apple.com/

**选择账号类型：**
- **免费账号**：可以在自己的设备上测试，但需要每 7 天重新签名
- **付费账号（$99/年）**：可以分发到任意设备，有效期 1 年

---

## 🔧 第二步：创建 Codemagic 账户并连接项目

### 2.1 注册 Codemagic

1. 访问 https://codemagic.io/
2. 点击 **"Sign Up"**
3. 使用 **GitHub 账号登录**
4. 授权 Codemagic 访问你的 GitHub 仓库

### 2.2 添加项目

1. 登录后，点击 **"Add application"**
2. 找到你的 `ios-portal` 仓库
3. 点击 **"Add application"**

---

## 📱 第三步：配置 iOS 代码签名（重要！）

### 方案 A：使用 Codemagic 自动签名（推荐新手）

#### 3.1 在 Codemagic 配置签名

1. 进入项目页面 → 点击 **"App Settings"**
2. 左侧菜单选择 **"Code Signing"**
3. 选择 **"iOS"** 标签
4. 选择 **"Automatic code signing"**

#### 3.2 上传 Apple ID

1. 在 **"Apple ID"** 部分，点击 **"Add Apple ID"**
2. 输入你的 Apple ID 和密码
3. 如果开启了两步验证，需要输入验证码

#### 3.3 配置 Bundle ID

1. 打开 `droidrun-ios-portal/ContentView.swift` 查看当前的 Bundle ID
2. 或者修改 `project.pbxproj` 中的 Bundle ID
3. 确保与 Apple Developer 后台的 Bundle ID 一致

### 方案 B：手动配置签名（高级）

#### 3.4 创建证书和描述文件

1. 访问 https://developer.apple.com/account/resources/certificates/list
2. 创建 **iOS Distribution Certificate**
3. 下载 `.cer` 文件

#### 3.5 创建 Ad Hoc 描述文件

1. 访问 https://developer.apple.com/account/resources/profiles/list
2. 创建 **Ad Hoc Provisioning Profile**
3. 选择你的 App ID
4. 选择证书
5. 添加要测试的设备 UDID
6. 下载 `.mobileprovision` 文件

#### 3.6 上传到 Codemagic

1. 在 Codemagic 的 **Code Signing** 页面
2. 上传证书和描述文件
3. 设置密码保护

---

## ⚙️ 第四步：配置项目文件

### 4.1 更新 ExportOptions.plist

编辑 `codemagic/ExportOptions.plist`：

```xml
<!-- 替换为你的 Team ID -->
<string key="teamID">YOUR_TEAM_ID</string>

<!-- 替换为你的 Bundle ID -->
<key>ai.droidrun.portal</key>
<string>你的 Bundle ID</string>
```

**查找 Team ID：**
1. 访问 https://developer.apple.com/account/#/membership
2. 复制你的 Team ID（通常是 10 位字母数字）

### 4.2 检查 Bundle Identifier

打开 Xcode 项目文件，确认 Bundle ID：

```bash
# 如果没有 Xcode，可以直接编辑项目文件
# 搜索：PRODUCT_BUNDLE_IDENTIFIER
# 默认可能是：ai.droidrun.portal 或 com.yourname.portal
```

---

## 🚀 第五步：开始构建

### 5.1 触发首次构建

1. 返回 Codemagic 项目主页
2. 点击 **"Start your first build"**
3. 选择分支（通常是 `main`）
4. 点击 **"Start build"**

### 5.2 查看构建进度

- 构建过程会显示实时日志
- 大约需要 5-10 分钟
- 成功后会显示 **"Build finished successfully"**

### 5.3 下载 IPA 文件

1. 构建完成后，进入构建详情页面
2. 找到 **"Artifacts"** 部分
3. 点击下载 `.ipa` 文件

---

## 📲 第六步：安装 IPA 到 iPhone

### 方法 A：使用 Apple Configurator 2（推荐）

#### 6.1 在 Mac 上安装 Apple Configurator 2

如果你没有 Mac，跳到方法 C

#### 6.2 安装步骤

1. 在 Mac 上从 App Store 下载 **Apple Configurator 2**
2. 用 USB 线连接 iPhone 到 Mac
3. 信任电脑
4. 打开 Apple Configurator 2
5. 将 IPA 文件拖放到设备上

### 方法 B：使用 iTunes/Finder

#### 6.3 通过 iTunes 安装

1. 打开 iTunes（Windows）或 Finder（macOS Catalina+）
2. 连接 iPhone
3. 选择设备
4. 选择 **"文件共享"**
5. 选择你的应用
6. 拖入 IPA 文件

### 方法 C：使用第三方工具（无需 Mac）

#### 6.4 使用爱思助手（i4Tools）

1. 下载爱思助手：https://www.i4.cn/
2. 连接 iPhone 到电脑
3. 打开爱思助手
4. 进入 **"应用游戏"** → **"导入 IPA"**
5. 选择下载的 IPA 文件
6. 点击安装

#### 6.5 使用 PP 助手

类似爱思助手的操作流程

---

## 🔍 第七步：信任开发者证书

### 7.1 在 iPhone 上信任证书

1. 打开 **设置** → **通用** → **VPN 与设备管理**
2. 找到你的开发者证书
3. 点击 **"信任"**
4. 确认信任

### 7.2 运行应用

现在你可以打开应用了！

---

## ⚠️ 常见问题解决

### Q1: 构建失败，提示签名错误

**解决方案：**
```yaml
# 在 codemagic.yaml 中添加
scripts:
  - name: Fix code signing
    script: |
      /usr/libexec/PlistBuddy -c "Set :CODE_SIGN_STYLE Manual" \
        droidrun-ios-portal.xcodeproj/project.pbxproj
```

### Q2: Bundle ID 不匹配

**解决方案：**
1. 检查 `ExportOptions.plist` 中的 Bundle ID
2. 检查 Xcode 项目中的 Bundle ID
3. 确保两者一致

### Q3: 设备未添加到描述文件

**解决方案：**
1. 获取设备 UDID：
   - 连接 iPhone 到电脑
   - iTunes/Finder 点击序列号区域
   - 复制 UDID
2. 在 Apple Developer 后台添加设备
3. 重新创建描述文件
4. 重新构建

### Q4: 应用闪退

**原因：** 证书过期或描述文件失效

**解决方案：**
1. 检查证书是否有效
2. 重新生成描述文件
3. 重新构建并安装

---

## 💰 费用说明

### Codemagic 免费额度

- **Mac mini M1**: 每月 500 分钟（约 8 小时）
- **足够个人开发者使用**

### Apple Developer 账号

- **免费**: $0/年（功能受限）
- **个人**: $99/年（推荐）
- **企业**: $299/年（不适合个人）

---

## 📊 优化建议

### 加快构建速度

1. **启用缓存**（已在配置文件中启用）
2. **使用 M1 实例**（更快）
3. **减少不必要的依赖**

### 自动化工作流

```yaml
# 添加自动发布到 TestFlight
publishing:
  app_store_connect:
    api_key: $APP_STORE_CONNECT_API_KEY
    issuer_id: $APP_STORE_CONNECT_ISSUER_ID
    submit_to_testflight: true
```

---

## 🎯 下一步

构建成功后，你可以：

1. **设置自动构建**：每次 push 自动构建
2. **分发到 TestFlight**：方便测试
3. **集成 CI/CD**：自动化测试和部署
4. **监控构建状态**：接收邮件通知

---

## 📞 获取帮助

- Codemagic 文档：https://docs.codemagic.io/
- Codemagic Slack 社区
- Apple Developer 论坛

祝你构建成功！🎉
