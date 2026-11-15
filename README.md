# Rolithax Schema 插件模板

点击 GitHub 的 Use this template 创建自己的插件仓库。根目录是可直接使用的 Paper YAML 面板，`examples/lua` 是使用受限 Lua 的最小示例。

安装 [SDK](https://github.com/WLudy1012/rolithax-console-sdk)，按 SDK README 配置同一 C++ 原生引擎的 `ROLITHAX_SCHEMA_CLI`。项目不需要 Gradle，也不复制解析器代码。

```sh
python path/to/rolithax_schema_sdk.py validate .
python path/to/rolithax_schema_sdk.py replay . fixtures/logs.txt fixtures/expected.json
python path/to/rolithax_schema_sdk.py pack . schema-plugin.zip
```

先修改 plugin.json 的 id、名称、说明与版本。rules.yaml 定义字段、日志匹配和固定命令；ui.xml 定义原生控件，不能注入 HTML/CSS 或任意脚本。日志样本是合成数据，不含服务器地址、令牌或真实玩家隐私。

Lua 示例：

```sh
python path/to/rolithax_schema_sdk.py validate examples/lua
python path/to/rolithax_schema_sdk.py replay examples/lua examples/lua/fixtures/logs.txt examples/lua/fixtures/expected.json
python path/to/rolithax_schema_sdk.py pack examples/lua lua-plugin.zip
```

## 加入 Git 插件源

参考 SDK 的 [源协议](https://github.com/WLudy1012/rolithax-console-sdk/blob/main/spec/repository.md)。在源仓库 README 中维护唯一的 `rolithax-schema-repository` JSON 围栏。

YAML 可使用 files 模式，列出 plugin.json/ui.xml/rules.yaml 的摘要和大小，由客户端从同一 commit 下载打包。Lua 必须先上传预构建 ZIP，再填写 package.url、sha256、size。ZIP 内包含 business.lua 源码，不要求用户在手机编译 Lua。

## 持续验证

CI 从独立 SDK 和 Launcher 仓库取得代码，用 CMake 构建原生引擎，再校验、回放并打包两个例子。可配置仓库变量：

| 变量 | 默认 |
| --- | --- |
| ROLITHAX_SDK_REPOSITORY | WLudy1012/rolithax-console-sdk |
| ROLITHAX_SDK_REF | main |
| ROLITHAX_RUNTIME_REPOSITORY | WLudy1012/RolithaxLauncher |
| ROLITHAX_RUNTIME_REF | dev |

发布前将两个 REF 固定为包含 Schema 2 的已发布 commit SHA。CI 产物只打包插件定义，fixtures、开发脚本和目录说明不会进入 ZIP。

命令只能由用户触发，经宿主按实例授权与确认后发送。插件升级不扩张授权，失败的热替换保留当前有效版本。请在自己的 README 写明日志语言、格式覆盖版本、真服实测范围与所需动作。
