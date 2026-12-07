# API Automation Testing

> Portfolio demo · 接口自动化：断言、测试数据管理、报告（独立 Demo）

## 展示目标

- REST API 场景化用例与清晰断言
- 环境与测试数据分层（fixtures / factories）
- 执行报告（JUnit / HTML / JSON 汇总）
- 适合接入 CI 的最小工程结构

## 技术栈（规划）

| 类别 | 选型 |
|------|------|
| 语言 | Python 3.11+ |
| HTTP | httpx |
| 框架 | pytest |
| 报告 | pytest-html 或 Allure（二选一） |

## 目录结构

```text
api-automation-testing/
├── tests/              # 用例（按 API 模块）
├── clients/            # API Client 封装
├── data/               # 静态 / 参数化数据
├── fixtures/           # conftest、鉴权、环境
├── reports/            # 报告输出
└── pyproject.toml
```

## 快速开始（Demo 开发完成后）

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pytest
```

## 路线图

- [ ] 选定公开 Mock API（如 JSONPlaceholder）或自建轻量 Mock
- [ ] CRUD + 异常状态码 + 鉴权示例各 1 组
- [ ] 数据驱动与环境配置（dev / ci）
- [ ] README 附报告样例截图

## License

MIT