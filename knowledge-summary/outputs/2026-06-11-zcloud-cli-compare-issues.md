# zcloud-cli compare 命令开发问题复盘 | 2026-06-11

## [AGENT] 训练数据块

```yaml
id: 2026-06-11-zcloud-cli-compare
date: 2026-06-11
project: ZCloud-Client
tags: [CLI, PowerShell, C++, 点云, 椭圆拟合, 中线对比, 偏移处理, stderr重定向]
category: process

issues:
  - id: stderr-contamination
    category: process
    cause: |
      PowerShell 的 `>` 操作符将 stdout 和 stderr 同时写入同一个文件。
      zcloud-cli 的日志通过 std::cerr 输出（中文数据库日志、进度信息），
      数据通过 std::cout 输出（JSON），使用 `> file.json` 时两者混合。
    root_why: |
      PowerShell 默认重定向不区分 stdout/stderr。CLI 设计上将诊断输出
      和数据输出分别写到了 cerr/cout，但调用方用了错误的重定向方式。
    solution: |
      使用 Start-Process 的 -RedirectStandardOutput 和 -RedirectStandardError
      参数分别捕获两个流：
      Start-Process -FilePath ".\zcloud-cli.exe" -ArgumentList '...' `
        -NoNewWindow -Wait `
        -RedirectStandardOutput "result.json" `
        -RedirectStandardError "stderr.log"
    effect: |
      生成的 JSON 文件开头直接是 `{`，可以被 Python json.load() 直接解析。
      此前文件前几十行是乱码中文日志。

  - id: design-offset-all-zero
    category: config
    cause: |
      compare 命令输出的 design_o 和 design_h 始终为 0.0，导致 O 偏差达到 100+mm，
      与 GUI 结果（~29mm）严重不符。
      直接原因是 APP_SECTION_DEVIATION_TYPE 默认值为 0（断面模板不处理偏移），
      导致代码跳过 report_section_offset_1() 调用，始终返回 [0, 0]。
    root_why: |
      CLI 模式下没有 GUI Settings 文件，所有 ZC_Env 配置使用代码默认值。
      而 GUI 中"调坡调线"相关配置（APP_POINTCLOUD_DEVIATION_TYPE 和
      APP_SECTION_DEVIATION_TYPE）可能被用户改为非默认值。
      CLI 缺少机制让用户控制这两个配置。
    solution: |
      为 compare 和 analyze 命令新增 --offset 命令行标志。
      当 --offset 设置时，在代码中直接修改 zCFG 的默认值：
        ZC_Env->zCFG["APP_POINTCLOUD_DEVIATION_TYPE"][1] = 1;  // 点云不处理偏移
        ZC_Env->zCFG["APP_SECTION_DEVIATION_TYPE"][1] = 1;      // 模板处理偏移
      修改文件：libs/zC_interfaceAPI/src/zC_cli_main.cpp
      - 参数声明区（~1390行）: 新增 bool analyzeOffset/compareOffset 和 add_flag
      - analyze handler（~2372行）: 新增配置覆盖
      - compare handler（~2740行）: 新增配置覆盖
    effect: |
      加 --offset 后 design_o 从 0.0000 变为 -0.1768，design_h 从 0.0000 变为 -0.0560。
      O 偏差从 -134.96mm 降至 41.80mm，H 偏差从 -37.69mm 降至 18.30mm。
      距离从 140.12mm 降至 45.63mm（断面 1109.341）。
      50 个成功断面的偏差均在合理范围（1-50mm）。

  - id: dll-locked-on-deploy
    category: process
    cause: |
      Copy-Item 覆盖 zcloud-cli.exe 时报 "The process cannot access the file
      because it is being used by another process"。
    root_why: |
      上一次运行的进程尚未完全释放文件句柄。
    solution: |
      先将旧文件重命名为 .old，再复制新文件：
      Move-Item "zcloud-cli.exe" "zcloud-cli.exe.old" -Force
      Copy-Item "build\...\zcloud-cli.exe" "zcloud-cli.exe" -Force
    effect: |
      部署成功，无需手动杀进程。

  - id: section-fit-failure
    category: config
    cause: |
      7 个断面（1101.841~1107.841, 1124.841, 1127.841）椭圆拟合失败，
      EllipseFitting::ellipse_fit() 返回非 11 元素数组。
    root_why: |
      这些断面的点云形状不规则，拟合的椭圆短轴偏离标准半径 2.7m
      超过 APP_RANDIAL_ERROR（0.1m）容差限制。这是椭圆拟合算法内置的
      质量过滤机制，不是 bug。GUI 中同样会失败。
    solution: |
      无需修复 — 正常行为。失败断面输出 elliptical_fitting_type="2",
      status="fit_failed"，所有拟合字段为 null。
    effect: |
      50/57 断面成功，7 个失败与 GUI 一致。
```

---

<!-- 以下为人类阅读区块 -->

## [HUMAN] 👤 人类阅读区

### 📌 问题 1：JSON 文件混入乱码日志

**表现**：运行 `.\zcloud-cli.exe compare ... > result.json` 后，用 Python `json.load()` 读取报 `JSONDecodeError`。查看文件发现开头是中文数据库日志和 PowerShell 错误信息，JSON 数据在后面。

**根因**：PowerShell 的 `>` 重定向会把 stdout 和 stderr 合并。CLI 程序的日志走 `std::cerr`，JSON 输出走 `std::cout`，两者混合进了同一个文件。

**解决**：改用 `Start-Process -RedirectStandardOutput -RedirectStandardError` 分离两个输出流。

**效果**：生成的 JSON 文件纯净可解析。

---

### 📌 问题 2：设计偏移全为 0，偏差数据偏大

**表现**：所有断面的 `design_o` 和 `design_h` 都是 0.0，O 偏差 100+mm，与 GUI 报告的 ~29mm 差距巨大。

**根因**：`APP_SECTION_DEVIATION_TYPE` 配置默认值是 0（断面模板不处理偏移），而 GUI 中用户可能设置为了 1。CLI 环境没有 GUI 的 settings 文件，一直用默认值，导致设计偏移计算被跳过。

**解决**：新增 `--offset` CLI 标志，相当于 GUI 中"调坡调线&中线对比处理偏移方式(点云)=不处理"+"调坡调线处理偏移方式(模板)=处理"。修改了 `zC_cli_main.cpp` 的 analyze 和 compare 两个命令。

**效果**：

| 指标 | 无 --offset | 有 --offset |
|------|------------|------------|
| design_o | 0.0000 | -0.1768 |
| design_h | 0.0000 | -0.0560 |
| O 偏差 | -134.96 mm | 41.80 mm |
| H 偏差 | -37.69 mm | 18.30 mm |
| 距离 | 140.12 mm | 45.63 mm |

---

### 📌 问题 3：编译后 exe 无法覆盖部署

**表现**：`Copy-Item` 报"文件被其他进程占用"。

**根因**：上一轮运行进程还没释放文件句柄。

**解决**：先 `Move-Item` 改名再 `Copy-Item`。

---

### 📌 问题 4：部分断面拟合失败

**表现**：57 个断面中 7 个状态为 `fit_failed`，集中在线路起点附近和两个中间位置。

**根因**：这些位置的点云形状不规则，拟合椭圆偏差超过 0.1m 容差。属于正常现象，不是代码问题。

**结论**：无需修复，与 GUI 行为一致。
