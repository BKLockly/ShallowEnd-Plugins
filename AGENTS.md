# ShallowEnd-Plugins — 插件 Monorepo（开发规范）

市场所有插件的唯一仓库。插件用 Zig + Tokota 编译为 Node.js 原生 addon（`.node`），通过 N-API 加载，跨 Node 版本兼容；另有一类 **driver 类型插件**（esbuild CJS bundle，数据库驱动等，见下文专节）。市场索引 `registry.json` 在本仓根目录，由 CI 机器人维护。

本仓**完全独立于** ShallowEnd 主仓。主仓只通过 `plugin_marketplace_url` 配置指向本仓的 `registry.json`，其余零耦合。

> 面向用户的介绍文档是 `README.md`（英文）/ `README.zh-CN.md`（中文）；本文件是开发/Agent 工作规范。

## 目录结构

```
ShallowEnd-Plugins/
├── AGENTS.md                 ← 本文件（开发规范）
├── README.md / README.zh-CN.md
├── LICENSE                   ← MIT
├── THIRD_PARTY.md            ← 第三方组件与许可证声明
├── CHANGELOG.md              ← 仓库级/工具链变更记录
├── Justfile                  ← 仓库级任务入口（just test/build-all/check/...）
├── registry.json             ← 市场索引（CI 机器人自动维护，勿手改）
├── .github/workflows/
│   └── build.yml             ← 唯一的 CI，构建/发布/更新索引
├── scripts/
│   ├── scaffold.py           ← 插件脚手架
│   ├── check_consistency.py  ← 一致性检查（CI 门禁 + 本地 just check）
│   ├── update_registry.py    ← registry.json 更新脚本（CI 调用）
│   └── update_tokota.py      ← tokota 钉版升级（just update-tokota）
└── plugins/
    ├── docker_detect/
    ├── bof/
    ├── hello/
    ├── linux_exploit_suggester/
    ├── file_compress/
    ├── file_decompress/
    ├── sensitive_search/
    ├── load_elf/             ← 内存 ELF 加载执行（memfd 零落地）
    ├── reverse_shell/        ← 反弹 Shell（native 零依赖 + 解释器变体）
    ├── agentscan/            ← Zig 薄壳 + 内嵌 Go 静态二进制（上游 AgentScan，MIT）
    ├── mysql_driver/         ← driver 类型（旧值 js）：mysql2 esbuild CJS bundle（数据库驱动，dbDriverLoad 推送）
    ├── pg_driver/            ← driver 类型（旧值 js）：pg esbuild CJS bundle（数据库驱动，dbDriverLoad 推送）
    └── sqlite_driver/        ← driver 类型（旧值 js）：sql.js asm.js esbuild CJS bundle（数据库驱动，dbDriverLoad 推送）
```

## 平台矩阵（已拍板，2026-09-08）

| 平台 | 标识 | zig target | 状态 |
|------|------|------------|------|
| Linux x86_64 | `linux-x64` | `x86_64-linux-gnu` | 构建 |
| Linux ARM64 | `linux-arm64` | `aarch64-linux-gnu` | 构建 |
| Windows x64 | `win32-x64` | `x86_64-windows-gnu` | **不构建** |
| macOS (x64/arm64) | `darwin-*` | - | **不构建** |

决策理由：

- 主攻 Linux 目标；ARM Linux（云主机/容器）零成本保留
- Windows 无测试能力，产出即"未测试的二进制"；Node.js on Windows 靶子极少
- Darwin 目标等价于自己的 Mac，需要时本地 `zig build -Dtarget=<...>` 冒烟即可
- 客户端 `parsePlatform()` 对全平台已兼容；恢复某平台 = Makefile 加一行 + `parse_platform()` 正则已预留

**bof 说明**：曾用 musl libc 静态链接 bof-launcher，v0.3.0 起统一回 **gnu 目标**（musl 产物的 `DT_NEEDED "libc.so"` 无法在 glibc 靶机 dlopen，见坑点 5）；bof-launcher 纯静态 `.a` 与 libc 目标无关，gnu 链接无碍。

## driver 类型插件（2026-09-29 新增；2026-11-15 由 js 正名，背景见主仓 docs/analysis/nodejs-ecosystem-survey-2026-11-15.md §9.1）

数据库驱动类插件（`mysql_driver` / `pg_driver` / `sqlite_driver`）是 **driver 类型**（旧值 js）：esbuild 把 npm 包打成平台无关的 CJS bundle（`type: "driver"`，artifact 平台标识 `any`），由 ShallowEnd payload 的 `dbDriverLoad` 在目标机 Node 内存中加载（`new Function('module','exports','require')` 语义）。与 native 插件的差异：

- 无 Zig 工程（不建 `build.zig.zon`，tokota 钉版检查不适用）；依赖走 `package.json`（esbuild devDependency + 上游 npm 包 dependency，版本范围钉 minor）
- `Makefile build-all` = `npm install` + esbuild bundle 到 `dist/<name>.js`；`make test` 用 node 校验导出形状（mysql → `createConnection`，pg → `Client`）
- CI 同一条流水线：`build-all` → release 上传 `dist/*`（含 .js）→ `update_registry.py` 按后缀识别 `.js` 为 `any` 平台
- bundle 是第三方 npm 代码的再分发，必须在 `THIRD_PARTY.md` 登记上游与许可证

## 铁律

1. **目录名 = `plugin.json` 的 `name`**，snake_case。禁止 kebab-case 目录、禁止目录名与插件名不一致。
2. **`plugin.json` 的 `version` 是版本唯一事实源**。发布 = 改 version + push main，CI 自动打 tag / 建 release / 更新 registry。
3. **artifact 命名**：`<name>-linux-x64.node` / `<name>-linux-arm64.node`，`<name>` 即 plugin.json 的 name（snake_case）；driver 类型为 `<name>.js`（无平台后缀）。
4. **禁止**在插件目录内放：per-plugin CI、`update_registry.py` 副本、vendored 依赖拷贝。全仓只允许一份上游钉版声明（各 zon 的 url+hash）。
5. **tokota 通过 zig 包管理器声明**：每个 `build.zig.zon` 以 `.url`（上游 commit SHA 的不可变 tarball）+ `.hash`（内容校验）钉死版本，全插件必须钉同一 commit。升级流程：`zig fetch <tarball-or-url>` 取得新 hash → 脚本化 bump 全部 zon → 全量 `zig build test` 通过后才合入。
6. **禁止 vendored 依赖**：构建依赖一律走上游 URL + hash 锁定，不进仓库（单一事实源，杜绝快照漂移）；首次构建由 zig 自动拉取并物化到本地 `zig-pkg/`（已 gitignore）。
7. **每个插件必须能 `zig build test`**：单元测试写在 `src/test.zig`，不得 import tokota（单元测试不依赖 Node 运行时即可跑；CI 另有 Node 冒烟步真加载产物跑 `test.js`，见 CI 说明）。需要 Node 的集成验证放 `test.js`（本地手动 `node test.js`）。
8. **`registry.json` 由 CI 机器人维护，日常禁止手改**；手工改动会在下次发布时被覆盖或造成漂移。唯一例外是**「待发布」形态**：bump version 之后可把 registry 条目的 `version` 与 `release_url` 预先同步为新值再 push（check_consistency 对该形态只警告不拦截，其余字段 diff 跳过）；CI 发布时会用 plugin.json 整体回写。另一个例外是**「文案同步」**：允许手改 registry 条目的 `label` / `description` / `author` 三个展示字段，使其与 plugin.json 全等（纯文案对齐，不改 version、不触发发版）；`version` / `release_url` / `artifacts` 仍由 CI 独占。除此之外仍禁止手改。
9. **禁止提交构建产物**：`dist/`、`*.node`、`.zig-cache/`、`zig-out/`、`__pycache__/` 一律不入库（.gitignore 已覆盖）。
10. **禁止硬编码任何凭据/内网地址**：CI 认证只允许 `${{ github.token }}` 或官方 actions；文档中的示例 host 一律用 `example.com` 或 GitHub URL。
11. **第三方代码致谢与许可**：任何插件若 copy、改编或参考第三方仓库的代码/数据（含字典、知识库、PoC 源码、二进制引擎），必须满足：① 根 `README.md` / `README.zh-CN.md` 的显著致谢区列出上游（名称 + 仓库链接 + 许可证 + 用途），进仓第一眼可见；② `THIRD_PARTY.md` 登记条目（上游 URL、许可证、来源 commit、修改说明）；③ 插件目录内保留上游 LICENSE 原文；④ **无 LICENSE 的上游默认保留所有权利，禁止复制其代码/数据**，只允许独立实现或行为参考，并在 README 标注灵感来源；⑤ 许可证与仓库级 MIT 冲突时（如 GPL），该插件目录整体按其许可证对待并在 THIRD_PARTY.md 显著标注（先例：linux_exploit_suggester）。运行时上游源码快照 vendor 进插件目录是允许的（先例：bof-launcher、agentscan），但必须满足本条 ①②③；构建期依赖仍适用铁律 6（URL + hash 钉版）。
12. **展示字段语言与作者**：`plugin.json` / registry 条目的 `label` 用英文、`description` 用中文（方法级/参数级 label 不受此限，保持现状）；`author` 必须是 GitHub 用户主页 URL（`https://github.com/<owner>`，可带结尾斜杠），由 `scripts/check_consistency.py` 强制校验。

## 发布流程（全自动）

```
改 plugins/<name>/plugin.json 的 version
        │
        ▼ push main
CI: 遍历 plugins/*，比对 version 与已有 tag <name>-v<version>
        │
        ├─ tag 已存在 → 跳过（幂等，重复 push 安全）
        └─ tag 不存在 → make build-all（native 2 平台 / js 单 bundle）
                         → gh release create 建 tag + release + 上传 dist/ 全部产物（.node / .js）
                         → update_registry.py 合并条目进 registry.json
                         → git commit "ci: update registry ... [skip ci]" + push
```

- tag 格式：`<name>-v<version>`，如 `docker_detect-v3.1.0`
- 手动强制重编：GitHub Actions 界面 workflow_dispatch（但 version 没变则依然幂等跳过；要强制重发请改 version）
- `[skip ci]` 防止机器人提交再次触发 workflow
- 一致性门禁允许「待发布」形态：push 时 registry 版本落后 plugin.json 恰好一个新版本 → 只 WARN 放行（CI 发布后回写）；registry 版本超前或与 plugin.json 不一致的其他形态 → 仍 ERROR 拦截。因此正常流程**无需**再手改 registry 预登记版本。

## registry.json schema

```json
{
  "marketplace_version": 1,
  "updated_at": "2026-09-08T00:00:00Z",
  "plugins": [
    {
      "name": "docker_detect",
      "label": "Docker Detect",
      "description": "...",
      "version": "3.1.0",
      "author": "https://github.com/BKLockly",
      "risk_level": "low",
      "repo_url": "https://github.com/BKLockly/ShallowEnd-Plugins",
      "release_url": "https://github.com/BKLockly/ShallowEnd-Plugins/releases/tag/docker_detect-v3.1.0",
      "methods": [ ... 来自 plugin.json ... ],
      "artifacts": {
        "linux-x64":   { "filename": "...", "url": "...", "sha256": "...", "size": 123 },
        "linux-arm64": { "filename": "...", "url": "...", "sha256": "...", "size": 123 }
      }
    }
  ]
}
```

- artifact `url` 直指 GitHub Releases 下载地址；自托管 ShallowEnd 离线环境下可用本地 registry 覆盖 `plugin_marketplace_url`
- 客户端安装时按 `sha256` 校验；加载时按目标架构选 `artifacts` 中对应 key

## CI 说明

- Runner：GitHub hosted `ubuntu-latest`；Zig 0.16.0（`mlugg/setup-zig@v2`）、Go 1.25.x（`actions/setup-go@v5`，agentscan 内嵌引擎编译用）、Node.js 22（`actions/setup-node@v4`，冒烟用）
- 触发：push main（paths 限定 `plugins/**` / `shared/**` / `scripts/**` / `registry.json` / workflow）或手动 dispatch
- 质量门禁（任一失败即中止发布）：`zig fmt --check`（排除 bof-launcher 第三方源码）→ `scripts/check_consistency.py` → 全插件 `zig build test` → **Node 冒烟测试**（逐插件构建 linux-x64 产物并 `node test.js`，专防 napi 层内存 bug——见坑点 1）
- 认证：全部使用 `${{ github.token }}`（`permissions: contents: write`），无任何硬编码凭据
- 幂等性：以 tag 存在性为判据，任何原因的重复运行都安全

## 任务运行器（just）

仓库级工作流统一走根 `Justfile`（需安装 [just](https://github.com/casey/just)）：

| 命令 | 作用 |
|------|------|
| `just test [plugin...]` | 单元测试（默认全插件） |
| `just build-all` / `just build <plugin>` | 正式产物构建（CI 同款） |
| `just check` | `scripts/check_consistency.py` 一致性检查 |
| `just fmt` / `just fmt-check` | 格式化 / 检查（排除 bof-launcher） |
| `just pre-push` | 推送前全量自查（fmt-check + check + test） |
| `just new <name> [opts]` | 创建新插件（封装 scaffold.py） |
| `just update-tokota <tarball-or-url>` | 全仓 bump tokota 钉版 |
| `just node-test <plugin>` / `just clean` | 集成冒烟 / 清理 |

单插件目录内的 `Makefile` 仍然有效（build-all/test/node-test/clean），两者并存：Makefile 管单插件构建，just 管跨插件工作流。

## 新增插件

```bash
just new port_scan --label "端口扫描" --desc "TCP 端口扫描" --risk medium
cd plugins/port_scan
# 改 src/root.zig 实现逻辑，完善 plugin.json methods
# bump version → git push → CI 自动发布
```

## 本地开发

```bash
cd plugins/<name>
make build-all   # 2 平台产物 → dist/
make test        # zig build test（无 tokota 依赖）
make node-test   # node test.js（需宿主平台 .node，本地用 zig build 产出）
make clean
```

注意：本地（如 macOS）交叉编译的 Linux 产物仅作冒烟验证，**正式分发以 CI 产物为准**。

## plugin.json schema

```json
{
  "name": "plugin_name",          // 必须 = 目录名，snake_case
  "label": "Display Name",        // 英文
  "description": "描述",          // 中文
  "version": "0.1.0",             // 版本唯一事实源，semver
  "author": "https://github.com/BKLockly",  // GitHub 用户主页 URL
  "risk_level": "low",            // low | medium | high
  "type": "native",               // 可选，native（默认）| driver；driver 类型见专节
  "methods": [
    {
      "name": "method_name",      // 对应 src/root.zig 导出的 pub fn
      "label": "方法显示名",
      "description": "方法描述",
      "params": [
        {"name": "param", "type": "text|number|file|select|checkbox", "label": "参数名", "required": true}
      ]
    }
  ]
}
```

## 插件开发要点（Tokota）

入口 `src/root.zig`：

```zig
const std = @import("std");
const tokota = @import("tokota");

comptime {
    tokota.exportModule(@This());   // 导出模块
}

pub fn myMethod(call: tokota.Call) ![]const u8 {
    const args = try call.argsAs(.{tokota.Val});
    const params = args[0].object(call.env);   // 统一接收一个 JS 对象

    const num = try params.getT("key_num", f64);
    const flag = try params.getT("key_bool", bool);
    const opt = try params.getT("key_opt", ?f64) orelse 0;

    // 字符串参数不能用 getT(_, []const u8)（tokota 0.1.0 无法推断转换），
    // 必须取 Val 后用 stringAlloc 显式转换：
    var str: []const u8 = "default";
    if (params.get("key_str")) |val| {
        if (!try val.isNullOrUndefined(call.env)) {
            str = try val.stringAlloc(call.env, std.heap.c_allocator);
        }
    } else |_| {}

    return "result string";
}
```

- 所有方法统一接收**一个 JS 对象**（前端模板传 `module[method](params)`），按名取值
- 数字/布尔多用 `getT`；字符串必须 `Val.stringAlloc(env, allocator)` 显式转换
- 返回值是字符串，交给前端 `PluginLog.vue` 渲染

### 返回文本输出格式（前端契约，必须遵守）

输出字符串按 `\n` 分行，前端按以下规则渲染：

- 行匹配 `^\[(\w+)\]\s*(.*)$` → 有 LOG 级别前缀，左侧渲染 level badge：`[INFO]`、`[WARN]`、`[ERRO]`、`[DEBU]`
- 不匹配 → 纯文本行，无 badge，`white-space: pre-wrap` 保留前导空格

```
[INFO] Available information:          ← 标题行，带 [LEVEL]
    Kernel version: 6.10.14-linuxkit   ← 子内容：4 空格缩进，无 [LEVEL]
    Architecture: arm64

[WARN] [CVE-2022-2586] nft_object UAF  ← CVE 条目正文带 [LEVEL]
    Details: https://...               ← 属性行 4 空格缩进
    Exposure: less probable
```

规则：标题行始终带 `[LEVEL]`；详情/标签/统计用 4 空格缩进且不带前缀；空行用 `\n`（空字符串行）。

## 工程坑点备忘（2026-10 批量修复沉淀）

这些是实打实踩过/被测试逮住的坑，改相关代码前先过一遍：

1. **napi 层 `zig build test` 不执行**——只做语义分析（`generated_bin = null`），内存类 bug（双重释放、UAF）只有真加载 `.node` 才暴露（agentscan v0.2.0 双重释放就是 CI 盲区放行的）。`build.yml` 的 Node smoke 步专防此类；本地验证两件套：
   - `zig build test -Dtarget=x86_64-linux-gnu`——编译通过即达标，run 报 "unable to execute" 属 foreign binary 预期；
   - Docker 真跑：`docker run --rm --platform linux/amd64 -v $PWD/plugins:/w node:22-slim bash -c "cd /w/<plugin> && node test.js"`（Apple Silicon 必须显式 `--platform linux/amd64`，否则默认 arm64 变体，dlopen 假报 "No such file"）。
2. **`@memcpy` 拒绝别名参数**：`f.reader(io_, &buf)` 的 `buf` 是 reader 内部缓冲，绝不能同时当外部拷贝缓冲传出去（file_compress compressDir 长路径分支教训）。Debug 构建会 panic 逮住；**ReleaseSmall 静默产出坏数据**——所以本地排查要用 Debug 跑测试。
3. **AsyncWorker 任务所有权移交模式**：在 JS 线程创建、要传给 worker 线程的堆资源（如 cmd_args、COFF 字节），`prepare` 成功后所有权归 task、由 `task.deinit` 统一释放——**外层绝不能再挂 `defer`/`errdefer` free**（agentscan v0.2.0 的 runSub defer 提前释放 cmd_args = UAF + 双重释放）。失败路径在 `prepare(...) catch` 里手动释放。
4. **foreign install 缓存 + `mv` 陷阱**：`make build-all` 的 `mv` 把产物移走后，源码未变时再跑 `zig build` 会缓存命中且**不重建文件**（install 步认为早已交付）。本地复现需 `rm -rf .zig-cache`；CI 冒烟步因此**不得 `rm *.node`**（否则后续 release 的 `mv` 失败）。
5. **musl 目标的 .node 无法在 glibc 靶机加载**：产物 `DT_NEEDED "libc.so"`（loader 不找这个名），dlopen 直接失败（bof v0.2.0 线上 release 即此病）。插件产物统一 **gnu 目标**；第三方纯静态 `.a`（bof-launcher 等）与 libc 目标无关，gnu 链接无碍。
6. **行为改动必须 bump 版本**：CI 按 `<name>-v<version>` tag 判断是否发布，不 bump = 推送了也不出 release、registry 不更新。plugin.json / build.zig.zon / registry.json 三处同步（`check_consistency.py` 会拦后两处）。
7. **test.js 必须对齐真实导出**：历史上三份 test.js 陈旧到调不存在的导出（`isDocker()`/`mod.hello`/bof 里整份是 hello 的复制品），全靠 node 冒烟才暴露。新插件交付时 `node test.js` 必须真跑过。
8. **C 字符串 const 限定**：bof_launcher 的 `bofArgsAdd` 收 `[*c]u8`（可变指针）——经手 C API 的字符串一律持 `[]u8`，别用 `[]const u8` 再 `@constCast`。
9. **`std.Io.Writer/Reader` 别名类**：写测试时给 `f.writer(io_, &wbuf)` 喂 `wbuf` 自身当数据源同样触发 `@memcpy arguments alias` panic——数据缓冲与流内部缓冲永远分开声明。
10. **macOS 本地门禁对 Linux-only 分支是盲的**：源码里 `if (builtin.os.tag != .linux)` 这类 comptime 条件在 macOS 编译时整个跳过另一分支的语义分析——本地 `zig build test` 全绿 ≠ Linux 目标能编过（docker_detect v3.2.0 的非 pub 跨文件引用只在 CI 的 Linux runner 才炸，烧掉一个 CI run）。**native 插件改动推送前跑 `just verify-linux`**（Docker 内 Linux 原生 `zig build test`）；跨文件引用的类型/函数一律 `pub`。
11. **GH runner 镜像的加固包装器**：runner 把 /bin/sleep、/bin/echo 等换成 ~11.8MB 的加固二进制——校验「请求的 utility vs 实际执行名」，对 `/memfd:` 伪装执行直接拒绝（`Security violation ... does not match executable name` 秒退 95，专防 memfd 伪装这类技术）。**memfd/伪装执行类测试载荷用 /bin/sh**（实测未加固）；对系统二进制 `readFileAlloc` 别挂紧 limit（包装器体积远超常规 coreutils，曾致 StreamTooLong 假阴）。
12. **CI 失败止损纪律**：build.yml 一次 push 触发一次全插件串行 run——连续小步 push 修复 = 连环烧 CI（2026-11-15 一天烧了 5 个失败 run）。第一次失败后：先在本机/Docker 复现根因修净，同根问题合并一个提交再推；纯测试/文档改动不 bump version（不触发发版，但 paths 命中仍跑全量 run）；AGENTS.md/CHANGELOG/Justfile 不在 paths 内，改这些可安全推送零消耗。

## 已迁移插件版本基线

> 权威版本以 registry.json 为准（CI 发布后自动回写）；下表为快照。

| 插件 | version | 备注 |
|------|---------|------|
| bof | 0.3.1 | 静态链接 lib/ 下 bof-launcher（gnu 目标，v0.3.0 起弃 musl） |
| docker_detect | 3.1.0 | 原 plugin-docker-detect |
| file_compress | 0.3.1 | |
| file_decompress | 0.3.0 | 原 plugin-file-decompress |
| hello | 0.4.1 | scaffold 示例插件 |
| linux_exploit_suggester | 1.3.1 | CVE 知识库参考 The-Z-Labs 上游（GPL-3.0），Zig 匹配逻辑为原创，LICENSE/CHANGELOG 保留 |
| load_elf | 0.1.3 | memfd 零落地 + O_TMPFILE 降级层，超时按进程组收割 |
| reverse_shell | 0.1.0 | native socket 直连 + bash/python/nc 解释器变体，setsid 会话驻留 |
| sensitive_search | 0.14.3 | |
| agentscan | 0.2.2 | Zig 薄壳 + 内嵌 Go 静态二进制（上游 7anX/AgentScan，MIT，commit 2589c30），CI 需要 Go 工具链；v0.2.2 起 payload memfd 内存加载零落地 |
| mysql_driver | 1.0.0 | driver 类型 |
| pg_driver | 1.0.0 | driver 类型 |
| sqlite_driver | 1.0.1 | driver 类型，sql.js asm.js bundle |
