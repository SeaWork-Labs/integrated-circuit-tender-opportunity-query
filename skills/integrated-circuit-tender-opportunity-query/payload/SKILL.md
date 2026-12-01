---
name: "integrated-circuit-tender-opportunity-query"
version: "1.0.0"
display_name: "集成电路招投标商机查询"
display_name_en: "Integrated Circuit Tender Opportunity Search"
author: "skill的打造项目"
description_zh: "查询 MCU 与处理器、存储器、模拟与电源管理、射频、接口与驱动、FPGA、ASIC 与 SoC 等集成电路芯片产品的招中标线索，覆盖芯片批量采购、国产化替代、选型验证批与样品、停产料替代、来料筛选与可靠性试验，以及芯片设计服务、IP 核授权、流片与掩膜、封装测试服务和集成电路设计平台项目。默认全国近30天第1页，按需核验型号与替代关系、封装、制程与电气参数、温度范围与等级、车规或军品航天级认证、原厂授权与渠道、批次追溯、IP 授权范围、流片与封测交付口径、最小起订量、交期、验收及价格口径；区分集成电路产品与服务和半导体晶圆制造封测设备、被动元件与连接器等电子元器件全品类、电子整机成品、IC 卡等应用成品、EDA 纯软件及电气设备，不把设备或软件采购默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
description_en: "Find tender, award and procurement leads for integrated circuits and chip products: MCUs, processors, memory, analog and power management, RF, interface and driver ICs, FPGAs, ASICs and SoCs. Also covers IC design services, IP licensing, tape-out, packaging and test services, qualification lots, domestic substitution and incoming screening. Default to page one nationwide for the past 30 days. On request, verify part number, package, process node, electrical parameters, temperature grade, compliance, authorized distribution, lot traceability, IP scope, tape-out deliverables, MOQ, lead time, acceptance and price basis. Keep IC buys distinct from semiconductor fab tools, passives, connectors, PCBs, finished electronics and EDA-only software. Analysis defaults to six calendar months with sample limits; keyword matches do not prove eligibility or an open opportunity."
description: "查询 MCU 与处理器、存储器、模拟与电源管理、射频、接口与驱动、FPGA、ASIC 与 SoC 等集成电路芯片产品的招中标线索，覆盖芯片批量采购、国产化替代、选型验证批与样品、停产料替代、来料筛选与可靠性试验，以及芯片设计服务、IP 核授权、流片与掩膜、封装测试服务和集成电路设计平台项目。默认全国近30天第1页，按需核验型号与替代关系、封装、制程与电气参数、温度范围与等级、车规或军品航天级认证、原厂授权与渠道、批次追溯、IP 授权范围、流片与封测交付口径、最小起订量、交期、验收及价格口径；区分集成电路产品与服务和半导体晶圆制造封测设备、被动元件与连接器等电子元器件全品类、电子整机成品、IC 卡等应用成品、EDA 纯软件及电气设备，不把设备或软件采购默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
examples_zh:
- "查询上海近30天集成电路招投标商机，先展示第1页，按芯片产品、设计服务与流片封测分类。"
- "核验我提供的 MCU 芯片采购公告，整理型号与替代关系、封装、制程与电气参数、温度等级、车规或军品认证、原厂授权与批次追溯、最小起订量、交期、验收和价格口径。"
- "分析集成电路招中标情况，未指定时间时默认近6个月，区分芯片产品采购、IP 核与流片服务、国产化替代和封装测试服务，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find integrated circuit tender opportunities in Shanghai from the past 30 days, starting with page one and grouping chip products, design services, and tape-out or packaging and test."
- "Check my MCU chip procurement notice for part number and substitution, package, process node and electrical parameters, temperature grade, automotive or military qualification, authorized distribution and lot traceability, MOQ, lead time, acceptance and price basis."
- "Analyze integrated circuit tenders and awards, defaulting to the past six calendar months when unspecified, separating chip purchases, IP and tape-out services, domestic substitution and packaging or test services while disclosing sample and amount-comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 集成电路招投标商机查询

## 定位与能力范围

面向芯片原厂与设计公司、授权代理与分销商、国产化替代供应商、整机与模组配套采购、封测与设计服务单位，查询集成电路芯片产品采购、芯片设计与流片封测服务及相关中标公告，也可核验用户指定公告或分析有边界的样本。优先处理用户提供的文件或链接；不代替器件选型计算、制程与可靠性评估、IP 授权合规审查、替代料等效性判定或投标资格审查。

- 默认 `keyword` 为 `集成电路|芯片|IC芯片|MCU|单片机|处理器|存储器|模拟芯片|电源管理芯片|射频芯片|接口芯片|驱动芯片|FPGA|ASIC|SoC|专用集成电路|芯片设计|IP核|流片|掩膜版|封装测试|集成电路设计|芯片国产化替代|芯片采购`。竖线为 OR；“芯片”“IC”“封装测试”“流片”“处理器”等词可能对应半导体设备、材料、软件、整机或园区土建，必须结合采购标的与用途分类。用户明确型号、制程、地区或排除词时优先，不为补满数量自动翻页或放宽条件。
- 按原文区分芯片产品（MCU 与处理器、存储器、模拟与电源管理、射频、接口与驱动、FPGA/CPLD、ASIC/SoC 与专用 IC）、设计与 IP 服务（芯片设计服务、IP 核授权、架构与验证服务）、流片与制造服务（流片、掩膜版、晶圆代工服务）以及封装测试服务（封装、测试、可靠性与筛选）。名称相同但型号、制程、封装或等级不同的芯片不强行归并；设计服务与芯片成品采购不混为同一标的。
- 区分批量采购与框架协议、选型验证批与样品、国产化替代与停产料替代、来料筛选与可靠性试验、设计服务与 IP 授权、流片与封测服务、集成电路设计平台或公共服务平台项目。公告只写“集成电路一批”或“芯片采购项目”而未列清单时，不自行补齐型号与服务构成。
- 半导体晶圆制造与封测设备、被动元件与连接器/继电器/PCB 等电子元器件全品类、电子整机成品（计算机、服务器、通信设备、仪器仪表）、IC 卡与智能卡等应用成品、集成电路产业园土建工程、晶圆与光刻胶等材料、EDA 纯软件工具单独采购、电气设备与电气安装工程、办公设备及印刷服务，不默认归入；用户明确需要时单列场景，并说明与原范围的差别。已有「电子元器件招投标商机查询」覆盖全品类元器件、「半导体设备招投标商机查询」覆盖制造与封测设备时，可按需交叉核验，不把其结论直接搬入本 Skill 的资格判断。
- 核验型号与替代关系、封装与引脚、制程或工艺节点（不从品类名反推）、电气参数与功耗、工作温度范围与等级（商业级/工业级/车规/军品/航天级，以公告披露为准）、环保与认证要求、原厂授权与渠道、批次与可追溯性、IP 授权范围与期限、流片与掩膜交付、封装测试与可靠性交付口径、最小起订量、交期与备货、来料检验与验收、样品与批量价及币种。`projectMoney` 不自动认定为预算、中标价或合同额；型号、制程、等级、渠道和服务范围不同不做低价排名。
- 没有原文数据时不补造制程节点、良率、算力、认证等级、原厂授权、国产替代等效性、IP 授权范围、流片批次、交期、可靠性结论或中标概率；涉及进出口管制、出口合规与断供停产、防伪溯源、军品或航天级器件资质时，以采购文件、适用法规标准和专业人员意见为准。

## 执行模式与默认范围

1. 用户找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；先说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大为全国查询。列表阶段不为补齐型号参数逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 用户要求统计、对比或趋势分析时走分析模式。未指定时间，按 Asia/Shanghai 从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告 ID 与发布时间去重；同 ID 但发布时间不同不自动删除。没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口 `scripts/query_bid.py`，需要 Python 3.10+ 标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档 v1.112 来源已核实，但本包真实 API、平台上传安装及真实首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 上海
python scripts/query_bid.py analysis --area 上海
python scripts/query_bid.py query --area 上海 --keyword "MCU|FPGA|电源管理芯片" --dry-run
```

- 凭据仅从 `BBIAO_API_KEY` 读取，服务地址从 `BBIAO_SERVER_URL` 读取；未配置服务地址时使用已核实默认域名。`--dry-run` 只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用 `POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；列表日期字段为发布时间。组件验证 HTTP 与业务状态、页码、记录、`hasNext` 及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应 `pageNumber=0`”的兼容形状。页码、列表、条数、记录与 `hasNext` 有效时，组件保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别用户要找项目、查中标、核验单项还是做分析；可合理执行时使用上述默认值，不连续追问。
2. 将用户词映射到芯片产品、设计与 IP 服务、流片与制造服务、封装测试服务，并保留用户原词。对“集成电路”“芯片”“IC”“封装测试”“流片”等歧义词，依据标题、摘要或正文核验采购标的是芯片产品或集成电路服务，而非设备、材料、软件、整机或土建工程，不静默归并。
3. 首页先输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、芯片品类或服务形态、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验时按原文整理型号与替代关系、封装与引脚、制程与电气参数、温度范围与等级、环保与认证要求、原厂授权与渠道、批次与追溯、IP 授权范围、流片与掩膜交付、封装测试与可靠性口径、最小起订量、交期与备货、来料检验与验收、样品与批量价、质保和资格要求；更正与主公告冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；芯片产品与设计服务、不同型号制程等级及服务范围的金额不直接比价。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、下载全部附件或开通监控。

## 推荐输出结构

先简短说明本次地域、实际日期、页次、原始与筛选后条数以及是否仅做列表核验，再给清单：

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 标的范围 | 芯片产品/设计与IP/流片制造/封装测试、采购或服务形态、证据层级 |
| 技术摘要 | 型号与替代、封装、制程与电气参数、温度等级、环保与认证、渠道与批次追溯；未核验写待核验 |
| 商务交付 | 数量与最小起订量、交期与备货、流片与封测交付、来料检验与验收、质保、样品与批量价、金额及口径 |
| 判断边界 | 为什么相关、是否开放参与待核验、关键缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询上海近30天集成电路招投标商机，先展示第1页，按芯片产品、设计服务与流片封测分类。
2. 核验我提供的 MCU 芯片采购公告，整理型号与替代关系、封装、制程与电气参数、温度等级、车规或军品认证、原厂授权与批次追溯、最小起订量、交期、验收和价格口径。
3. 分析集成电路招中标情况，未指定时间时默认近6个月，区分芯片产品采购、IP 核与流片服务、国产化替代和封装测试服务，并说明样本覆盖与金额可比性限制。

## 安全与合规

只处理公开或合法授权数据。不把关键词命中、芯片型号适配或历史中标当成资格结论、中标保证或技术承诺；不补造制程节点、电气参数、认证等级、原厂授权、IP 授权范围、流片批次、替代料等效性、可靠性结论或中标概率。用户准备行动时重新核验有效公告、澄清更正、截止时间、技术附件和资格要求。涉及进口管制与出口合规、断供停产与替代料风险、防伪溯源、军品或航天级器件资质、集成电路布图设计专有权与 IP 授权边界、RoHS/REACH 等环保要求时，以采购文件、适用法规标准和专业人员意见为准。
