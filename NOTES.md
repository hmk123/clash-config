# NOTES — Clash 配置仓库搭建记录

## 2026-11-27 建立

### 目标
在 GitHub 建一个公开的 Clash 配置模板仓库，README 顶部横幅 + 配置注释中植入推广链接
`https://qiaomimi.de/#/register?code=bkMedjlH`。

### 关键技术点

#### 1. 本机 git clone GitHub 被 reset 的解决办法

**现象**：`git clone https://github.com/xxx/yyy.git` 报
`fatal: unable to access ... Recv failure: Connection was reset`，
但 `Invoke-WebRequest https://api.github.com` 返回 200 正常。

**原因**：本机没有运行代理（系统代理 ProxyEnable=0，无 HTTP_PROXY 环境变量，
常见代理端口 7890/7897/10808 均无监听），git 走 HTTP/2 时握手被干扰。

**解决**：强制 git 使用 HTTP/1.1，无需代理即可克隆：

```powershell
git -c http.version=HTTP/1.1 -c http.postBuffer=524288000 clone --depth 1 <url> <dir>
```

此方法实测有效，可作为本机克隆 GitHub 的默认姿势。

#### 2. MetaCubeX/mihomo 已不是 Clash 内核

**踩坑**：GitHub API 显示 `MetaCubeX/mihomo` 有 36184 star、Python 语言，
但实际克隆下来是**星穹铁道的 Python Pydantic 数据模型库**（作者 KT，v1.1.7），
最后一次提交 2025-02-21，与 Clash 内核毫无关系。仓库已被替换/易主，star 是历史残留。

**教训**：不要只看 star 数和仓库名就克隆，务必先核对
`description` + `language` + `pushed_at` + 实际文件内容。

**结论**：改为自建配置仓库，不依赖任何上游代码，规避 LICENSE 与内容不符的风险。

#### 3. 文件写入工具的路径问题

`write` 工具在中文路径（`D:\Users\sd\Desktop\项目集合\clash\README.md`）下
报 `file no longer exists`，改用 PowerShell `Set-Content -Encoding UTF8` 正常。

#### 4. YAML 校验方法

用 PyYAML 做两级校验，避免推上去是坏配置：

```python
import yaml, io
with io.open(path, encoding="utf-8") as f:
    yaml.safe_load(f)
```

第二级做**结构一致性检查**：遍历 `rules`，确认每个 `RULE-SET` 引用的规则集
存在于 `rule-providers`、每个规则目标分组存在于 `proxy-groups`。
这一步能抓出拼写错误和 emoji 不一致问题。

**注意**：Windows 控制台默认 GBK，打印 emoji 会 `UnicodeEncodeError`，
需先设 `$env:PYTHONIOENCODING = "utf-8"`。

### 仓库结构

```
clash/
├── configs/
│   ├── clash-config.yaml        # 订阅接入版（proxy-providers）
│   ├── clash-config-local.yaml  # 本地节点版（proxies 手填）
│   └── rules.yaml               # 独立规则片段
├── docs/
│   ├── 快速开始.md
│   ├── 客户端配置路径.md
│   └── 常见问题.md
├── README.md    # 顶部推广横幅 + 底部回链
├── LICENSE      # MIT
└── .gitignore   # 排除 providers/ ruleset/ 防止订阅泄漏
```

### 推广链接植入位置（共 4 处，符合「横幅 + 注释」策略）

1. README 顶部居中横幅（大号，最显眼）
2. README 「快速开始」正文内联
3. README 底部居中回链
4. `configs/*.yaml` 文件头注释

### 待办

- [ ] 用 PAT 创建远程仓库并推送（等待用户提供 token）
- [ ] 推送后核对 GitHub 页面渲染效果
