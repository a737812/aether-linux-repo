# Aether Linux 官方软件源（aether-linux-repo）

这是 `aet` 的官方远程源：根目录直接就是仓库——`index.txt` + 包文件（`.axp` 安装包 / `.asp` 软件包）。

## 源地址

| 源 | URL |
|---|---|
| GitHub（主） | `https://raw.githubusercontent.com/a737812/aether-linux-repo/main` |
| Gitee（国内镜像） | `https://gitee.com/geeksy/aether-linux-repo/raw/master` |

Aether Linux 0.2.0 起，`/etc/aether/repo.conf` 默认已包含上面两行；`aet` 会自动下载并缓存各源索引，安装时按顺序查找，失败自动回退下一个源。

## 使用

```sh
aet update            # 刷新远程源索引
aet search            # 列出所有源里的包
aet install hello     # 按名字安装（自动下载 + sha256 校验）
aet install fib
aet install native-hello
aet install aether-welcome
```

也可以直接装 URL：
```sh
aet install https://raw.githubusercontent.com/a737812/aether-linux-repo/main/fib.axp
```

## index.txt 格式

每行：

```
name|kind|version|description|filename|sha256
```

- `name`：安装时使用的名字（`aet install <name>`）
- `kind`：`application`（.axp）或 `software`（.asp）
- `filename`：与本 `index.txt` 同目录的文件名
- `sha256`：文件 SHA-256，`aet` 下载后强制校验，不匹配拒绝安装

## 由谁发布

本仓库内容由 `aether-linux` 主仓库的 GitHub Actions 在每次发版时构建出的官方示例包同步而来；社区/极客包请到 [`aether-linux-community`](https://github.com/a737812/aether-linux-community) 提交 PR。
