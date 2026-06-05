# 项目学习路线与发布步骤

## 你需要掌握的知识

1. Python 基础：函数、类、异常处理、文件读写、JSON 序列化、命令行参数。
2. Python 包结构：`__init__.py`、相对导入、依赖文件、虚拟环境。
3. AWS 基础：账号、IAM、Profile、Region、Service、只读权限。
4. botocore 基础：Session、Client、Paginator、服务模型、凭据链。
5. 云资产扫描思路：发现服务、筛选区域、调用 `List` / `Describe` API、保存结果。
6. Git 基础：clone、status、add、commit、remote、push。
7. GitHub 基础：创建仓库、设置 README、开源许可证、保护敏感信息。
8. 基础安全意识：不提交密钥、不扫描无授权账号、使用最小权限。

## 本项目的改造步骤

1. 在 GitHub 搜索轻量云资产扫描项目，优先选择许可证清晰、代码量不大的项目。
2. 选择 `nccgroup/aws-inventory`，因为它是 Apache-2.0，核心逻辑集中，适合初学者学习。
3. 克隆项目到本地并检查 README、入口脚本、依赖和测试。
4. 将 Python 2 代码迁移到 Python 3。
5. 删除旧依赖 `opinel`，改用 botocore 标准凭据链。
6. 增加 `--no-gui` 参数，让项目可以在纯终端环境运行。
7. 增加 `pyproject.toml`、更新 `.gitignore` 和 `requirements.txt`。
8. 重写 README，把它包装成个人项目并保留原项目来源和许可证说明。
9. 准备提交到自己的 GitHub 仓库。

## 发布到 GitHub 的步骤

先在 GitHub 网站创建一个空仓库，建议仓库名使用：

```text
cloud-asset-scanner-starter
```

然后在本地执行：

```powershell
git remote rename origin upstream
git remote add origin https://github.com/<你的用户名>/cloud-asset-scanner-starter.git
git add .
git commit -m "Modernize cloud asset scanner starter"
git branch -M main
git push -u origin main
```

如果你使用 GitHub CLI，也可以执行：

```powershell
gh repo create cloud-asset-scanner-starter --public --source . --remote origin --push
```

## 第一次演示建议

1. 先运行 `python aws_inventory.py --list-svcs`，证明项目能读取 AWS 服务模型。
2. 再运行 `python aws_inventory.py --services ec2 s3 --regions us-east-1 --dry-run --no-gui --list-operations`。
3. 如果你有 AWS 只读账号，再执行实际扫描。
4. 截图 README、命令行输出和 GUI 资产树，放到 GitHub 仓库说明或作品集中。
