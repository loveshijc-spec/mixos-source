# MixOS 软件源（GitHub 仓库内容）

把这个目录里的**全部内容**推到你的 GitHub 仓库（例如 `mixos-source`）的 `main` 分支根目录。

推完之后，只需要在 ZIP 引导层的 `config.js` 里把 `YOUR_USER` 改成你的 GitHub 用户名（一处），
其余所有数据、清单、版本、壁纸，以后都在 GitHub 网页上直接改，提交即生效，ZIP 不用再动。

## 目录

| 文件 | 说明 |
|---|---|
| `manifest.json` | 软件源清单：版本、各模块大小、sha256、url |
| `commands.json` | 命令表全量（中文自然语言指令） |
| `filesystem.json` | 文件系统种子（`/` + `C:` `D:`） |
| `apps.json` | 应用配置 / 窗口默认值 / 文件关联 |
| `i18n.json` | 中英文案 |
| `license.json` | 许可协议全文 |
| `wallpapers/` | 壁纸（SVG，纯背景） |

## 更新规则

1. 在这个页面上改文件 → Commit
2. 若启用 jsDelivr 加速，访问一次
   `https://purge.jsdelivr.net/gh/用户名/仓库名@main/manifest.json` 刷缓存
3. 改了模块内容，**必须同步更新 manifest.json 里的 `size` 和 `sha256`**
   （用仓库自带的 `tools/gen_manifest.py` 重新生成，或让 cloud-admin 管理页自动算）
4. 建议同时把 `version` 号往前推，MixOS 靠它判断要不要重新拉

## 离线兜底

拉不到源时，引导层用内置最小数据进入「离线安装模式」，系统仍可用，但功能不全。
