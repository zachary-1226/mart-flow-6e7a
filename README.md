# Mart Flow

Mart Flow 是一款基于 Django 构建的模块化、高可用的商铺及超市综合业务管理系统，支持商品、购物车、订单、配送、支付及完整的审计日志管理。

## 快速运行

1. 安装依赖包：
```bash
pip install -r requirements.txt
```

2. 运行数据库迁移：
```bash
python mart_service.py makemigrations
python mart_service.py migrate
```

3. 运行本地服务：
```bash
python mart_service.py runserver
```
