<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./static/portal-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="./static/portal.png">
  <img src="./static/portal.png"  width="full">
</picture>

[![GitHub stars](https://img.shields.io/github/stars/droidrun/ios-portal?style=social)](https://github.com/droidrun/ios-portal/stargazers)
[![Discord](https://img.shields.io/discord/1360219330318696488?color=7289DA&label=Discord&logo=discord&logoColor=white)](https://discord.gg/ZZbKEZZkwK)
[![Documentation](https://img.shields.io/badge/Documentation-📕-blue)](https://docs.droidrun.ai)
[![Twitter Follow](https://img.shields.io/twitter/follow/droid_run?style=social)](https://x.com/droid_run)


一个全面的 iOS 自动化门户，通过 HTTP API 提供 iOS 设备 UI 状态提取和自动化交互能力。

## 概述

Droidrun iOS Portal 是一个专门的 iOS 应用程序，通过运行 UI 测试来暴露设备自动化能力的 RESTful HTTP API。它由两个主要组件组成：

1. **Portal App** (`droidrun-ios-portal`): 作为宿主的最小化 SwiftUI 应用程序
2. **Portal Server** (`droidrun-ios-portalUITests`): 基于 XCTest 的 HTTP 服务器，提供自动化 API

## 架构

该门户利用 iOS XCTest 框架和 XCUITest 能力来：
- 提取 UI 状态信息（无障碍树、截图）
- 执行自动化交互（点击、滑动、文本输入）
- 启动和管理应用程序
- 处理设备级输入

### 关键组件

- **DroidrunPortalServer**: XCTest 类，在端口 6643 上运行 HTTP 服务器
- **DroidrunPortalHandler**: HTTP 路由处理器，定义 REST API 端点
- **DroidrunPortalTools**: 核心自动化引擎，实现设备交互
- **AccessibilityTree**: UI 状态提取和压缩工具

## API 参考

### 设备信息

#### GET `/`
返回基本设备信息和描述。

**响应:**
```json
{
  "description": "设备描述字符串"
}
```

### 视觉与状态提取

#### GET `/vision/state`
获取当前手机状态，包括活动应用和键盘状态。

**响应:**
```json
{
  "activity": "com.example.app - 屏幕标题",
  "keyboardShown": false
}
```

#### GET `/vision/a11y`
提取当前 UI 状态的无障碍树。

**响应:**
```json
{
  "accessibilityTree": "压缩的无障碍树字符串"
}
```

#### GET `/vision/screenshot`
捕获当前屏幕的截图。

**响应:** PNG 图像数据 (Content-Type: image/png)

### 应用管理

#### POST `/inputs/launch`
通过 Bundle Identifier 启动应用程序。

**请求体:**
```json
{
  "bundleIdentifier": "com.example.app"
}
```

**响应:**
```json
{
  "message": "opened com.example.app"
}
```

### 手势自动化

#### POST `/gestures/tap`
在屏幕坐标上执行点击手势。

**请求体:**
```json
{
  "rect": "{{x,y},{width,height}}",
  "count": 1,
  "longPress": false
}
```

**响应:**
```json
{
  "message": "tapped element"
}
```

#### POST `/gestures/swipe`
从指定坐标执行滑动手势。

**请求体:**
```json
{
  "x": 100.0,
  "y": 200.0,
  "dir": "up"
}
```

**支持的方向:** `up`, `down`, `left`, `right`

**响应:**
```json
{
  "message": "swiped"
}
```

### 输入自动化

#### POST `/inputs/type`
在聚焦的输入框中输入文本。

**请求体:**
```json
{
  "rect": "{{x,y},{width,height}}",
  "text": "Hello World"
}
```

**响应:**
```json
{
  "message": "entered text"
}
```

#### POST `/inputs/key`
按下设备硬件按键。

**请求体:**
```json
{
  "key": 0
}
```

**支持的按键:**
- `0`: Home 键
- `4`: 操作按钮
- `5`: 相机按钮

**响应:**
```json
{
  "message": "pressed key"
}
```

## 功能特性

### UI 状态提取
- **无障碍树**: 移除内存地址后的 UI 层次结构压缩表示
- **截图**: PNG 格式的屏幕捕获
- **应用状态**: 当前应用程序上下文和键盘状态

### 自动化能力
- **应用启动**: 通过 Bundle Identifier 启动任何已安装的应用
- **触摸交互**: 单击、双击、长按
- **手势识别**: 四个方向的滑动手势
- **文本输入**: 自动打字，带键盘处理
- **硬件按键**: 设备按钮按下

### 智能功能
- **应用管理**: 自动应用切换和状态管理
- **键盘检测**: 智能键盘存在检测
- **焦点管理**: 确保文本输入的proper元素焦点
- **错误处理**: 全面的错误报告和验证

## 使用方法

### 前置条件
- iOS 设备或模拟器
- 具有 XCTest 能力的 Xcode
- 设备的网络访问权限

### 运行门户

1. 在目标 iOS 设备上构建并运行门户应用
2. XCTest 套件将自动在端口 6643 上启动 HTTP 服务器
3. 服务器将持续运行直到测试会话结束

### 客户端集成

该门户设计用于与自动化代理配合工作，这些代理可以：
- 向门户端点发送 HTTP 请求
- 处理无障碍树数据以理解 UI
- 协调多个自动化操作
- 处理截图分析以进行视觉验证

### 客户端使用示例

```python
import requests

# 获取设备信息
response = requests.get('http://device-ip:6643/')
device_info = response.json()

# 截取截图
screenshot = requests.get('http://device-ip:6643/vision/screenshot')
with open('screenshot.png', 'wb') as f:
    f.write(screenshot.content)

# 获取无障碍树
a11y = requests.get('http://device-ip:6643/vision/a11y').json()
print(a11y['accessibilityTree'])

# 启动应用
requests.post('http://device-ip:6643/inputs/launch', 
              json={'bundleIdentifier': 'com.apple.mobilesafari'})

# 执行点击
requests.post('http://device-ip:6643/gestures/tap',
              json={'rect': '{{100,200},{50,50}}', 'count': 1})
```

### 完整工作示例

```python
import asyncio
from typing import List, Dict, Any, Tuple
from droidrun import IOSTools, DroidAgent
import logging

# 配置日志
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class CompleteIOSTools(IOSTools):
    """IOSTools 的完整实现，包含所有必需的抽象方法。"""

    def _set_context(self, ctx):
        """设置工作流上下文（DroidAgent 所需）。"""
        self._ctx = ctx

    async def get_date(self) -> str:
        """获取 iOS 设备上的当前日期和时间。"""
        try:
            import requests

            date_url = f"{self.url}/system/date"
            response = requests.get(date_url)
            if response.status_code == 200:
                return response.json().get("date", "Unknown")
            else:
                # 备用方案：返回当前系统时间
                import datetime

                return datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        except Exception:
            import datetime

            return datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    async def get_apps(self, include_system: bool = True) -> List[Dict[str, Any]]:
        """获取已安装的应用，包含 Bundle Identifier 和名称。"""
        # 使用 await 因为我们重写了 list_packages 为异步方法
        packages = await self.list_packages(include_system_apps=include_system)
        # 转换为方法期望的格式
        return [{"package": pkg, "label": pkg.split(".")[-1]} for pkg in packages]

    def _extract_element_coordinates_by_index(self, index: int) -> Tuple[int, int]:
        """通过索引从元素中提取中心坐标。"""
        if not self.clickable_elements_cache:
            raise ValueError("没有缓存 UI 元素。请先调用 get_state。")

        # 查找具有给定索引的元素
        for element in self.clickable_elements_cache:
            if element.get("index") == index:
                center_x = element.get("center_x")
                center_y = element.get("center_y")
                if center_x is not None and center_y is not None:
                    return (int(center_x), int(center_y))

        raise ValueError(f"未找到索引为 {index} 的元素")

    async def input_text(self, text: str, index: int = -1, clear: bool = False) -> str:
        """
        在 iOS 设备上输入文本。

        参数:
            text: 要输入的文本。可以包含空格、换行符和特殊字符，包括非 ASCII 字符。
            index: 要输入文本的元素索引（可选，-1 表示使用最后点击的元素）
            clear: 是否在输入前清除现有文本（iOS 当前不支持）

        返回:
            结果消息
        """
        try:
            import requests
            import time

            # 如果提供了有效的索引，先点击该元素
            if index >= 0:
                await self.tap_by_index(index)

            # 注意：clear 参数当前不被 iOS 门户 API 支持
            # 未来增强可以添加清除文本的支持

            # 使用最后点击的元素的 rect，如果没有则使用默认值
            rect = self.last_tapped_rect if self.last_tapped_rect else "0,0,100,100"

            type_url = f"{self.url}/inputs/type"
            payload = {"rect": rect, "text": text}

            response = requests.post(type_url, json=payload)
            if response.status_code == 200:
                time.sleep(0.5)  # 等待文本输入完成
                return f"文本输入完成：{text[:50]}{'...' if len(text) > 50 else ''}"
            else:
                return f"错误：文本输入失败。HTTP {response.status_code}"

        except Exception as e:
            return f"发送文本输入时出错：{str(e)}"

    async def tap_on_index(self, index: int) -> str:
        """tap_by_index 的别名。"""
        return await self.tap_by_index(index)

    def _format_elements(self, elements: List[Dict[str, Any]]) -> str:
        """为 LLM 格式化元素。"""
        lines = []
        for elem in elements:
            idx = elem.get("index")
            text = elem.get("text", "")
            type_ = elem.get("type", "")
            lines.append(f"[{idx}] {type_} '{text}'")
        return "\n".join(lines)

    # 重写 IOSTools 同步方法为异步方法，以兼容 DroidAgent

    async def get_state(self):
        # 调用父类同步方法
        state_dict = super().get_state()

        a11y_tree = state_dict.get("a11y_tree", [])
        phone_state = state_dict.get("phone_state", {})

        formatted_text = self._format_elements(a11y_tree)
        focused_text = ""  # 暂无焦点信息

        return formatted_text, focused_text, a11y_tree, phone_state

    async def tap_by_index(self, index: int) -> str:
        return super().tap_by_index(index)

    async def swipe(
        self, start_x: int, start_y: int, end_x: int, end_y: int, duration_ms: int = 300
    ) -> bool:
        return super().swipe(start_x, start_y, end_x, end_y, duration_ms)

    async def drag(
        self,
        start_x: int,
        start_y: int,
        end_x: int,
        end_y: int,
        duration_ms: int = 3000,
    ) -> bool:
        return super().drag(start_x, start_y, end_x, end_y, duration_ms)

    async def back(self) -> str:
        try:
            return super().back()
        except NotImplementedError:
            return "错误：iOS 不支持返回键"

    async def press_key(self, keycode: int) -> str:
        return super().press_key(keycode)

    async def start_app(self, package: str, activity: str = "") -> str:
        return super().start_app(package, activity)

    async def take_screenshot(self) -> Tuple[str, bytes]:
        return super().take_screenshot()

    async def list_packages(self, include_system_apps: bool = False) -> List[str]:
        return super().list_packages(include_system_apps)

    async def get_memory(self) -> List[str]:
        return super().get_memory()

    async def complete(self, success: bool, reason: str = "") -> None:
        return super().complete(success, reason)


async def main():
    from droidrun import load_llm
    import os

    GEMINI_API_KEY = ""

    os.environ["GOOGLE_API_KEY"] = GEMINI_API_KEY

    tools = CompleteIOSTools(
        url="http://localhost:6643",
    )

    llm = load_llm("GoogleGenAI", model="gemini-2.5-flash")

    agent = DroidAgent(
        goal="打开设置并检查 WiFi",
        tools=tools,
        llms=llm,  # 提供 LLM 实例
    )

    result = await agent.run()
    print(f"\n✅ 结果：{result}")


if __name__ == "__main__":
    asyncio.run(main())


```

## 技术细节

### 依赖项
- **FlyingFox**: Swift 的 HTTP 服务器框架
- **XCTest**: iOS 自动化测试框架
- **SwiftUI**: 用户界面框架

### 服务器配置
- **端口**: 6643（可配置）
- **协议**: HTTP/1.1
- **内容类型**: JSON, PNG 图像
- **线程**: 支持 Async/await

### 坐标系
- 使用 iOS 坐标系（点，不是像素）
- 矩形格式：`"{{x,y},{width,height}}"`
- 滑动坐标指定起始点

## 限制

- 需要 iOS 测试环境才能运行
- 仅限于可通过 XCUITest 访问的应用
- 远程操作需要网络访问
- 某些系统级交互可能受到限制

## 安全考虑

- 该门户提供完整的设备自动化访问权限
- 应仅在受控测试环境中使用
- 网络访问应限制为受信任的客户端
- 生产环境使用请考虑实现身份验证

## 贡献

该项目是更大的 Droidrun 自动化框架的一部分。贡献应专注于：
- 增强的 UI 状态提取
- 额外的手势支持
- 改进的错误处理
- 性能优化

## 许可证

本项目根据 MIT 许可证授权 - 详情见 LICENSE 文件。

---

**注意**: 这是 Droidrun 框架的 iOS 门户组件。对于完整的自动化工作流，请与使用该门户 API 编排自动化任务的相应代理组件集成。
