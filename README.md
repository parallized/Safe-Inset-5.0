# Safe Inset（Blender Addon）for 5.0+

在编辑模式对选中面执行更安全的 Inset
并尽量避免产生自交/塌陷几何。

- 原作者：Kushiro
- 许可证：`GPL-2.0-or-later`（见源码文件头部的 GPL 声明）
- 兼容性：原始 `bl_info` 目标 Blender 2.83+；本目录已在 Blender 5.0.1（commit `a3db93c5b259`）下做过小幅兼容/稳定性修复并验证可加载运行

## 功能

- 对选中面执行 inset 并重建面连接
- 可选合并（Merge）结果顶点（remove doubles）

## 安装

### 方式 A：安装 ZIP（推荐用于发布）

1. 将整个 `safe_inset/` 文件夹打包成 zip（zip 根目录应包含 `__init__.py`、`safe_inset.py`、`README.md`）
2. Blender：`Edit > Preferences > Add-ons > Install...` 选择该 zip
3. 搜索并启用 “Safe Inset”

### 方式 B：复制到 addons 目录（适合本地开发）

把 `safe_inset/` 放到：

- Windows：`%APPDATA%\\Blender Foundation\\Blender\\5.0\\scripts\\addons\\safe_inset`

然后在 Blender 插件列表中启用。

## 使用方法

1. 进入 `Edit Mode`
2. 切换到面选择（Face Select）
3. 选中一个或多个面
4. 视图里右键打开上下文菜单，点击 `Safe Inset`
5. 运行后可在 “Adjust Last Operation”（通常是左下角面板或按 `F9`）中调整参数并重算

也可以用脚本调用：

```py
import bpy
bpy.ops.mesh.safe_inset_operator(prop_plen=0.15, prop_ths=0.01, prop_merge=False, prop_mdist=0.04)
```

## 参数

- `Inset size`（`prop_plen`）：Inset 距离（与场景单位一致）
- `Threshold`（`prop_ths`）：几何判定/容差用阈值；模型尺度很小时建议减小
- `Merge Result`（`prop_merge`）：是否合并结果顶点
- `Merge Distance`（`prop_mdist`）：合并距离

## 已知限制与建议

- 面退化（重叠点/零长度边/极小面）可能导致失败或结果异常；建议先 `Merge by Distance`、清理重复点，并尽量保持面接近平面
- 非常复杂的 n-gon 或自交面，仍可能产生不理想拓扑；可先尝试三角化或分割

## 许可证（License）

本插件以 GNU GPL “v2 或更高版本”发布（`GPL-2.0-or-later`）。再分发时请保留许可证声明，并随发布包提供对应源码。

## 文件结构

- `__init__.py`：Blender 插件入口与注册（将操作项添加到编辑模式右键菜单）
- `safe_inset.py`：算法与 `mesh.safe_inset_operator` 实现
