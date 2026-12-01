# Claude Code Context Lab (`cc-context-lab`) — Repo Contract

产品范围为 Claude Code context engineering；名称为 Claude Code Context Lab，repo / slug 保持 `cc-context-lab`。其他 harness 仅作比较参考。先读 `README.md`、`docs/current-state.md`，再按主题读 `docs/context-map.md` 与 `docs/upstreams.md`。

## Authority & Scope

| Surface | Owns |
| --- | --- |
| `README.md`, `README.en.md` | 稳定范围与对齐的双语阅读入口 |
| `docs/current-state.md`, `docs/development-programme.md` | 当前能力、验证水位、未验证项与整体研究路线（`docs/research-evidence.md` 为按日期历史覆盖，不覆盖当前状态） |
| `docs/`, `references/` | 可复用技术研究、公开 source revisions、官方逐项对照、`recipes.json` / `mechanisms.json` |
| `context_lab/`, `workbench/`, `experiments/` | 核心 capture/case/observation/IO-policy 模块、research Atlas、合成实验方案与证据 |
| `LICENSING.md` | 路径级授权映射（`LICENSE` 为 SUL-1.0，`LICENSE-DOCUMENTATION.md` 为 CC BY-NC-SA 4.0；插件子目录复制须携带这些授权文件，不把文档许可套给第三方代码） |

- **伴侣语境反窄化**：自主轮次、ambient/present state、时间/天气/location hooks、channel/bridge 输入头尾与非主模型主动调用的记忆召回均属本仓研究范围，不要自动窄化为工程任务调度或单一系统提示词裁剪；外部 Memory/state 的内部权威仍归原项目。
- **生成物勿手改**：`scripts/build_context_atlas.py` 生成忽略的 `.cache/context-atlas/`；`scripts/build_mechanism_evidence.py --write-handbook` 生成 tracked `docs/handbook/mechanism-evidence.md`；`scripts/build_spinner.py` 生成 tracked `extras/spinner/index.html`（改 `LICENSE` 时也重建）。

## Hard Boundaries

- **未执行标明**：`experiments/` 中未跑的步骤标成未执行；`experiments/context-profile/` 等 candidate 是未安装 source，不自动成为 live 配置。所有版本支持声明附观察日期、来源 revision 与验证层级，不把作者报告写成实测。
- **私人数据隔离**：私人 log、身份正文、真实配置、raw requests/transcripts、机器路径与连续性留在 Git 外或 worktree 的 ignored 路径（`context_lab/io_policy.py` 强制检验，`synthetic_fixture` 不能绕过）。Atlas 默认只读合成 fixtures（仅 `--capture` / `--run` 显式传入才读取私人包，不自动发现 logs 或跟随 URL）。
- **外部副作用隔离**：不隐式执行上游 install/patch、真实模型调用、transcript 清理、scheduler 启用、消息发送或生产操作。不复制完整第三方实现、原厂提示全文或私有研究记录。

## Verification

- **统一离线入口（CI/日常唯一 gate）**：
  ```bash
  python3 scripts/check_offline.py
  ```
  覆盖 recipes/mechanisms/handbook drift、daily-quiet 规则、Atlas/cases/runs/observations/IO policy 测试与 JS syntax，不调用网络或模型。改 UI 须在真实浏览器中核对主路径与桌面/窄屏布局。
- **独立显式探针**（不在 `check_offline.py` 中自动执行）：
  - `python3 experiments/companion-input/run_lab.py --check`（输出留 `.cache/companion-input/`）
  - `python3 scripts/check_upstreams.py`（只读查公开 GitHub refs）
  - `python3 scripts/check_context_profile.py --claude <可执行文件>` / `scripts/probe_context_runtime.py --claude <可执行文件>`（先审阅被测模块，原始报告留 `.cache/`，结果仅代表离线/本地探针层级）

## Documentation Triggers

- 新增或变更能力、claim 或版本支持时，同步 `README.md`/`README.en.md`、`docs/current-state.md` 与对应主题文档，不把状态只留在私人 handoff 中。
