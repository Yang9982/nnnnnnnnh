# git-auto-commit

## 项目简介
`git-auto-commit` 是一个自动化脚本工具，用于简化 Git 提交和推送的过程。该工具可以自动执行 `git add`、`git commit` 和 `git push` 操作，提交信息为当前的日期和时间。

## 功能
- 自动添加所有更改的文件到 Git 暂存区。
- 使用当前日期和时间作为提交信息。
- 将更改推送到远程仓库。

## 使用说明
1. 确保已安装 Git，并在项目目录中初始化 Git 仓库。
2. 将 `auto_commit.sh` 脚本放置在 `scripts` 目录中。
3. 给予脚本执行权限：
   ```bash
   chmod +x scripts/auto_commit.sh
   ```
4. 运行脚本以自动提交和推送更改：
   ```bash
   ./scripts/auto_commit.sh
   ```

## 注意事项
- 请确保在运行脚本之前，已正确配置 Git 用户信息和远程仓库。
- 脚本会将所有更改的文件添加到提交中，请谨慎使用。