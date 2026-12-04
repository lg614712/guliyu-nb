# 赞赞鱼桌宠（ZanZan Fish Pet）

把一张「橙红色鱼形玩具竖大拇指」的照片做成 Windows 桌面宠物。角色外观完全保留原图质感，动作用逐帧 PNG 播放，支持点击点赞、喂小鱼干、定时提醒、鼠标穿透、桌面小屋面板。

## 功能

- 8 组动作：待机、眨眼、开心、打招呼、探头、点赞、吃东西、提醒播报（共 42 帧）
- 点赞 / 喂食两种互动，带好感度与统计
- 定时提醒：到点只在桌宠头顶气泡里显示提醒文字，不弹设置窗
- 头顶气泡自适应：文字多时最多 3 行、超出省略，永远不遮挡角色
- 桌宠大小四档（小 / 标准 / 大 / 超大），在小屋面板里即时切换
- 拖拽移动、边缘吸附、鼠标穿透、托盘菜单、开机自启由系统快捷方式决定

## 目录结构

```
src/main.ts               主进程：窗口、托盘、提醒调度、设置持久化
src/preload.ts            渲染进程桥接 API
src/shared/contracts.ts   类型与入参校验
src/renderer/pet/         桌宠窗口（HTML/CSS + 状态机驱动的逐帧播放）
src/renderer/dashboard/   小屋面板（互动、大小、开关、统计）
src/renderer/reminder/    提醒编辑窗
src/assets/pet/           42 帧运行素材（8 个状态）
incoming-assets/          生成用的原始帧（含 core-ip 母版）
tools/                    校验与打包脚本（qa-ui / qa-assets / validate-spec 等）
pet-spec.json             宠物规格：状态、触发器、互动、尺寸
```

## 本地构建

```bash
npm install
npm run check        # 类型检查 + 规格校验 + UI/素材/体验 QA
npm test             # 单元与端到端测试
npm run dev          # 开发模式预览
npm run package:win  # 打包到 release/
```

## 下载

发行包见 [Releases](../../releases)：下载 `赞赞鱼桌宠-win32-x64.zip`，解压后双击 `赞赞鱼桌宠.exe` 即可，无需安装。

## 使用

- 单击桌宠：点赞；右键：互动、添加提醒、打开小屋、鼠标穿透、隐藏
- 添加提醒：右键 → ⏰ 添加提醒 → 填内容和时间；到点只在头顶气泡提示
- 调节大小：右键 → 🏠 小屋 → 桌宠大小（4 档）
