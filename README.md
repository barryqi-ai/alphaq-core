# AlphaQ - 智能金融分析平台

## 🎯 项目概述

AlphaQ是一个基于Docker Compose for Agents的多智能体智能金融分析平台。项目整合了55个AI组件，构建了一个完整的金融分析、风险管理和投资决策支持系统。

## 🏗️ 系统架构

### 7层微服务架构
1. **UI层**: 用户界面和API网关
2. **API网关层**: 请求路由和认证授权
3. **业务服务层**: 6个核心业务服务
4. **智能体层**: 基于A2A框架的6个专业智能体
5. **工具层**: 55个AI工具和组件
6. **数据层**: 数据库和缓存系统
7. **基础设施层**: 监控、日志、部署等

### 核心服务
- **金融服务**: 金融数据分析、报表生成
- **研究服务**: AI模型训练、数据分析
- **编排服务**: 智能体任务调度和协调
- **监控服务**: 系统监控和告警
- **数据服务**: 数据存储和处理

## 🚀 快速开始

### 环境要求
- Docker 24.0+ 和 Docker Compose 2.20+
- Python 3.11+
- 16GB+ 内存

### 启动开发环境
```bash
# 克隆项目
git clone https://github.com/alphaq/alphaq-core.git
cd alphaq-core

# 启动开发环境
docker-compose -f docker-compose.dev.yml up -d

# 检查服务状态
docker-compose -f docker-compose.dev.yml ps
```

### 访问服务
- **API文档**: http://localhost:3001/docs
- **监控面板**: http://localhost:3000
- **健康检查**: http://localhost:3001/health

## 📊 功能特性

### 金融分析功能
- 📈 实时市场数据分析
- 📊 财务报表自动分析
- 🔍 投资机会识别
- ⚠️ 风险评估和预警
- 💡 智能投资建议

### 智能体系统
- 🤖 金融分析师智能体
- 🛡️ 风险管理师智能体
- 🔬 AI研究员智能体
- 💼 投资策略师智能体
- 🛠️ 系统运维师智能体
- 📊 数据工程师智能体

### 技术特性
- 🐳 基于Docker Compose的容器化部署
- 🔄 完整的CI/CD流水线
- 📈 实时监控和告警系统
- 🔒 企业级安全防护
- 📝 完整的文档和API

## 🛠️ 开发指南

### 项目结构
```
alphaq-core/
├── .github/                    # GitHub配置
├── docker/                     # Docker配置
├── modules/                    # 业务模块
├── tests/                      # 测试代码
├── scripts/                    # 工具脚本
├── docs/                       # 文档
├── config/                     # 配置文件
└── data/                       # 数据文件
```

### 开发环境设置
```bash
# 创建虚拟环境
uv venv .venv
source .venv/bin/activate

# 安装依赖
uv pip install -r requirements-dev.txt

# 安装预提交钩子
pre-commit install
```

### 运行测试
```bash
# 运行单元测试
pytest tests/unit -v

# 运行集成测试
pytest tests/integration -v

# 生成测试覆盖率报告
pytest --cov=./ --cov-report=html
```

## 📈 监控和运维

### 监控系统
- **指标监控**: Prometheus
- **可视化**: Grafana仪表板
- **日志收集**: Loki + Promtail
- **告警系统**: AlertManager

### 运维命令
```bash
# 查看服务日志
docker-compose -f docker-compose.dev.yml logs -f

# 检查服务健康
curl http://localhost:3001/health

# 查看系统资源
docker stats
```

## 🔧 部署指南

### 测试环境部署
```bash
# 构建Docker镜像
docker build -t alphaq-finance:latest -f docker/Dockerfile.finance .
docker build -t alphaq-research:latest -f docker/Dockerfile.research .

# 部署到测试环境
./scripts/deploy-staging.sh
```

### 生产环境部署
```bash
# 使用GitHub Actions自动部署
# 推送代码到main分支将自动触发生产部署
```

## 📚 文档

### 详细文档
- [架构设计文档](docs/architecture/README.md)
- [API文档](docs/api/README.md)
- [用户指南](docs/user-guide/README.md)
- [开发指南](docs/development/README.md)
- [运维手册](docs/operations/README.md)

### API参考
所有API都遵循OpenAPI 3.0规范，可通过以下方式访问：
- Swagger UI: http://localhost:3001/docs
- ReDoc: http://localhost:3001/redoc
- OpenAPI JSON: http://localhost:3001/openapi.json

## 🤝 贡献指南

### 开发流程
1. Fork项目仓库
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建Pull Request

### 代码规范
- 使用Black进行代码格式化
- 使用mypy进行类型检查
- 使用flake8进行代码风格检查
- 编写完整的单元测试
- 保持测试覆盖率>80%

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 📞 联系方式

- **项目主页**: https://github.com/alphaq/alphaq-core
- **问题反馈**: https://github.com/alphaq/alphaq-core/issues
- **讨论区**: https://github.com/alphaq/alphaq-core/discussions

## 🙏 致谢

感谢以下开源项目的贡献：
- Docker Compose for Agents
- FastAPI
- LangChain
- Prometheus & Grafana
- 以及所有依赖的开源项目

---

**开始使用 AlphaQ，开启智能金融分析之旅！** 🚀