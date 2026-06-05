# Cloud Asset Scanner Starter

一个适合初学者学习和二次开发的 AWS 云资产扫描工具。它会读取本地 AWS 凭据，调用 AWS 的 `List*` 和 `Describe*` 类 API，生成一份本地 JSON 资产清单，并可用仓库自带的静态页面查看结果。

本项目基于 [nccgroup/aws-inventory](https://github.com/nccgroup/aws-inventory) 改造，保留 Apache-2.0 许可证。我的改造重点是 Python 3 兼容、去除老旧依赖、增加无 GUI 运行模式、整理项目说明和学习路线。

## 功能

- 扫描指定 AWS 服务和区域的云资源。
- 支持 `--dry-run`，先预览会调用哪些 API。
- 支持 `--no-gui`，在终端里直接运行，适合服务器和学习环境。
- 生成 `gui/aws_inventory_data-<profile>.json`，可用 `gui/dist/index.html` 本地查看。
- 使用 AWS 标准凭据链：环境变量、`~/.aws/credentials`、AWS profile、SSO 登录后的缓存等。

## 快速开始

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

先确认本地能读取 AWS 服务模型：

```powershell
python aws_inventory.py --list-svcs
```

预览扫描 EC2 和 S3 时会调用的 API：

```powershell
python aws_inventory.py --services ec2 s3 --regions us-east-1 --dry-run --no-gui --list-operations
```

执行一次实际扫描：

```powershell
python aws_inventory.py --profile default --services ec2 s3 --regions us-east-1 --no-gui
```

扫描完成后，打开 `gui/dist/index.html`，选择生成的 `gui/aws_inventory_data-default.json` 查看资产树。

## 安全说明

建议使用只读权限账号，例如 AWS 托管策略 `ViewOnlyAccess`。不要把 AWS 密钥、扫描结果、异常 dump 或包含账号信息的 JSON 文件提交到 GitHub。

## 常用参数

| 参数 | 说明 |
| --- | --- |
| `--profile default` | 使用指定 AWS profile |
| `--services ec2 s3` | 只扫描指定服务 |
| `--exclude iam` | 排除指定服务 |
| `--regions us-east-1` | 只扫描指定区域 |
| `--dry-run` | 只做本地 API 发现，不请求 AWS |
| `--no-gui` | 不打开 Tk 窗口，直接在终端运行 |
| `--list-svcs` | 列出 botocore 支持的服务 |
| `--list-operations` | 列出将要调用的 API |

## 项目结构

```text
aws_inventory.py              # CLI 入口
aws_inventory/                # 扫描、过滤、存储等核心逻辑
operation_blacklist.conf      # 默认跳过的 API 操作
gui/dist/index.html           # 本地结果查看页面
tests/                        # 基础测试
PROJECT_GUIDE.md              # 学习知识点和发布步骤
```

## 已完成的个人化改造

- 将核心 Python 代码迁移到 Python 3 写法。
- 用 botocore 标准凭据链替代旧的 `opinel` 凭据读取。
- 新增 `--no-gui`，方便在命令行和 CI 中运行。
- 增加 `pyproject.toml` 和更清晰的依赖说明。
- 重写 README，补充快速开始、安全提醒和项目结构。

## 后续优化方向

- 增加 CSV 导出。
- 给结果增加资源数量统计。
- 增加 GitHub Actions 自动测试。
- 将 GUI 更新为更现代的前端栈。
- 增加 Azure 或 GCP 的轻量扫描模块。
