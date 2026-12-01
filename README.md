# 小鲸鱼（TinyWhale）

一个使用 GTK4 原生控件渲染的 DeepSeek 桌面客户端。

登录时只借助一次 WebKit 获取 token 和 Cookie；进入主窗口后，会话列表、历史消息、
发送、流式回答全部通过 DeepSeek 网页端内部 HTTP + SSE 接口完成，再由 GTK 控件重新排版，
不再把官方网页当作聊天界面。

![小鲸鱼主界面](assets/screenshot-current.png)

> 本项目使用非官方内部接口，可能随 DeepSeek 网页版改版失效。请只在自己的账号上使用。

## 下载

最新版本：**1.5.0（超精简版，约 3.3 MB）**

- Releases：https://github.com/keithubyte/tinywhale/releases
- 直接下载：https://github.com/keithubyte/tinywhale/releases/tag/v1.5.0

```bash
chmod +x TinyWhale-x86_64.AppImage
./TinyWhale-x86_64.AppImage
```

AppImage 只包含应用代码和资源，不包含 GTK、Python、WebKit、Node 或 MathJax。

### 运行依赖

Ubuntu / Debian：

```bash
sudo apt install python3 python3-gi gir1.2-gtk-4.0 gir1.2-webkit-6.0
```

如果系统缺少 WebKit 6.0 的 GI 数据，应用会尝试使用随包附带的
`vendor/typelib`。

### 数学公式依赖（可选）

数学公式默认通过系统 Node.js + MathJax 渲染。未安装时应用仍可正常使用，
公式会降级为 Unicode 文本。

```bash
sudo apt install nodejs npm
sudo npm install -g mathjax-full
```

应用会自动读取 `npm root -g`，也可以用环境变量显式指定：

```bash
export NODE_PATH="$(npm root -g)"
export DSD_NODE="$(command -v node)"
```

## 功能

- 原生 Markdown 排版：标题、列表、引用、表格、代码块、链接
- 数学公式：行内公式、块级公式、SVG 渲染
- SSE 流式回答，支持停止生成
- 深度思考与智能搜索开关，新会话默认开启
- 会话列表：置顶、今天、昨天、7 天内、更早
- 重命名、置顶、分享、多选、删除会话
- 删除非当前会话时只更新列表，不刷新正文
- 会话搜索、历史分页加载
- 文件/图片上传、图片缩略图、应用内图片查看器
- 图片另存为、上一张/下一张浏览
- 对话长图预览、保存、复制
- 行内代码选中高亮、复制
- Bash 代码块可提取终端命令，点击复制
- 正文右键用户消息跳转清单，支持跳到正文末尾
- 选中文本右键复制 / Google it
- 重新生成回答、编辑并重新发送用户消息
- 主题跟随系统 / 浅色 / 深色
- 界面字体、正文字体、等宽字体和正文行距设置
- 浅色/深色主题下的完整 UI 适配

## 首次登录

1. 启动应用。
2. 在登录窗口中使用手机号、密码或扫码登录。
3. 登录成功后自动读取 `localStorage.userToken` 和 Cookie。
4. 主窗口加载会话列表，不再加载官方聊天网页。

如果自动读取失败，可以从浏览器 DevTools →
Application → Local Storage → `https://chat.deepseek.com` → `userToken`
复制 token，使用手动登录入口。

登录失效时应用会提示重新登录。

## 从源码运行

```bash
git clone https://github.com/keithubyte/tinywhale.git
cd tinywhale/deepseek-native

./run.sh --demo   # 本地 Demo，不需要账号
./run.sh          # 使用真实账号
```

源码目录首次运行时会解压自带的 Node 运行时；源码版仍包含完整的 MathJax 依赖。

数据默认保存在：

```text
deepseek-native/.profile/
├── config/deepseek-native/session.json
├── data/deepseek-native/
└── cache/
```

清空登录状态：

```bash
./run.sh --fresh
```

## 项目结构

```text
deepseek-native/
├── app.py              # GTK4 主窗口和全部原生界面
├── api.py              # DeepSeek HTTP / SSE / 文件接口
├── mathjax_render.py   # Node + MathJax 公式渲染
├── share_image.py      # 对话长图渲染
├── run.sh              # 源码启动脚本
├── assets/             # 图标和界面截图
└── vendor/             # 可选运行时依赖
```

### 依赖策略

- **AppImage 超精简版**：不内置 Node/MathJax，体积约 3.3 MB
- **源码版**：保留 `vendor/node` 和完整 MathJax，开发时公式开箱即用
- GTK、PyGObject、WebKitGTK 始终由系统提供，不随 AppImage 打包

## 已知限制

- 使用 DeepSeek 网页端内部接口，接口变化可能导致功能失效
- 登录依赖 WebKitGTK，某些受限环境需要关闭 WebKit 沙箱
- 图片、文件上传和分享功能依赖 DeepSeek 服务端
- 长图分享在本地渲染，复杂排版可能与网页端存在细微差异

## 开发

主要依赖：

- Python 3
- GTK 4
- PyGObject
- WebKitGTK 6.0
- libsoup 3
- Node.js + MathJax（可选，公式渲染）

语法检查：

```bash
python3 -m py_compile app.py api.py mathjax_render.py share_image.py
```

## 致谢

界面和交互参考 DeepSeek 网页版及桌面端设计。鲸鱼图标用于本项目的应用标识和助手头像。

本项目与 DeepSeek 官方无关。
