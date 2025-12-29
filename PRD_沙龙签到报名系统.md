# 线下沙龙签到报名系统 PRD 文档

## 1. 项目概述

### 1.1 项目背景
随着线下沙龙活动的日益增多，需要一个高效、便捷的签到报名系统来管理参与者信息，提升活动组织效率，优化参与者体验。

### 1.2 项目目标
- 提供便捷的在线报名功能
- 实现快速准确的现场签到
- 管理参与者信息和活动数据
- 提供数据统计和分析功能

### 1.3 目标用户
- **活动组织者**：创建和管理沙龙活动
- **参与者**：报名参加沙龙活动
- **现场工作人员**：协助签到和现场管理

## 2. 功能需求

### 2.1 用户管理模块

#### 2.1.1 用户注册/登录
- 支持手机号注册登录
- 支持微信授权登录
- 用户信息管理（姓名、手机号、邮箱、职业等）

#### 2.1.2 用户角色
- **普通用户**：可报名参加活动
- **管理员**：可创建和管理活动
- **工作人员**：可协助签到管理

### 2.2 活动管理模块

#### 2.2.1 活动创建
- 活动基本信息（标题、时间、地点、描述）
- 活动设置（报名时间、人数限制、是否需要审核）
- 活动海报上传
- 活动标签分类

#### 2.2.2 活动列表
- 活动列表展示（进行中、已结束、即将开始）
- 活动搜索和筛选
- 活动详情页面

#### 2.2.3 活动编辑
- 修改活动信息
- 取消活动
- 活动状态管理

### 2.3 报名管理模块

#### 2.3.1 在线报名
- 活动报名表单
- 报名信息收集（姓名、手机号、公司、职位等）
- 报名状态跟踪
- 报名确认通知

#### 2.3.2 报名审核
- 管理员审核报名申请
- 批量审核功能
- 审核结果通知

#### 2.3.3 报名管理
- 报名列表查看
- 报名信息导出
- 报名状态统计

### 2.4 签到管理模块

#### 2.4.1 现场签到
- 二维码签到
- 手机号签到
- 身份证签到
- 签到时间记录

#### 2.4.2 签到统计
- 实时签到人数统计
- 签到率分析
- 签到数据导出

#### 2.4.3 签到管理
- 补签功能
- 签到记录查询
- 异常签到处理

### 2.5 数据统计模块

#### 2.5.1 活动统计
- 活动参与人数统计
- 活动签到率统计
- 活动评价统计

#### 2.5.2 用户统计
- 用户活跃度分析
- 用户参与活动历史
- 用户画像分析

## 3. 非功能需求

### 3.1 性能需求
- 系统响应时间 < 2秒
- 支持1000+并发用户
- 数据库查询优化

### 3.2 安全需求
- 用户数据加密存储
- 接口访问权限控制
- 防止SQL注入和XSS攻击

### 3.3 可用性需求
- 系统可用性 > 99.5%
- 支持移动端访问
- 界面友好易用

### 3.4 兼容性需求
- 支持主流浏览器（Chrome、Firefox、Safari、Edge）
- 支持移动端浏览器
- 响应式设计

## 4. 系统架构

### 4.1 技术栈
- **前端**：React + TypeScript + Ant Design
- **后端**：Node.js + Express + TypeScript
- **数据库**：MySQL + Redis
- **部署**：Docker + Nginx

### 4.2 系统架构图
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   用户端(Web)    │    │   管理端(Web)    │    │   移动端(H5)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │   API Gateway   │
                    └─────────────────┘
                                 │
                    ┌─────────────────┐
                    │  后端服务层      │
                    │  (Express.js)   │
                    └─────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   MySQL数据库   │    │   Redis缓存     │    │   文件存储      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### 4.3 数据库设计

#### 4.3.1 用户表 (users)
```sql
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  phone VARCHAR(20) UNIQUE NOT NULL,
  name VARCHAR(50) NOT NULL,
  email VARCHAR(100),
  avatar VARCHAR(255),
  role ENUM('user', 'admin', 'staff') DEFAULT 'user',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

#### 4.3.2 活动表 (events)
```sql
CREATE TABLE events (
  id INT PRIMARY KEY AUTO_INCREMENT,
  title VARCHAR(200) NOT NULL,
  description TEXT,
  start_time DATETIME NOT NULL,
  end_time DATETIME NOT NULL,
  location VARCHAR(200) NOT NULL,
  max_participants INT DEFAULT 0,
  poster_url VARCHAR(255),
  status ENUM('draft', 'published', 'cancelled', 'ended') DEFAULT 'draft',
  created_by INT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (created_by) REFERENCES users(id)
);
```

#### 4.3.3 报名表 (registrations)
```sql
CREATE TABLE registrations (
  id INT PRIMARY KEY AUTO_INCREMENT,
  event_id INT NOT NULL,
  user_id INT NOT NULL,
  status ENUM('pending', 'approved', 'rejected') DEFAULT 'pending',
  registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (event_id) REFERENCES events(id),
  FOREIGN KEY (user_id) REFERENCES users(id),
  UNIQUE KEY unique_registration (event_id, user_id)
);
```

#### 4.3.4 签到表 (checkins)
```sql
CREATE TABLE checkins (
  id INT PRIMARY KEY AUTO_INCREMENT,
  registration_id INT NOT NULL,
  checkin_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  checkin_method ENUM('qr_code', 'phone', 'id_card') NOT NULL,
  FOREIGN KEY (registration_id) REFERENCES registrations(id)
);
```

## 5. 界面设计

### 5.1 用户端界面
- **首页**：活动列表展示
- **活动详情**：活动信息、报名按钮
- **个人中心**：我的报名、个人信息
- **报名页面**：报名表单填写

### 5.2 管理端界面
- **仪表盘**：数据概览
- **活动管理**：活动列表、创建/编辑活动
- **报名管理**：报名列表、审核管理
- **签到管理**：签到统计、现场签到
- **用户管理**：用户列表、权限管理

### 5.3 移动端界面
- **活动列表**：移动端优化的活动展示
- **报名页面**：简化的报名流程
- **签到页面**：扫码签到界面

## 6. 开发计划

### 6.1 第一阶段（2周）
- 用户注册登录功能
- 基础活动管理功能
- 简单的报名功能

### 6.2 第二阶段（2周）
- 签到管理功能
- 数据统计功能
- 移动端适配

### 6.3 第三阶段（1周）
- 系统优化
- 测试和部署
- 文档完善

## 7. 风险评估

### 7.1 技术风险
- 高并发处理能力
- 数据安全性保障
- 系统稳定性

### 7.2 业务风险
- 用户接受度
- 功能复杂度控制
- 需求变更管理

### 7.3 风险应对
- 采用成熟的技术栈
- 分阶段开发降低风险
- 充分的测试验证

## 8. 成功指标

### 8.1 技术指标
- 系统响应时间 < 2秒
- 系统可用性 > 99.5%
- 用户满意度 > 4.5分

### 8.2 业务指标
- 活动报名转化率 > 80%
- 签到完成率 > 95%
- 用户活跃度提升 > 30%

## 9. 附录

### 9.1 术语定义
- **沙龙**：线下交流活动
- **签到**：参与者到场确认
- **报名**：参与者申请参加活动

### 9.2 参考文档
- 系统设计文档
- 数据库设计文档
- 接口设计文档
- 测试用例文档

---

**文档版本**：v1.0  
**创建日期**：2024年10月21日  
**最后更新**：2024年10月21日  
**文档状态**：初稿
