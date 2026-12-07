# Redmi K30 Ultra (cezanne) MIUI 14.0.5.0 KernelSU 云编译工程

本目录已包含针对你的 Redmi K30 Ultra (`M2006J10C` / MIUI `V14.0.5.0.SJNCNXM` / Android 12) 提取的完整内核配置与 GitHub Actions 自动编译脚本：

- `stock_config`：从当前手机 `/proc/config.gz` 提取的原厂配置
- `.github/workflows/build-cezanne-miui14-ksu.yml`：基于官方 `cezanne-r-oss` (4.14.186) + Google Clang 11 + 原厂 ThinLTO/CFI + `MODVERSIONS` CRC 兼容补丁 + 锁死 `vermagic=-perf-00252-g2f26b5917fd6` 的 KernelSU 编译工作流

## 使用步骤（3 步）

1. 在 GitHub 上新建一个空仓库（Public 或 Private 均可，例如 `cezanne-miui14-ksu`）。
2. 将本目录（`d:\project\redmi\tools\ksu_kernel\github_actions_kit`）里的全部文件（注意包含 `.github` 隐藏文件夹）推送到该仓库的 `main` 分支：
   ```powershell
   cd d:\project\redmi\tools\ksu_kernel\github_actions_kit
   git init -b main
   git add .
   git commit -m "Add cezanne MIUI 14 KernelSU workflow"
   git remote add origin https://github.com/<你的用户名>/<你的仓库名>.git
   git push -u origin main
   ```
3. 打开 GitHub 仓库的 **Actions** 页面 → 点击 **Build Redmi K30 Ultra (cezanne) MIUI 14 KernelSU Kernel** → 点击 **Run workflow**（默认选 `sukisu-ultra` 即可）。
4. 等待约 15–25 分钟编译完成后，在页面底部的 **Artifacts** 下载 `cezanne-miui14-sukisu-ultra-kernel.zip`，解压得到 `Image.gz` 放到本机后告诉我路径，我会帮你打包进原厂 `boot.img` 并刷入实测。
