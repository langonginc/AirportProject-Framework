# AirportProject-Framework

用于为 **Airport Project** 一次性编译 **Godot 4.7.2 Encrypted PCK（AES-256）自定义导出模板** 的公开仓库。

> 本仓库仅包含 GitHub Actions 编译流水线，不包含任何游戏源码、资源或业务密钥。通过将 C++ 源码编译拆分到公开仓库，可免费使用 GitHub Actions 的 `ubuntu-latest` / `windows-latest` / `macos-latest` runner 完成 4 平台模板编译；游戏主仓库 `langonginc/AirportProject` 的日常发版仅需 2–3 分钟直接下载复用即可。

## 包含平台

- `linux_release.x86_64`
- `windows_release_x86_64.exe`（含 D3D12 + Vulkan）
- `windows_release_arm64.exe`（含 D3D12 + Vulkan）
- `macos.zip`（Universal：`arm64` + `x86_64`）

## 首次使用步骤

### 1. 推送至 GitHub 公开仓库

```bash
cd ~/AirportProject-Framework
git init -b main
git add .
git commit -m "Add Godot 4.7.2 encrypted export template build workflow"
git remote add origin https://github.com/langonginc/AirportProject-Framework.git
git push -u origin main
```

### 2. 生成并配置 AES-256 加密密钥

在本地执行：

```bash
openssl rand -hex 32
```

将生成的 64 位十六进制字符串作为 Repository Secret **`SCRIPT_AES256_ENCRYPTION_KEY`** 同时配置到**两个仓库**：
1. 本仓库：`langonginc/AirportProject-Framework` -> `Settings -> Secrets and variables -> Actions`
2. 游戏主仓库：`langonginc/AirportProject` -> `Settings -> Secrets and variables -> Actions`

### 3. 手动触发一次性编译

打开本仓库的 **Actions -> `Build Encrypted Export Templates` -> Run workflow**：
- `godot_version`：保持 `4.7.2`
- `release_tag`：保持 `templates-4.7.2`

等待约 25–45 分钟后，会在本仓库 Releases 下生成 `templates-4.7.2` 预发布资产 `encrypted_templates_4.7.2.stable.zip`。此后除非升级 Godot 版本或主动轮换 AES 密钥，无需再次运行。

## 安全说明

- 本工作流**仅启用 `workflow_dispatch`**，未开启 `pull_request` / `pull_request_target` 触发器，避免外部 PR 访问 Secret。
- 请勿在本仓库存放任何游戏源码、RSA 私钥或服务端管理密钥。
