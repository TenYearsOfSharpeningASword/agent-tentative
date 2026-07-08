# 游戏王卡牌智能体 (YGO Card Agent)

基于 FastAPI + React 的游戏王卡牌智能体项目，旨在提供卡组构建、Combo 展开推演与 AI 辅助决策。

## 技术栈

- **后端**: Python / FastAPI / SQLAlchemy / Pydantic
- **前端**: React / TypeScript (计划中)
- **数据库**: PostgreSQL (计划中)

## 环境要求

- Python 3.11+

## 快速开始

```powershell
# 创建虚拟环境
python -m venv venv

# 激活虚拟环境
.\venv\Scripts\Activate.ps1

# 安装依赖
pip install -r requirements.txt

# 启动开发服务器
uvicorn backend.main:app --reload --port 8000
```
