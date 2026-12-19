# Rolithax Schema 插件模板

点击 GitHub 的 Use this template 创建自己的插件仓库。根目录与 `examples/lua` 保留 SDK 2 示例。新项目使用 `examples/sdk3-yaml` 或 `examples/sdk3-lua`，两者都有完整元数据、包内 PNG 图标、标签页和折叠说明。

安装 0.1.0 版 Rust 开发工具 [SDK](https://github.com/WLudy1012/rolithax-console-sdk)，按 SDK README 配置同一 C++ 原生引擎的 `ROLITHAX_SCHEMA_CLI`。项目不需要 Gradle，也不复制解析器代码。

也可直接使用工具包创建项目：

```sh
rolithax-schema-sdk init my-panel example.my-panel --engine lua
rolithax-schema-sdk check my-panel
rolithax-schema-sdk test my-panel
rolithax-schema-sdk pack my-panel my-panel.zip
rolithax-schema-sdk check my-panel.zip
```

```sh
rolithax-schema-sdk check .
rolithax-schema-sdk test .
rolithax-schema-sdk pack . schema-plugin.zip
```

先修改 plugin.json 的 id、名称、说明与版本。rules.yaml 定义字段、日志匹配和固定命令；ui.xml 定义原生控件，不能注入 HTML/CSS 或任意脚本。日志样本是合成数据，不含服务器地址、令牌或真实玩家隐私。

Lua 示例：

```sh
rolithax-schema-sdk check examples/lua
rolithax-schema-sdk test examples/lua
rolithax-schema-sdk pack examples/lua lua-plugin.zip
```

`fixtures/actions.json` 测试命令生成和授权边界。示例断言允许时生成 `list`，撤销授权后返回 `null`。更新工具后用 `rolithax-schema-sdk test-actions .` 单独执行，也可随 `test .` 一起运行。

## 加入 Git 插件源

参考 SDK 的 [源协议](https://github.com/WLudy1012/rolithax-console-sdk/blob/main/spec/repository.md)。在源仓库 README 中维护一个 `rolithax-schema-repository-v2` JSON 围栏。需要旧客户端兼容时可同时保留一个 V1 围栏。

SDK 3 使用 V2 围栏，仓库和插件都需要名称、说明、作者、主页和图标。YAML 可使用 `files`，列出三个定义文件及所有包内媒体的摘要和大小。Lua 先上传预构建 ZIP，再填写 `package.url`、`sha256`、`size`。ZIP 内包含 `business.lua` 源码。

## 持续验证

CI 从独立 SDK 和 Launcher 仓库取得代码，用 CMake 构建原生引擎，再校验、回放（含动作断言）并打包四个示例：SDK 2 的 YAML/Lua，以及 SDK 3 的 YAML/Lua。可配置仓库变量：

| 变量 | 默认 |
| --- | --- |
| ROLITHAX_SDK_REPOSITORY | WLudy1012/rolithax-console-sdk |
| ROLITHAX_SDK_REF | 工作流固定的 SDK 提交 |
| ROLITHAX_RUNTIME_REPOSITORY | WLudy1012/RolithaxLauncher |
| ROLITHAX_RUNTIME_REF | 工作流固定的 Launcher 提交 |

发布前将两个 REF 固定为支持 SDK 3 的 commit SHA。CI 校验 SDK 2 和 SDK 3 的 YAML、Lua 示例，产物包含声明的资产，不带日志样本、开发脚本和目录说明。

命令只能由用户触发，经宿主按实例授权与确认后发送。插件升级不扩张授权，失败的热替换保留当前有效版本。请在自己的 README 写明日志语言、格式覆盖版本、真服实测范围与所需动作。
