# Factorio 异星工厂 Mod 全自动翻译脚本

一个带图形界面的 Factorio Mod 翻译辅助工具：扫描 MODS 目录中的所有模组，找出尚未提供中文（zh-CN）翻译的文本，调用 OpenAI 兼容接口的大模型进行批量翻译，并将结果自动合并写回指定的翻译模组（支持文件夹与 ZIP 两种形式）。

低价或免费的 API 额度可参考：[阿里云百炼免费额度](https://bailian.console.aliyun.com/cn-beijing?tab=costing-balance#/costing-balance/free-quota)

## 功能

- 自动扫描 MODS 目录下所有模组，对比英文原文与已有中文翻译，提取纯缺失条目
- 支持指定一个「翻译模组」存放所有补丁翻译，自动选择该模组的最新版本
- 支持额外的参考翻译配置（`EXTRA_CFG_NAMES`）
- 调用 OpenAI 兼容大模型批量翻译，保留 `[]` 段落名、`__1__` 等占位符与注释
- 支持自定义译名替换表（`TRANSLATION_MAP`）
- 自动合并到目标模组：文件夹模式直接写入，ZIP 模式解压后原子替换原文件
- 提供 Tkinter 图形界面与实时日志；可选择只提取缺失文件而不调用模型
- 可保留或一键清理中间文件

## 环境依赖

- Python 3（Windows 下自带 tkinter；Linux 可能需要安装 python3-tk）
- `openai` Python 包：

```bash
pip install openai
```

## 运行

```bash
python factorio-translate.py
```

首次运行会在脚本同目录生成 `config.json`，界面中修改的配置也会保存到该文件；也可直接手工编辑 `config.json`（注意使用标准 JSON，不能带注释）。

### 配置说明

配置文件示例：

```json
{
  "MODS_DIR": "C:\\Users\\Administrator\\AppData\\Roaming\\Factorio\\mods",
  "TARGET_MOD_NAME": "zzzz-beomyo-fix",
  "EXTRA_CFG_NAMES": ["beomyo", "beomyo_mod_info"],
  "OPENAI_BASE_URL": "https://api.openai.com/v1",
  "OPENAI_API_KEY": "sk-xxxx",
  "MODEL": "qwen-plus",
  "TRANSLATION_MAP": [
    ["阿巴卡伊巴", "骸殖星"],
    ["努瓦斯", "新地星"]
  ],
  "AUTO_TRANSLATE": true,
  "KEEP_TEMP_FILES": true
}
```

| 字段 | 说明 |
| --- | --- |
| `MODS_DIR` | Factorio 模组目录，例如 `%APPDATA%\Factorio\mods` |
| `TARGET_MOD_NAME` | 用作翻译模组的名称，翻译结果会写入该模组 |
| `EXTRA_CFG_NAMES` | 目标模组 `locale/zh-CN` 下额外的参考翻译文件名（不含 `.cfg`），没有可留空数组 |
| `OPENAI_BASE_URL` | 大模型请求地址（OpenAI 兼容 API） |
| `OPENAI_API_KEY` | API Key |
| `MODEL` | 模型名称 |
| `TRANSLATION_MAP` | 专有名词手动替换表，`[原文, 译名]` 数组 |
| `AUTO_TRANSLATE` | 是否调用大模型；`false` 表示只输出缺失的翻译文件 |
| `KEEP_TEMP_FILES` | 是否保留生成的中间文件 |

## 输出目录

中间文件与生成结果位于脚本 / 可执行文件所在目录：

- `missing_locale/`：各模组缺失翻译的英文原文（每条目一个 `.cfg`，文件名即模组名）
- `missing_locale_translate/`：大模型翻译后的 `.cfg` 文件
- 最终合并结果写入目标模组的 `locale/zh-CN/` 中

## 脚本逻辑详解

### 第一步：`step_separate()` —— 扫描并提取缺失翻译

目标是找出所有模组中还没有中文翻译的文本。

1. **定位目标模组**：调用 `find_latest_target_mod()`，在 `MODS_DIR` 中搜索 `TARGET_MOD_NAME`（如 `zzzz-beomyo-fix`）。优先查找文件夹（如 `zzzz-beomyo-fix_1.0.0/`），找不到则查找 zip 包，按版本号排序取最新版。
2. **加载目标模组的中文翻译作为参考库**：读取目标模组 `locale/zh-CN/` 下所有 `.cfg` 文件，解析为 `{ 段落名: { 键: 值 } }` 结构，存为 `zh_all`。
3. **提取额外参考翻译**：从 `zh_all` 中取出 `EXTRA_CFG_NAMES` 指定的配置文件（如 `beomyo`、`beomyo_mod_info`），作为补充参考库 `extra_cfgs`。
4. **遍历所有其他模组**：
   - 读取其 `locale/en/` 下所有英文 `.cfg`，合并为完整英文键值表；
   - 读取其自带的 `locale/zh-CN/`，得到「自带中文表」；
   - 从 `zh_all` 中取出该模组对应的已有翻译，得到「外部中文表」。
5. **逐条比对找出缺失项**：对英文表中每个 `(段落, 键)`：
   - 自带中文表有则跳过；
   - 外部中文表有则跳过；
   - `extra_cfgs` 中有则跳过；
   - 都没有则记入 `missing`，值为英文原文。
6. **输出缺失文件**：每个模组生成独立的 `.cfg` 文件，存放在 `missing_locale/` 目录下。

> 翻译来源优先级：自带 > 目标模组 > 额外参考，最终留下没有任何来源覆盖的纯缺失内容，避免重复翻译已有内容。

### 第二步：`step_translate()` —— AI 翻译

将第一步提取的缺失英文文本批量交给 AI 翻译：

1. 遍历 `missing_locale/` 下的所有 `.cfg` 文件。
2. 构造 Prompt：将整个 `.cfg` 内容嵌入 `PROMPT_TEMPLATE`，要求只翻译 `=` 右边的值，保留 `[]` 段落名、`__1__` 等占位符、注释和原有格式，不随意换行，不输出代码块标记。
3. 调用配置中的 `OPENAI_BASE_URL`、`OPENAI_API_KEY`、`MODEL` 发起翻译请求，并附加 `enable_thinking: False` 用于关闭部分模型的思考链输出，保证只返回翻译结果。
4. 后处理：`extract_code_block()` 去除代码块标记、`clean_code_blocks()` 清理残留边界、`apply_translation_map()` 应用术语替换表。
5. 结果写入 `missing_locale_translate/`，文件名与原 `.cfg` 一致。

### 第三步：`step_append()` —— 合并并写回目标模组

共同部分：遍历 `missing_locale_translate/` 中的翻译文件，准备合并到目标模组对应的 `locale/zh-CN/{同名}.cfg`。

- **文件夹模式（目标模组是文件夹）**：
  1. 定位目标模组下的 `locale/zh-CN/` 目录，不存在则创建；
  2. 对每个翻译文件：目标 `.cfg` 已存在时解析已有内容并将新键值对合并（相同键不覆盖，以已有为准）；不存在时直接写入新文件。
- **ZIP 模式（目标模组是 .zip 包）**：
  1. 将目标模组解压到临时目录；
  2. 在临时目录定位或创建 `locale/zh-CN/`，执行与文件夹模式相同的合并逻辑；
  3. 在原 `.zip` 所在目录生成临时 ZIP，完整遍历解压目录中的所有文件和空目录重新打包；
  4. 校验临时 ZIP 成功后原子替换原文件，解压、合并、打包或校验失败时原 `.zip` 保持不变。

## 说明

- 配置保存在脚本 / 可执行文件同目录的 `config.json`，不会写入临时解压目录。
- 有 bug 欢迎反馈。
