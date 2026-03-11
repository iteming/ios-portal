# 📸 Codemagic 构建图文教程

本教程将带你一步步完成 Codemagic iOS 构建流程，配有详细截图说明。

---

## 目录

1. [上传项目到 GitHub](#1-上传项目到-github)
2. [注册 Codemagic 账号](#2-注册-codemagic-账号)
3. [添加项目到 Codemagic](#3-添加项目到-codemagic)
4. [配置代码签名](#4-配置代码签名)
5. [修改配置文件](#5-修改配置文件)
6. [开始构建](#6-开始构建)
7. [下载和安装 IPA](#7-下载和安装-ipa)

---

## 1. 上传项目到 GitHub

### 步骤 1.1：初始化 Git 仓库

在 PowerShell 中执行：

```powershell
cd d:\worker\ios-portal
git init
git add .
git commit -m "Initial commit: iOS Portal"
```

**预期输出：**
```
[master (root-commit) abc123] Initial commit: iOS Portal
 10 files changed, 500 insertions(+)
 create file mode 100644 README.md
 ...
```

### 步骤 1.2：创建 GitHub 仓库

1. 访问 https://github.com/new
2. 输入仓库名：`ios-portal`
3. 选择 Public 或 Private
4. **不要**勾选 "Initialize this repository with a README"
5. 点击 "Create repository"

### 步骤 1.3：推送到 GitHub

```powershell
git remote add origin https://github.com/YOUR_USERNAME/ios-portal.git
git branch -M main
git push -u origin main
```

**验证：** 刷新 GitHub 页面，应该能看到所有文件。

---

## 2. 注册 Codemagic 账号

### 步骤 2.1：访问官网

打开浏览器，访问：https://codemagic.io/

### 步骤 2.2：登录

1. 点击页面右上角的 **"Sign Up"** 按钮
2. 选择 **"Sign in with GitHub"**
3. 授权 Codemagic 访问你的 GitHub 账号

**预期结果：** 成功登录后，会看到 "Welcome to Codemagic" 页面。

---

## 3. 添加项目到 Codemagic

### 步骤 3.1：找到项目

1. 登录后，自动进入 "Apps" 页面
2. 如果没有自动显示，点击 **"Add application"**
3. 在项目列表中找到 `ios-portal`

### 步骤 3.2：添加应用

1. 点击 `ios-portal` 右侧的 **"Add application"** 按钮
2. 系统会自动识别这是一个 iOS 项目

**预期结果：** 进入项目配置页面。

---

## 4. 配置代码签名

### 步骤 4.1：进入代码签名设置

1. 在项目页面，点击左侧菜单的 **"App Settings"**
2. 滚动到下方，找到 **"Code Signing"** 部分
3. 点击 **"iOS"** 标签页

### 步骤 4.2：选择签名方式

推荐新手使用自动签名：

1. 选择 **"Automatic code signing"**
2. 点击 **"Add Apple ID"** 按钮

### 步骤 4.3：添加 Apple ID

填写表单：

- **Apple ID**: 你的 Apple 邮箱
- **Password**: Apple ID 密码
- **Team ID**: （可选，稍后手动配置）

如果开启了两步验证：
- 输入发送到设备的验证码
- 点击继续

**预期结果：** 显示 "Apple ID added successfully"

---

## 5. 修改配置文件

### 步骤 5.1：获取 Team ID

1. 访问：https://developer.apple.com/account/#/membership
2. 登录你的 Apple ID
3. 找到 "Membership Details"
4. 复制 Team/Organization ID（格式：XXXXXXXXXX）

### 步骤 5.2：编辑 ExportOptions.plist

在项目中打开文件：`codemagic/ExportOptions.plist`

找到这一行：
```xml
<string key="teamID">YOUR_TEAM_ID</string>
```

替换为：
```xml
<string key="teamID">ABC123XYZ</string>
```

（将 `ABC123XYZ` 替换为你的真实 Team ID）

### 步骤 5.3：提交并推送

```powershell
git add codemagic/ExportOptions.plist
git commit -m "Update Team ID for code signing"
git push origin main
```

---

## 6. 开始构建

### 步骤 6.1：触发首次构建

1. 返回 Codemagic 项目主页
2. 点击 **"Start your first build"** 按钮
3. 选择分支：`main`
4. 点击 **"Start build"**

### 步骤 6.2：查看构建进度

构建过程分为几个阶段：

1. **Environment setup** (1-2 分钟)
   - 准备 Mac 环境
   - 选择 Xcode 版本

2. **Cache restoration** (如果有缓存)
   - 恢复之前的构建缓存

3. **Scripts execution** (5-8 分钟)
   - Clean build
   - Build and Archive
   - Export IPA

4. **Artifacts publishing**
   - 上传 IPA 文件
   - 发送通知邮件

**实时日志：** 点击每个阶段可以查看详细日志。

### 步骤 6.3：构建成功

成功后会看到：

✅ 绿色对勾图标  
✅ "Build finished successfully"  
✅ 显示构建时间  
✅ Artifacts 部分显示可下载的 IPA  

### 步骤 6.4：处理构建失败

如果失败（红色❌）：

1. 点击失败的阶段查看详情
2. 查找错误信息
3. 参考 [BUILD_CHECKLIST.md](./BUILD_CHECKLIST.md) 的故障排除部分
4. 修复问题后重新触发构建

---

## 7. 下载和安装 IPA

### 步骤 7.1：下载 IPA 文件

1. 在构建详情页面，向下滚动
2. 找到 **"Artifacts"** 部分
3. 点击 `.ipa` 文件旁边的下载图标
4. 保存到电脑

### 步骤 7.2：安装到 iPhone（Windows）

#### 使用爱思助手：

1. **下载安装爱思助手**
   - 访问：https://www.i4.cn/
   - 下载并安装

2. **连接设备**
   - 用 USB 线连接 iPhone 到电脑
   - 在 iPhone 上点击"信任此电脑"

3. **导入 IPA**
   - 打开爱思助手
   - 点击左侧"应用游戏"
   - 点击顶部"导入 IPA"按钮
   - 选择下载的 IPA 文件

4. **安装**
   - 确认设备正确
   - 点击"安装到设备"
   - 等待安装完成

### 步骤 7.3：信任开发者证书

在 iPhone 上：

1. 打开 **设置**
2. 进入 **通用**
3. 滚动到 **VPN 与设备管理**（或"描述文件与设备管理"）
4. 找到你的开发者证书（显示你的 Apple ID 或团队名称）
5. 点击证书
6. 点击 **"信任"**
7. 确认信任

### 步骤 7.4：运行应用

1. 在 iPhone 主屏幕找到应用图标
2. 点击打开
3. 应该能看到应用启动
4. 应用会在端口 6643 启动 HTTP 服务器

---

## ✅ 验证服务

### 方法 1：查看应用日志

应用启动后，应该显示：
```
Starting Droidrun Portal Server on port 6643...
```

### 方法 2：访问 API

在同一 WiFi 网络下，用浏览器访问：
```
http://<iPhone-IP>:6643/
```

例如：`http://192.168.1.100:6643/`

应该看到 JSON 响应：
```json
{
  "description": "iOS Portal Server running..."
}
```

---

## 🎉 成功！

恭喜你完成了整个构建流程！

现在你可以：
- 测试各个 API 端点
- 开发新功能
- 设置自动构建（每次 push 自动部署）

---

## 📚 相关文档

- [QUICK_START.md](./QUICK_START.md) - 快速启动指南
- [CODEMAGIC_GUIDE.md](./CODEMAGIC_GUIDE.md) - 完整技术文档
- [BUILD_CHECKLIST.md](./BUILD_CHECKLIST.md) - 构建前检查清单

---

## 💡 小贴士

### 节省构建时间

1. **启用缓存**：已在配置文件中启用
2. **使用 M1 实例**：Codemagic 默认使用
3. **增量更新**：只修改必要的文件

### 自动化

设置自动构建：
1. App Settings → Triggering
2. 启用 "Build on push"
3. 选择分支：`main`

### 通知

设置邮件通知：
1. App Settings → Publishing
2. 添加接收邮箱
3. 选择通知条件（成功/失败）

---

祝你使用愉快！🚀
