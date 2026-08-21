# first-gltf-glb
简单的小vue项目，用于gltf模型和glb模型相互转换
新版本：见根目录下的新App.vue用于跟换src/App.vue。更新了载入模型后位置固定在远点而不是由模型数据确定
# 项目依赖说明

本项目是一个基于 Vue 3 和 Three.js 的 glTF / GLB 模型预览与格式转换工具。

## 运行环境

- Node.js：建议使用 20 或更高版本
- npm：随 Node.js 一同安装

## 生产依赖

| 包 | 当前安装版本 | 用途 |
| --- | --- | --- |
| `vue` | `3.5.41` | 构建模型导入、信息面板和导出操作的界面。 |
| `three` | `0.179.1` | 渲染 3D 场景；使用其 `GLTFLoader` 导入 GLB/GLTF、`GLTFExporter` 导出两种格式，以及 `OrbitControls` 实现视角控制。 |

## 开发与构建依赖

| 包 | 当前安装版本 | 用途 |
| --- | --- | --- |
| `vite` | `7.3.6` | 本地开发服务器和生产构建工具。 |
| `@vitejs/plugin-vue` | `6.0.8` | 让 Vite 能够编译 Vue 单文件组件（`.vue`）。 |

## 安装

在项目根目录执行：

```powershell
npm.cmd install
```

若 PowerShell 已允许执行 npm 脚本，也可以使用：

```powershell
npm install
```

## 常用命令

```powershell
# 启动开发服务器
npm.cmd run dev

# 生成生产构建文件到 dist 目录
npm.cmd run build

# 本地预览生产构建
npm.cmd run preview
```

## 说明

- 所有模型解析、预览与格式转换均在浏览器本地完成，无后端依赖。
- `package-lock.json` 会锁定实际安装版本；团队协作或部署时应一并提交该文件。
