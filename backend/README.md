# FastAPI 项目 - 后端

## 环境要求

* [Docker](https://www.docker.com/)。
* [uv](https://docs.astral.sh/uv/) 用于 Python 包和环境管理。

## Docker Compose

按照 [../development.md](../development.md) 中的指南使用 Docker Compose 启动本地开发环境。

## 通用工作流程

默认情况下，依赖项使用 [uv](https://docs.astral.sh/uv/) 管理，请前往该网站安装。

从 `./backend/` 目录，你可以使用以下命令安装所有依赖项：

```console
$ uv sync
```

然后你可以使用以下命令激活虚拟环境：

```console
$ source .venv/bin/activate
```

确保你的编辑器使用正确的 Python 虚拟环境，解释器位于 `backend/.venv/bin/python`。

在 `./backend/app/models.py` 中修改或添加数据和 SQL 表的 SQLModel 模型，在 `./backend/app/api/` 中添加 API 端点，在 `./backend/app/crud.py` 中添加 CRUD（创建、读取、更新、删除）工具函数。

## VS Code

已配置好通过 VS Code 调试器运行后端的设置，你可以使用断点、暂停和探索变量等功能。

设置也已配置好，你可以通过 VS Code Python 测试选项卡运行测试。

## Docker Compose Override

在开发期间，你可以在 `docker-compose.override.yml` 文件中更改仅影响本地开发环境的 Docker Compose 设置。

对该文件的更改仅影响本地开发环境，不影响生产环境。因此，你可以添加有助于开发工作流程的"临时"更改。

例如，后端代码目录在 Docker 容器中同步，将你实时更改的代码复制到容器内的目录。这使你可以立即测试更改，而无需再次构建 Docker 镜像。这仅应在开发期间进行，对于生产环境，你应该使用最新版本的后端代码构建 Docker 镜像。但在开发期间，这可以让你快速迭代。

还有一个命令覆盖，运行 `fastapi run --reload` 而不是默认的 `fastapi run`。它启动单个服务器进程（而不是生产环境中的多个进程），并在代码更改时重新加载进程。请注意，如果你有语法错误并保存 Python 文件，它将中断并退出，容器将停止。之后，你可以通过修复错误并再次运行来重启容器：

```console
$ docker compose watch
```

还有一个被注释掉的 `command` 覆盖，你可以取消注释并注释掉默认的。它使后端容器运行一个"什么都不做"的进程，但保持容器活动。这允许你进入正在运行的容器并在其中执行命令，例如 Python 解释器来测试已安装的依赖项，或启动检测到更改时重新加载的开发服务器。

要使用 `bash` 会话进入容器，你可以启动堆栈：

```console
$ docker compose watch
```

然后在另一个终端中，`exec` 进入正在运行的容器：

```console
$ docker compose exec backend bash
```

你应该看到类似这样的输出：

```console
root@7f2607af31c3:/app#
```

这意味着你在容器内的 `bash` 会话中，作为 `root` 用户，在 `/app` 目录下，这个目录内有另一个名为 "app" 的目录，那是你的代码在容器内的位置：`/app/app`。

在那里你可以使用 `fastapi run --reload` 命令运行调试实时重载服务器。

```console
$ fastapi run --reload app/main.py
```

...看起来像这样：

```console
root@7f2607af31c3:/app# fastapi run --reload app/main.py
```

然后按回车。这将运行实时重载服务器，在检测到代码更改时自动重新加载。

然而，如果它没有检测到更改而是语法错误，它将只是停止并显示错误。但由于容器仍然活动且你在 Bash 会话中，你可以在修复错误后快速重启它，运行相同的命令（"向上箭头"和"回车"）。

...这个细节使得让容器保持活动但什么都不做，然后在 Bash 会话中让它运行实时重载服务器变得有用。

## 后端测试

要测试后端，运行：

```console
$ bash ./scripts/test.sh
```

测试使用 Pytest 运行，在 `./backend/tests/` 中修改和添加测试。

如果你使用 GitHub Actions，测试将自动运行。

### 在运行中的堆栈上测试

如果你的堆栈已经运行，你只想运行测试，可以使用：

```bash
docker compose exec backend bash scripts/tests-start.sh
```

那个 `/app/scripts/tests-start.sh` 脚本只是在确保堆栈的其余部分正在运行后调用 `pytest`。如果你需要向 `pytest` 传递额外参数，你可以将它们传递给该命令，它们将被转发。

例如，在第一个错误时停止：

```bash
docker compose exec backend bash scripts/tests-start.sh -x
```

### 测试覆盖率

运行测试时，会生成一个 `htmlcov/index.html` 文件，你可以在浏览器中打开它查看测试覆盖率。

## 数据库迁移

由于在本地开发期间你的 app 目录作为卷挂载在容器内，你也可以在容器内使用 `alembic` 命令运行迁移，迁移代码将在你的 app 目录中（而不是仅在容器内）。所以你可以将它添加到你的 git 仓库。

确保每次更改模型时都创建模型的"修订版"并使用该修订版"升级"你的数据库。因为这是更新数据库中表的方式。否则，你的应用程序将出现错误。

* 在后端容器中启动交互式会话：

```console
$ docker compose exec backend bash
```

* Alembic 已配置为从 `./backend/app/models.py` 导入你的 SQLModel 模型。

* 更改模型后（例如，添加列），在容器内创建修订版，例如：

```console
$ alembic revision --autogenerate -m "Add column last_name to User model"
```

* 将 alembic 目录中生成的文件提交到 git 仓库。

* 创建修订版后，在数据库中运行迁移（这是实际更改数据库的操作）：

```console
$ alembic upgrade head
```

如果你根本不想使用迁移，取消注释 `./backend/app/core/db.py` 文件中以下内容结尾的行：

```python
SQLModel.metadata.create_all(engine)
```

并注释 `scripts/prestart.sh` 文件中包含以下内容的行：

```console
$ alembic upgrade head
```

如果你不想从默认模型开始，想要从头开始删除/修改它们，而没有任何先前的修订版，你可以删除 `./backend/app/alembic/versions/` 下的修订文件（`.py` Python 文件）。然后按照上述描述创建第一个迁移。

## 邮件模板

邮件模板位于 `./backend/app/email-templates/`。这里有两个目录：`build` 和 `src`。`src` 目录包含用于构建最终邮件模板的源文件。`build` 目录包含应用程序使用的最终邮件模板。

在继续之前，确保你在 VS Code 中安装了 [MJML 扩展](https://marketplace.visualstudio.com/items?itemName=attilabuti.vscode-mjml)。

安装 MJML 扩展后，你可以在 `src` 目录中创建新的邮件模板。创建新邮件模板后，在编辑器中打开 `.mjml` 文件，使用 `Ctrl+Shift+P` 打开命令面板并搜索 `MJML: Export to HTML`。这将把 `.mjml` 文件转换为 `.html` 文件，现在你可以将其保存到 build 目录。
