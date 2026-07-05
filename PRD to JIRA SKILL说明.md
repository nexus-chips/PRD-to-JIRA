# PRD to JIRA SKILL说明



# **prd\-to\-jira Skill —— PRD 表格要求说明**

> 本文档面向要使用 `prd-to-jira` Skill 的同事,说明 PRD Excel 表格需要满足的结构和字段填写规则。满足这些要求后,Skill 能自动把 PRD 条目转成 JIRA Task 并链接到对应 Story。
> 
> 



## **PRD 表格整体结构**

### **文件格式**

[X7C Platform PRD\-\-\-BSP\&Middleware\-V0\.1](https://horizonrobotics.feishu.cn/wiki/R3ZBwSBkAijTWwkAHOTce8XcnAh?sheet=2atkoO)官方PRD表格，下载为Excel 文件\(`.xlsx`\)。

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=MmFiNTgyMGY0ZTFmZDlhNjJkYTdmMzBmZGJlNGRjMDVfZWJiZGQ4NjJmODQwMWY2MTZlMThhMzllZmQwNmNjZDdfSUQ6NzY1NzM5MTE2ODU1NzgyOTA1Ml8xNzgzMjQ3MDAwOjE3ODMzMzM0MDBfVjM)



### **Sheet 命名规则**

每个子系统一个 sheet,sheet 名格式:

```Plain Text
S{子系统号} {子系统名}（{负责人}）
```

例如:`S01 Boot&Update（景涛）`



\- **\*\*括号 \`（\.\.\.）\` 中的内容会被自动去除\*\***,剩下的 \`S01 Boot\&Update\` 用作 JIRA 的 **Component/s**。

\- 因此括号外的部分\(\`S01 Boot\&Update\`\)**必须已存在于 JIRA 项目的 Component 列表中**,否则会报错。



### **表头行\(第 3 行\)**

每个 sheet 的第 3 行\(row 3\)是表头,列定义如下:

|列|字段|映射到 JIRA|
|---|---|---|
|B \(Col\[1\]\)|需求ID|Summary 的一部分|
|C \(Col\[2\]\)|需求标题|Summary 的一部分|
|D \(Col\[3\]\)|需求内容|Description|
|E \(Col\[4\]\)|规格性能|\(不写入\)|
|F \(Col\[5\]\)|状态|\(Accept 才创建,Reject/Open跳过\)|
|G \(Col\[6\]\)|优先级|JIRA Priority\(P0→High, P1→Medium, P2→Low\)|
|H \(Col\[7\]\)|备注|\(不写入\)|
|I \(Col\[8\]\)|对比X7A增删改查理由|\(不写入\)|
|J \(Col\[9\]\)|owner|Assignee|
|K \(Col\[10\]\)|市场需求|\(不写入\)|
|L \(Col\[11\]\)|jira链接|\(不写入\)|
|M \(Col\[12\]\)|jira链接|\(不写入\)|
|N \(Col\[13\]\)|PlanStart|PlanStart|
|O \(Col\[14\]\)|PlanEnd|PlanEnd|
|P \(Col\[15\]\)|验证平台|验证平台\(多选\)|
|Q \(Col\[16\]\)|测试覆盖|测试覆盖\(**单选**\)|
|R \(Col\[17\]\)|验证方法|验证方法\(文本\)|
|S \(Col\[18\]\)|SOC Type|SOC Type\(多选\)|



### **Element 行\(子系统内的模块分组\)**

表头之下,每个 Element 占一行,以 `E` \+ 数字开头:

```Plain Text
E01 BL2 启动
```

- 该行以下、直到下一个 Element 行的所有 PRD 条目,都归属这个 Element。

- Element 名\(如 `BL2 启动`\)会用于 JIRA Summary 格式:`【S01E01 BL2启动】{需求标题}`。

### **PRD 行**

需求 ID 格式:

```Plain Text
PRD-SYSSW-S{子系统号}-E{Element号}-{序号}
```

例如:`PRD-SYSSW-S01-E01-02`

---

## **字段填写要求**

### **必填字段\(为空会报错,需补全后重跑\)**

|字段|列|说明|
|---|---|---|
|需求标题|C|JIRA Summary 的一部分|
|需求内容|D|JIRA Description|
|状态|F|必须为 `Accept`\(见下方规则\)|
|优先级|G|P0/P1/P2\(见下方规则\)|
|owner|J|JIRA Assignee,必须是 JIRA 中已存在的用户名|
|PlanStart|N|日期|
|PlanEnd|O|日期|
|验证平台|P|多选,逗号分隔|
|测试覆盖|Q|**单选**,只能填一个值|
|验证方法|R|文本，**现在不做要求，可以先填个‘后面补充’过检查**|
|SOC Type|S|单选，可以固定为X7C|

### **特殊规则\(容易出错,务必注意\)**

1. **状态字段\(F\)**

- **只有 ****`Accept`****状态的条目才会创建 JIRA**。

- `Reject `和` Open`的条目都会被**自动跳过**,不创建 JIRA。

- 在自动扫描\(按 owner\)时同样只挑 `Accept` 的条目。



2. **优先级字段\(G\)—— JIRA Priority 映射**

PRD 的 P0/P1/P2 映射到 JIRA 的 Priority 字段:

|PRD 优先级|JIRA Priority|
|---|---|
|P0|High|
|P1|Medium|
|P2|Low|

如果 PRD 优先级不是 `P0`/`P1`/`P2` 中的某一个,会报错提醒用户更正表格。



3. **测试覆盖\(Q\)—— JIRA 单选字段**

只能填以下**两个值之一**,不能同时选两个:

|值|
|---|
|研发自测|
|QA覆盖|



❌ 错误写法:`研发自测,QA覆盖`\(JIRA 不支持单选字段填多个值,会报错\)

✅ 正确写法:`研发自测` 或 `QA覆盖`



4. **验证平台\(P\)—— JIRA 多选字段**

多个值用**英文逗号**分隔,每个值必须与 JIRA 可选值精确匹配:



可选值:`8861`、`FPGA`、`X5/S100/S600`、`X7C EVB`、`X7A EVB`



✅ 示例:`8861,FPGA,X7C EVB`



5. **SOC Type\(S\)—— JIRA 多选字段**

可选值:`J6E/M`、`J6P/H`、`J6B`、`X5`、`S100/S100P`、`S600/S300`、`X7C`、`X7A`



✅ 示例:`X7C`



6. **owner\(J\)**

必须是 JIRA 中**已存在的用户名**\(如 \`zhiwei01\.li\`\)。Skill 会在创建前调用 JIRA User API 验证,不存在则报错,需更正表格。



7. **日期\(N、O\)**

填日期值,格式 `YYYY-MM-DD`,例如 `2026-07-01`。



### 参考示例

总的来看[X7C Platform PRD\-\-\-BSP\&Middleware\-V0\.1](https://horizonrobotics.feishu.cn/wiki/R3ZBwSBkAijTWwkAHOTce8XcnAh?sheet=2atkoO)中其他形式已经满足要求，大家只需要修改owner的格式，添加PlanStart/PlanEnd/验证平台/测试覆盖/验证方法/SOC Type等字段

可以参考PRD PRD\-SYSSW\-S01\-E01\-01的示例

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NTBiMGM0MWVmOWY4YjkwYWNmMTY4YWJmYTY1NzIwNjhfMTliMTdmNjAwODhlZjJiMTMyYjkzYTk5NWE4NjJhMzJfSUQ6NzY1NzM5NzMwOTQyMDUwNjA3MV8xNzgzMjQ3MDAwOjE3ODMzMzM0MDBfVjM)

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ODUxODZhNzE2YzBhMTllZTg5YTBjMDE5MWRhYTEyYjhfYThiMTk0ZTVjMWI3ZTJlZDM0NTJjMWU5ODg1M2QyYTVfSUQ6NzY1NzM5NzMwOTEyMjU3OTY5Nl8xNzgzMjQ3MDAwOjE3ODMzMzM0MDBfVjM)

---

## **JIRA 侧前置条件**

使用本 Skill 前,JIRA 项目中需要具备以下内容:

1. **对应 Element 的 Story JIRA 已存在**

每个 Element 需有一个 Story 作为父级,例如:

- E01 → X7C\-1

- E02 → X7C\-9

- E03 → 对应的 Story

- E04 → 对应的 Story

    Skill 会按 Summary 中包含 `E{号}` 来搜索对应 Story,创建 Task 后用 `is subtask of` 关系链接。

2. **一个示例 JIRA 作为字段映射参考**

例如 X7C\-145。Skill 会拉取它的字段填法\(各 customfield 的 ID 和取值方式\)作为模板。

3. **Component 已在 JIRA 项目中创建**

Sheet 名去掉括号后的部分\(如 `S01 Boot&Update`\)必须是 JIRA 项目中已存在的 Component。

---

## **Skill 执行流程\(供参考\)**

1. 解析 PRD 表格\(指定 PRD ID,或按 owner 自动扫描\)

2. 获取 JIRA 字段元数据\(从示例 JIRA \+ editmeta\)

3. 验证 PRD 字段\(状态必须 Accept、优先级 P0/P1/P2 映射、必填、单选/多选匹配、owner 存在性、Component 匹配\)—— 有问题会汇总报错,需修正后重跑

4. 拉取 X7C 项目所有 JIRA 做**去重检查**\(Summary 重复会停下等你确认\)

5. 展示**待创建 JIRA 预览表**,等你确认。

**请务必确认将要创建的JIRA字段是否正确，JIRA一旦创建无法删除，只能修改**

**请务必确认将要创建的JIRA字段是否正确，JIRA一旦创建无法删除，只能修改**

**请务必确认将要创建的JIRA字段是否正确，JIRA一旦创建无法删除，只能修改**

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=ODgzOGZiNjMxY2NjZDcwOWZjNGZlNDY5ZDkzZDgxMDNfNDAyNGFhNzdkMjBjNzJlMTQ4NTMxZmJmZmE4ZmMwM2ZfSUQ6NzY1NzM5MzA2MzQxMjkyNzQ3Nl8xNzgzMjQ3MDAwOjE3ODMzMzM0MDBfVjM)

6. 你确认后才真正调用 JIRA API 创建 Task

7. 创建 issuelink 链接到对应 Story

8. 输出创建结果

**关键安全点**:创建前有去重 \+ 预览 \+ 人工确认三道关,不会盲目创建重复 JIRA。

---

## **使用方式**

以下是SKILL文件：

\[prd\-to\-jira\.tar\.gz\]

```Markdown
---
name: prd-to-jira
description: PRD表格自动创建JIRA Task - 根据PRD Excel表格中的需求条目，自动验证字段、创建JIRA Task并链接到对应Story
user-invocable: true
---

**# PRD 自动创建 JIRA Task**

**## 概述**

根据 X7C PRD Excel 表格中的需求条目，自动验证字段映射、创建 JIRA Task 并设置 issuelink 链接到对应 Story。

**## 触发条件**

- "根据 PRD 创建 JIRA"
- "把 PRD 转成 JIRA"
- "创建 PRD 对应的 JIRA Task"
- 提供 PRD 表格路径和要创建的 PRD ID 列表

**## 用户需要提供的输入**

1. ****JIRA 账号****：用户名（如 `jingtao.sun`）
2. ****JIRA API Token****：密码/Token
3. ****PRD 表格路径****：Excel 文件路径（如 `zzz_jira_notify/X7C Platform PRD---BSP&Middleware-V100.xlsx`）
4. ****要创建的 PRD ID 列表****（可选）：如 `PRD-SYSSW-S01-E01-02, PRD-SYSSW-S01-E02-01`

****如果未提供 PRD ID 列表****，则自动扫描 PRD 所有 sheet，以 JIRA 账号作为 owner 搜索，找出该用户负责的所有 PRD 条目，自动创建对应的 JIRA。

**## 前置条件**

- JIRA 中已存在对应 Element 的 Story JIRA（如 X7C-1 对应 E01，X7C-9 对应 E02）
- 已有一个示例 JIRA 作为字段映射参考（如 X7C-145）

---

**# 执行步骤**

**## Step 1: 解析 PRD 表格结构**

**### 1.1 读取 Excel 文件**

使用 `openpyxl` 读取 PRD Excel 文件，列出所有 sheet 名称。

**### 1.2 理解表格结构**

PRD 表格的列结构如下（以 row 3 为表头）：

| Col | 字段名 | 说明 |
|-----|--------|------|
| 0 | 需求ID | `PRD-SYSSW-S{子系统}-E{Element}-{序号}` |
| 1 | 需求标题 | 用于 JIRA Summary |
| 2 | 需求内容 | 用于 JIRA Description |
| 3 | 规格性能 | |
| 4 | 状态 | Accept/Reject/Open |
| 5 | 优先级 | P0/P1/P2 → 映射 JIRA High/Medium/Low |
| 6 | 备注 | |
| 7 | 对比X7A | |
| 8 | owner | 用于 JIRA Assignee |
| 9 | 市场需求 | |
| 10 | jira链接 | |
| 11 | jira链接 | |
| 12 | PlanStart | 用于 JIRA PlanStart |
| 13 | PlanEnd | 用于 JIRA PlanEnd |
| 14 | 验证平台 | 用于 JIRA 验证平台(cf 17709) |
| 15 | 测试覆盖 | 用于 JIRA 测试覆盖(cf 17704) |
| 16 | 验证方法 | 用于 JIRA 验证方法(cf 17705) |
| 17 | SOC Type | 用于 JIRA SOC Type(cf 16124) |

**### 1.3 识别 Element 行**

表格中以 `E+数字` 开头的行为 Element 分隔行（如 `E01 BL2 启动`），该行以下的 PRD 都属于该 Element。

**### 1.4 提取 Sheet 子系统信息**

Sheet 名格式为 `S{子系统号} {子系统名}（{负责人}）`，去掉括号中内容即为 Component 名。

**### 1.5 自动按 owner 搜索 PRD（当未指定 PRD ID 列表时）**

如果用户只提供了 JIRA 账号和 PRD 表格路径，没有指定具体的 PRD ID，则****自动扫描所有 sheet****，找出 owner 列匹配该账号的所有 PRD 条目。

****扫描逻辑****：

```python
import openpyxl

def find_prd_by_owner(prd_path, owner_name):
    """扫描所有 sheet，找出 owner 匹配的所有 PRD 条目"""
    wb = openpyxl.load_workbook(prd_path)
    results = []  # [(sheet_name, row_idx, element_name, element_id, prd_data)]

    for sheet_name in wb.sheetnames:
        ws = wb[sheet_name]
        current_element = None  # 当前所在的 Element 行

        for row_idx in range(1, ws.max_row + 1):
            row = list(ws.iter_rows(min_row=row_idx, max_row=row_idx, values_only=True))[0]

            # 检查是否是 Element 行（Col[1] 以 E+数字 开头）
            col1 = str(row[1]) if row[1] else ""
            if col1.startswith("E") and col1[1:].split(" ")[0].isdigit():
                current_element = col1  # 记录当前 Element 名，如 "E01 BL2 启动"
                continue

            # 检查是否是 PRD 行（Col[1] 以 PRD- 开头）
            if col1.startswith("PRD-"):
                # 检查 owner 列（Col[9]）
                owner = str(row[9]) if row[9] else ""
                # 检查状态列（Col[5]），只创建 Accept 的条目
                status = str(row[5]) if row[5] else ""

                if owner.strip() == owner_name and status == "Accept":
                    results.append({
                        "sheet_name": sheet_name,
                        "row_idx": row_idx,
                        "element_name": current_element,
                        "prd_id": col1,
                        "prd_data": row
                    })

    return results
```

****重要规则****：
- 只匹配 owner 精确等于 JIRA 账号的行
- ****只创建状态为 `Accept` 的条目****，`Reject` 和 `Open` 都会被跳过
- 记录每个 PRD 归属的 Element（用于后续 Summary 格式和 Story 链接）
- 扫描完成后，列表展示所有匹配的 PRD，****让用户确认后再创建****

**## Step 2: 获取 JIRA 字段元数据**

**### 2.1 拉取示例 JIRA**

从已有的示例 JIRA（如 X7C-145）获取字段映射规则，了解各字段的填写方式。

关键 API 调用：
```bash
curl -s -u "user:token" "https://jira.hobot.cc:8443/rest/api/2/issue/{EXAMPLE_KEY}"
```

从示例中识别以下字段映射：
- `summary` 格式：`【{PRD ID}】{需求标题}`
- `description`：PRD 需求内容（纯文本）
- `components`：`[{id}]` 单选
- `customfield_17709`：验证平台（多选）
- `customfield_17704`：测试覆盖（****单选****）
- `customfield_17705`：验证方法（文本）
- `customfield_16124`：SOC Type（多选）
- `customfield_11307`：PlanStart（日期）
- `customfield_11300`：PlanEnd（日期）
- `priority`：PRD P0→JIRA High(id=2), P1→Medium(id=3), P2→Low(id=4)
- `issuelinks`：通过 `POST /rest/api/2/issueLink` 设置，type id=10406。Story 作为 inwardIssue，"is contained in" Task（新创建的 PRD JIRA）

**### 2.2 获取字段 allowedValues**

从示例 JIRA 的 `editmeta` 获取关键字段的可选值：

```bash
curl -s -u "user:token" "https://jira.hobot.cc:8443/rest/api/2/issue/{EXAMPLE_KEY}/editmeta"
```

解析以下字段的 `allowedValues`：
- `customfield_17709`（验证平台）：多选
- `customfield_17704`（测试覆盖）：单选
- `customfield_16124`（SOC Type）：多选
- `components`（Component/s）：单选

**### 2.3 查找对应 Story JIRA**

用 JQL 搜索对应 Element 的 Story：

```bash
curl -s -u "user:token" "https://jira.hobot.cc:8443/rest/api/2/search" \
  --data-urlencode 'jql=project=X7C AND issuetype=Story AND summary~"E{Element号}"' -G
```

**## Step 3: 确定要创建的 PRD 列表**

**### 3.1 如果用户指定了 PRD ID 列表**

直接使用用户指定的 PRD ID 列表。

**### 3.2 如果用户未指定 PRD ID 列表（自动扫描）**

1. 执行 Step 1.5 的 `find_prd_by_owner` 扫描所有 sheet
2. 将匹配结果以表格形式展示给用户：

```
## 扫描结果：owner = zhiwei01.li 的 PRD 条目（共 N 条）

| # | PRD ID | Sheet | Element | 需求标题 | 状态 |
|---|--------|-------|---------|---------|------|
| 1 | PRD-SYSSW-S01-E01-02 | S01 Boot&Update | E01 BL2 启动 | 支持不同的方式下载镜像 | Accept |
| 2 | PRD-SYSSW-S01-E01-03 | S01 Boot&Update | E01 BL2 启动 | 支持对下级镜像的解析 | Accept |
| ... | ... | ... | ... | ... | ... |
```

3. ****等待用户确认****后再进入验证和创建步骤。用户可以：
   - 全部确认创建
   - 选择部分创建
   - 取消

**## Step 4: 验证 PRD 字段**

对每个要创建的 PRD 条目，逐一验证：

**### 4.1 必填字段检查**

检查以下 PRD 列是否为空，为空则报错：

| 字段 | PRD 列 | 允许为空？ |
|------|--------|-----------|
| 需求标题 | Col[2] | ❌ 必填 |
| 需求内容 | Col[3] | ❌ 必填 |
| owner | Col[9] | ❌ 必填 |
| PlanStart | Col[13] | ❌ 必填 |
| PlanEnd | Col[14] | ❌ 必填 |
| 验证平台 | Col[15] | ❌ 必填 |
| 测试覆盖 | Col[16] | ❌ 必填 |
| 验证方法 | Col[17] | ❌ 必填 |
| SOC Type | Col[18] | ❌ 必填 |
| 状态 | Col[5] | ❌ 必填，必须为 Accept |
| 优先级 | Col[6] | ❌ 必填，必须为 P0/P1/P2 |

**### 4.2 状态检查**

****只有 `Accept` 状态的条目才创建 JIRA****。`Reject` 和 `Open` 的条目会被跳过，不创建 JIRA。

**### 4.3 优先级映射**

PRD 优先级映射到 JIRA Priority：

| PRD 优先级 | JIRA Priority | JIRA ID |
|-----------|---------------|---------|
| P0 | High | 2 |
| P1 | Medium | 3 |
| P2 | Low | 4 |

如果 PRD 优先级不是 P0/P1/P2，报错提醒用户更正。

**### 4.4 测试覆盖字段规则（重要）**

****`customfield_17704` 是单选字段****，JIRA 中只支持：
- `研发自测` (id=35597)
- `QA覆盖` (id=35598)

PRD 中的测试覆盖值****不能包含逗号****，必须是以上两个值之一。如果包含逗号（如 `研发自测,QA覆盖`），报错提醒用户改为单选。

**### 4.5 多选字段匹配规则**

对于多选字段（验证平台、SOC Type），PRD 中用逗号分隔的每个值都必须在 JIRA allowedValues 中精确匹配。不匹配时报错。

**### 4.6 Owner 验证**

通过 JIRA User API 验证 owner 是否存在：

```bash
curl -s -u "user:token" "https://jira.hobot.cc:8443/rest/api/2/user?username={owner}"
```

如果返回 404 或用户不存在，报错让用户更正 PRD 表格。

**### 4.7 Component 验证**

PRD Sheet 名去掉括号中内容后，必须在 JIRA components allowedValues 中精确匹配。

**### 4.8 验证结果汇总**

将所有验证问题汇总输出，让用户一次性修正。格式：

```
## 验证结果

| PRD ID | 字段 | 问题 |
|--------|------|------|
| PRD-xxx | 测试覆盖 | 值为"研发自测,QA覆盖"，但JIRA只支持单选，请改为"研发自测"或"QA覆盖" |
| PRD-xxx | owner | "xxx"在JIRA中不存在，请更正 |
```

****全部通过后才进入创建步骤。****

**## Step 5: 预览确认（创建前检查）**

****在实际调用 JIRA API 创建之前，必须完成：去重检查 → 展示预览 → 等待用户确认。****

**### 5.1 拉取 X7C 项目所有 JIRA（去重检查）**

先从 JIRA 拉取 X7C 项目的所有 Issue，用于和待创建的 JIRA 做去重比较。

```python
def fetch_all_x7c_issues(auth):
    """分页拉取 X7C 项目所有 Issue"""
    all_issues = []
    start_at = 0
    page_size = 100

    while True:
        resp = requests.get(
            f"{JIRA_BASE_URL}/rest/api/2/search",
            auth=auth,
            params={
                "jql": "project=X7C",
                "startAt": start_at,
                "maxResults": page_size,
                "fields": "summary,issuetype,status"
            }
        )
        data = resp.json()
        all_issues.extend(data.get("issues", []))
        if start_at + page_size >= data.get("total", 0):
            break
        start_at += page_size

    return all_issues
```

**### 5.2 去重比较**

将待创建的 JIRA 的 ****Summary**** 与已拉取的 JIRA 的 Summary 逐一比较：

```python
def check_duplicates(to_create_list, existing_issues):
    """比较待创建 JIRA 与已有 JIRA 的 Summary，找出重复"""
    existing_summaries = {}  # summary → key
    for issue in existing_issues:
        summary = issue["fields"]["summary"]
        existing_summaries[summary] = issue["key"]

    duplicates = []
    for item in to_create_list:
        if item["summary"] in existing_summaries:
            duplicates.append({
                "prd_id": item["prd_id"],
                "summary": item["summary"],
                "existing_key": existing_summaries[item["summary"]]
            })

    return duplicates
```

****如果发现重复，必须停下来****，输出重复列表让用户确认：

```
## ⚠️ 去重检查：发现 N 条重复 JIRA

以下 PRD 对应的 JIRA 已存在于 X7C 项目中：

| PRD ID | Summary | 已有 JIRA Key |
|--------|---------|--------------|
| PRD-xxx | 【PRD-SYSSW-S01-E01-02】xxx | X7C-146 |

请确认：
- 跳过这些重复的，继续创建其余 JIRA？
- 取消全部创建？
- 仍然强制创建（会生成重复 JIRA）？
```

****用户确认后****，从待创建列表中排除重复项（或按用户选择处理），再继续。

**### 5.3 预览格式**

去重后，将所有待创建的 JIRA 字段细节以表格形式展示给用户：

```
## 待创建 JIRA 预览（共 N 条）

| # | PRD ID | 状态 | 优先级 | Summary | Description | Assignee | Component | 验证平台 | 测试覆盖 | 验证方法 | SOC Type | PlanStart | PlanEnd | Linked Story |
|---|--------|------|--------|---------|-------------|----------|-----------|---------|---------|---------|----------|-----------|---------|-------------|
| 1 | PRD-xxx | Accept | P0→High | 【PRD-SYSSW-S01-E01-02】xxx | 支持从以下... | zhiwei01.li | S01 Boot&Update | FPGA, X7C EVB | 研发自测 | 切换strap... | X7C | 2026-07-01 | 2026-07-30 | X7C-1 |
| 2 | PRD-xxx | Accept | P1→Medium | 【PRD-SYSSW-S01-E02-01】xxx | 支持从以下... | zhiwei01.li | S01 Boot&Update | FPGA, X7C EVB | 研发自测 | 切换strap... | X7C | 2026-07-01 | 2026-07-30 | X7C-9 |
```

**### 5.4 等待用户确认**

展示预览表后，****必须等待用户明确确认****。用户可以选择：
- 全部确认 → 进入 Step 6 创建
- 修改某个字段 → 更新后重新预览
- 取消 → 不创建任何 JIRA

**## Step 6: 调用 JIRA API 创建**

****仅在用户确认预览后执行。****

**### 6.1 构建 Summary**

格式：`【{PRD ID}】{需求标题}`

例如：`【PRD-SYSSW-S01-E01-02】支持不同的方式下载镜像`

**### 6.2 构建 Description**

使用 PRD 需求内容，保持纯文本格式。PRD 中的 `\n` 换行直接保留。

**### 6.3 调用创建 API**

映射多选和单选字段后，调用 API：

```python
import requests

auth = (USERNAME, API_TOKEN)
headers = {"Content-Type": "application/json"}
base = "https://jira.hobot.cc:8443"

# 多选字段映射: "FPGA,X7C EVB" → [{"id": "35700"}, {"id": "35702"}]
# 单选字段映射: "研发自测" → {"id": "35597"}
# 优先级映射: "P0" → {"id": "2"}, "P1" → {"id": "3"}, "P2" → {"id": "4"}
# Component: "S01 Boot&Update" → [{"id": "25901"}]

payload = {
    "fields": {
        "project": {"id": "17700"},
        "issuetype": {"id": "10002"},  # Task
        "summary": "【PRD-SYSSW-S01-E01-02】支持不同的方式下载镜像",
        "description": "需求内容...",
        "priority": {"id": "2"},  # P0→High
        "assignee": {"name": "zhiwei01.li"},
        "components": [{"id": "25901"}],
        "customfield_17709": [{"id": "35700"}, {"id": "35702"}],
        "customfield_17704": {"id": "35597"},
        "customfield_17705": "验证方法文本",
        "customfield_16124": [{"id": "36138"}],
        "customfield_11307": "2026-07-01",
        "customfield_11300": "2026-07-30"
    }
}

resp = requests.post(f"{base}/rest/api/2/issue", json=payload, auth=auth, headers=headers)
# 期望 201 Created
```

**## Step 7: 创建 Issue Link**

将新创建的 Task 链接到对应的 Story JIRA。
****关系方向：Story is contained in Task（PRD 对应的 JIRA）****。

```python
link_payload = {
    "type": {"id": "10406"},  # Hierarchy link (WBSGantt)
    "inwardIssue": {"key": "X7C-1"},     # Story "is contained in"
    "outwardIssue": {"key": "X7C-146"}   # Task "contains" (PRD 对应的 JIRA)
}
resp = requests.post(f"{base}/rest/api/2/issueLink", json=link_payload, auth=auth, headers=headers)
# 期望 201 Created
```

**## Step 8: 输出结果**

汇总输出所有创建结果：

| PRD ID | JIRA Key | 链接 | Summary |
|--------|----------|------|---------|
| PRD-SYSSW-S01-E01-02 | X7C-146 | Story X7C-1 is contained in X7C-146 | 【PRD-SYSSW-S01-E01-02】支持不同的方式下载镜像 |

**## 关键 JIRA 字段 ID 速查**

以下是从 X7C 项目 createmeta 获取的字段 ID（可能随 JIRA 配置变化，建议每次从 editmeta 动态获取）：

| 字段 | JIRA Field ID | 类型 |
|------|---------------|------|
| 项目 | project.id=17700 | 固定 |
| Issue 类型 | issuetype.id=10002 (Task) | 固定 |
| Priority | priority | 单选，P0→High(2), P1→Medium(3), P2→Low(4) |
| Component/s | components | 单选 |
| 验证平台 | customfield_17709 | 多选 |
| 测试覆盖 | customfield_17704 | 单选 |
| 验证方法 | customfield_17705 | 文本 |
| SOC Type | customfield_16124 | 多选 |
| PlanStart | customfield_11307 | 日期 |
| PlanEnd | customfield_11300 | 日期 |
| Issue Link | issuelinks type=10406 | Story "is contained in" Task |

**## 自检清单**

- [ ] 只有 Accept 状态的条目才创建，Reject/Open 已跳过
- [ ] 所有必填字段都有值
- [ ] 优先级为 P0/P1/P2，已正确映射到 High/Medium/Low
- [ ] 测试覆盖为单选值（研发自测 或 QA覆盖）
- [ ] 多选字段的每个值都在 JIRA allowedValues 中
- [ ] Owner 在 JIRA 中存在
- [ ] Component 名称精确匹配
- [ ] 对应 Element 的 Story JIRA 已找到
- [ ] 去重检查通过
- [ ] 创建 API 返回 201
- [ ] Issue Link API 返回 201
```



向 Claude 提供:

1. JIRA 账号\(用户名\)

2. JIRA API Token / 密码

3. PRD 表格路径

4. \(可选\)要创建的 PRD ID 列表;不提供则自动按 owner 扫描全部 sheet

示例:`PRD表格是 xxx.xlsx,帮我创建 PRD-SYSSW-S01-E04-03、PRD-SYSSW-S01-E03-01 对应的 JIRA`



或:`PRD表格是 xxx.xlsx,把我负责的所有 PRD 都创建成 JIRA`\(自动按账号匹配 owner 列,只创建 Accept 状态的条目\)



