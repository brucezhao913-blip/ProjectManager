# 运维移交文档 (Operations Handover Document)

## 基本信息
| 项目信息 | 内容 |
|---------|------|
| 项目名称 | [信息管理系统名称] |
| 项目编号 | PRJ-XXX |
| 移交日期 | YYYY-MM-DD |
| 移交版本 | V1.0 |
| 编制人 | [技术负责人] |

---

## 1. 系统概述

[简要描述系统功能、技术架构、部署架构]

---

## 2. 部署架构

### 2.1 服务器清单
| 服务器 | IP | 配置 | 操作系统 | 用途 | 部署组件 |
|-------|-----|------|---------|------|---------|
| APP-01 | | 8C16G | CentOS 7.x | 应用 | Nginx + App |
| APP-02 | | 8C16G | CentOS 7.x | 应用 | App |
| DB-01 | | 8C32G | CentOS 7.x | 数据库 | MySQL Master |
| DB-02 | | 8C32G | CentOS 7.x | 数据库 | MySQL Slave |
| CACHE-01 | | 4C8G | CentOS 7.x | 缓存 | Redis |

### 2.2 网络架构
[网络拓扑图描述或引用]

---

## 3. 日常运维操作

### 3.1 服务启停
```bash
# 查看服务状态
systemctl status [service-name]

# 启动服务
systemctl start [service-name]

# 停止服务
systemctl stop [service-name]

# 重启服务
systemctl restart [service-name]
```

### 3.2 日志查看
```bash
# 应用日志
tail -f /var/log/app/application.log

# Nginx访问日志
tail -f /var/log/nginx/access.log

# Nginx错误日志
tail -f /var/log/nginx/error.log

# 系统日志
journalctl -u [service-name] -f
```

### 3.3 数据库日常检查
```sql
-- 查看连接数
SHOW STATUS LIKE 'Threads_connected';

-- 查看慢查询
SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 10;

-- 查看主从同步状态
SHOW SLAVE STATUS\G
```

---

## 4. 监控与告警

### 4.1 监控项
| 监控项 | 正常范围 | 告警阈值 | 告警方式 |
|-------|---------|---------|---------|
| CPU | <70% | ≥80% | 企业微信 |
| 内存 | <80% | ≥90% | 企业微信 |
| 磁盘 | <80% | ≥85% | 企业微信 |
| 应用响应时间 | <2s | ≥5s | 企业微信 |
| 错误率 | <1% | ≥5% | 电话 |
| DB连接数 | <80% | ≥90% | 企业微信 |

### 4.2 监控大盘地址
[URL]

---

## 5. 备份与恢复

### 5.1 备份策略
| 备份对象 | 方式 | 频率 | 保留 | 存储位置 |
|---------|------|------|------|---------|
| 数据库 | 全量mysqldump | 每日02:00 | 30天 | NAS/对象存储 |
| 数据库 | 增量binlog | 实时 | 30天 | NAS/对象存储 |
| 附件文件 | rsync | 每日01:00 | 30天 | NAS/对象存储 |
| 配置文件 | git | 变更时 | — | Git仓库 |

### 5.2 恢复操作
```bash
# 数据库恢复示例
mysql -u [user] -p [dbname] < backup_YYYYMMDD.sql

# 附件恢复
rsync -avz [backup_path]/attachments/ [data_path]/attachments/
```

---

## 6. 应急预案

### 6.1 服务不可用
1. 检查服务器状态（ping/ssh）
2. 检查服务进程（ps/systemctl）
3. 查看错误日志定位原因
4. 尝试重启服务
5. 如无法恢复，联系技术负责人

### 6.2 数据库故障
1. 检查MySQL服务状态
2. 如主库故障，评估是否切换从库
3. 联系DBA和技术负责人
4. 按恢复流程执行

### 6.3 安全事件
1. 发现异常访问/攻击，立即封禁IP
2. 保存日志证据
3. 通知安全专员和技术负责人
4. 按安全应急预案处理

---

## 7. 联系信息

| 角色 | 姓名 | 电话 | 邮箱 |
|-----|------|------|------|
| 技术负责人 | | | |
| 项目经理 | | | |
| 开发负责人 | | | |
| DBA | | | |
| 安全专员 | | | |

---

**文档版本**

| 版本 | 日期 | 更新人 | 内容 |
|-----|------|-------|------|
| V1.0 | YYYY-MM-DD | | 初始版本 |
