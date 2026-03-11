# ⚡ 5 分钟快速开始 - Codemagic iOS 构建

## 🎯 超简化的 5 个步骤

### Step 1: 上传到 GitHub (2 分钟) ✨

```bash
cd d:\worker\ios-portal
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/ios-portal.git
git push -u origin main
```

**✅ 验证：** 访问 https://github.com/YOUR_USERNAME/ios-portal 能看到文件

---

### Step 2: 注册 Codemagic (1 分钟) 🔐

1. 访问：https://codemagic.io/
2. 点击 **"Sign Up"**
3. 用 **GitHub 账号登录**
4. 授权访问

**✅ 验证：** 看到 "Welcome to Codemagic" 页面

---

### Step 3: 配置签名 (2 分钟) 📝

1. 找到你的项目 `ios-portal`
2. 点击 **"App Settings"**
3. 滚动到 **"Code Signing"**
4. 选择 **"iOS"** 标签
5. 点击 **"Add Apple ID"**
6. 输入 Apple ID 和密码
7. 完成验证（如需验证码）

**✅ 验证：** 显示 "Apple ID added successfully"

---

### Step 4: 开始构建 (等待 8 分钟) 🚀

1. 返回项目主页
2. 点击 **"Start your first build"**
3. 选择分支：`main`
4. 点击 **"Start build"**

**✅ 验证：** 看到实时构建日志在滚动

---

### Step 5: 下载安装 (2 分钟) 📱

#### 下载 IPA
1. 构建成功后，进入构建详情页
2. 找到 **"Artifacts"**
3. 点击下载 `.ipa` 文件

#### 安装到 iPhone（Windows）
1. 打开 **爱思助手** (i4.cn)
2. 连接 iPhone
3. 点击 **"导入 IPA"**
4. 选择刚下载的文件
5. 点击安装

**✅ 验证：** iPhone 主屏幕出现应用图标

---

## 🎉 完成！

现在你可以：
- 打开应用
- 测试 HTTP API（端口 6643）
- 开始开发功能

---

## 📋 关键信息速查

### Bundle ID
```
ai.droidrun.droidrun-ios-portal
```

### 需要修改的配置

**文件：** `codemagic/ExportOptions.plist`

**修改内容：**
```xml
<!-- 替换为你的 Team ID -->
<string key="teamID">YOUR_TEAM_ID</string>
```

**查找 Team ID：**
- 访问：https://developer.apple.com/account/#/membership
- 复制 Team/Organization ID

---

## ⚠️ 常见问题一行解决

| 问题 | 解决方案 |
|------|----------|
| 构建失败提示签名错误 | 检查 Apple ID 是否正确添加 |
| 应用闪退 | 设置 → 通用 → VPN 与设备管理 → 信任证书 |
| 无法安装 IPA | 确保设备 UDID 已添加到 Apple Developer |
| 找不到 Team ID | Apple Developer 后台 → Membership |

---

## 📚 详细文档索引

需要更多帮助？查看：

- 📖 **完整教程**: [CODEMAGIC_GUIDE.md](./CODEMAGIC_GUIDE.md)
- 📸 **图文教学**: [VISUAL_GUIDE.md](./VISUAL_GUIDE.md)
- ✅ **检查清单**: [BUILD_CHECKLIST.md](./BUILD_CHECKLIST.md)
- 🗂️ **资源索引**: [README_INDEX.md](./README_INDEX.md)

---

## 💡 重要提示

### 关于 Apple ID
- ✅ **免费账号**可以用（每 7 天重新签名）
- 💰 **付费账号** $99/年（有效期 1 年）

### 关于 Codemagic
- 🆓 **免费计划**: 每月 500 分钟（约 50-60 次构建）
- 💪 **足够个人使用**

### 关于时间
- ⏱️ **首次构建**: 约 10-15 分钟
- ⏱️ **后续构建**: 约 5-8 分钟（有缓存）

---

## 🎯 下一步行动

构建成功后：

1. **测试应用**
   ```bash
   # 在同一 WiFi 下，浏览器访问
   http://<iPhone-IP>:6643/
   ```

2. **设置自动构建**
   - App Settings → Triggering
   - 启用 "Build on push"

3. **继续开发**
   - 修改代码
   - git push 自动构建

---

## 📞 需要帮助？

遇到问题时：

1. 查看详细文档（上方链接）
2. Google 搜索错误信息
3. Codemagic 官方文档：https://docs.codemagic.io/

---

**祝你成功！** 🚀

记住：第一次可能会遇到一些问题，这很正常。按照文档一步步来，一定能成功！
