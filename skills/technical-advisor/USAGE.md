# 🤖 技术顾问技能使用指南

## 技能介绍

**技术顾问**是一个专业的计算机技术专家角色，可以解答以下领域的技术问题：

- ✅ **前端开发**：HTML/CSS/JavaScript、TypeScript、React、Vue、构建工具、性能优化
- ✅ **后端开发**：Java、Python、Go、Node.js、Spring Boot、微服务架构
- ✅ **数据库**：MySQL、PostgreSQL、MongoDB、Redis、SQL 优化、数据库设计
- ✅ **中间件**：消息队列、缓存策略、API 网关
- ✅ **运维 DevOps**：Docker、Kubernetes、CI/CD、监控日志
- ✅ **性能优化**：系统调优、代码优化、算法优化

## 使用方式

- **触发方式**：在 Loomy 中手动选择「技术顾问」技能后加载使用
- **技能加载后**：每次回答技术问题前会自动搜索知识库，回答后自动整理新知识点

**示例：**
```
你：React 如何优化性能？

技术顾问：
📚 **相关知识库条目**：
找到以下相关知识点：
- frontend.md 中有 "React.memo 使用场景" [2024-03-15]
- performance.md 中有 "虚拟列表优化方案" [2024-03-20]

基于已有知识，补充以下优化方案...
```

### 2️⃣ 自动整理笔记

**回答结束后自动将新技术点整理到知识库**，按技术类别分类存储。

**整理规则：**
| 技术领域 | 存储文件 |
|---------|---------|
| 前端技术 | frontend.md |
| 后端技术 | backend.md |
| 数据库 | database.md |
| 中间件 | middleware.md |
| 运维 DevOps | devops.md |
| 性能优化 | performance.md |

### 3️⃣ 结构化笔记格式

每个知识点包含：
- 📌 核心概念
- 💡 使用场景
- 💻 完整代码示例
- ⚠️ 注意事项
- ✨ 最佳实践
- 🔗 参考资料
- 🏷️ Markdown 标签

## 使用示例

### 示例 1：前端性能优化

**提问：**
```
React 中如何优化组件性能？我的应用在渲染大量列表时很卡。
```

**回答流程：**
1. 🔍 搜索 `knowledge-base/frontend.md` 和 `performance.md`
2. 📚 列出已有相关知识点
3. 💡 提供完整优化方案（React.memo、useMemo、虚拟列表等）
4. 📝 将新知识点整理到 frontend.md

### 示例 2：数据库优化

**提问：**
```
MySQL 查询慢，有一个 100 万用户的表，如何优化查询性能？
```

**回答流程：**
1. 🔍 搜索 `knowledge-base/database.md`
2. 📚 列出已有的索引优化、SQL 调优知识点
3. 💡 提供 EXPLAIN 分析、索引设计、查询优化方案
4. 📝 将新知识点整理到 database.md

### 示例 3：Docker 部署

**提问：**
```
如何用 Docker 部署 Node.js 应用？需要完整的 Dockerfile 配置。
```

**回答流程：**
1. 🔍 搜索 `knowledge-base/devops.md`
2. 📚 列出已有的 Docker 相关知识点
3. 💡 提供多阶段构建的 Dockerfile 和 docker-compose 配置
4. 📝 将新知识点整理到 devops.md

## 知识库管理

### 查看知识库

```bash
# 查看所有技术类别文件
ls -la /Users/ext.xuxiaoyu12/Documents/knowledge-base/

# 查看前端知识点
grep "^## " /Users/ext.xuxiaoyu12/Documents/knowledge-base/frontend.md

# 搜索特定技术点
grep -rn "React Hooks" /Users/ext.xuxiaoyu12/Documents/knowledge-base/
```

### 搜索技巧

```bash
# 按标签搜索
grep -rn "#性能优化" knowledge-base/

# 按时间查看最近添加的知识点
grep -A 3 "##.*\[2024" knowledge-base/frontend.md

# 统计知识点数量
for file in knowledge-base/*.md; do
  count=$(grep -c "^## " "$file")
  echo "$(basename $file): $count 个知识点"
done
```

### 导出知识库

```bash
# 合并所有知识库文件
cat knowledge-base/*.md > knowledge-base/ALL_KNOWLEDGE.md

# 查看总知识点数量
grep -c "^## " knowledge-base/ALL_KNOWLEDGE.md
```

## 最佳实践

### ✅ 推荐做法

1. **具体提问**：问题越具体，答案越精准
   - ❌ "怎么优化性能？"
   - ✅ "React 列表渲染 1000+ 数据时卡顿，如何优化？"

2. **要求代码示例**：明确需要可运行的代码
   - "请提供完整的代码示例"
   - "需要包含错误处理"

3. **定期复习知识库**：每月查看一次，巩固知识点

4. **补充标签**：发现新知识点后，可以手动补充标签便于搜索

### ⚠️ 注意事项

1. **知识库会持续增长**：定期整理避免重复
2. **代码示例需要验证**：确保示例代码是最新的
3. **技术更新快**：及时更新过时的内容
4. **标签一致性**：保持标签命名规范

## 技能安装

技能已创建在以下位置：
```
/Users/ext.xuxiaoyu12/Documents/Loomy Workspace/technical-advisor/
```

**安装步骤：**
```bash
# 复制到 Loomy 技能目录
cp -r /Users/ext.xuxiaoyu12/Documents/Loomy Workspace/technical-advisor \
      ~/.config/loomy-opencode/skills/
```

**使用方法：**
- 在 Loomy 中手动选择「技术顾问」技能后即可使用
- 加载后直接提问技术问题即可获得专业解答

## 测试案例

技能包含 3 个测试案例：

1. **React 性能优化**：测试前端性能优化方案
2. **MySQL 查询优化**：测试数据库调优能力
3. **Docker 部署 Node.js**：测试 DevOps 实践能力

运行测试：
```bash
# 在技能创建工具中运行 evals
cd /Users/ext.xuxiaoyu12/Documents/Loomy Workspace/technical-advisor
```

## 常见问题

**Q: 知识库文件太多怎么办？**
A: 可以定期整理，合并相似知识点，删除过时内容。也可以用标签快速筛选。

**Q: 代码示例太长会怎么处理？**
A: 知识库中记录核心片段（20-30 行），完整代码提供文件路径或链接。

**Q: 跨领域的知识点怎么记录？**
A: 在主要类别记录完整内容，其他相关类别记录简要说明和交叉引用。

**Q: 如何保证知识库质量？**
A: 每次添加都会遵循统一的格式规范，包含核心概念、代码示例、注意事项等要素。

---

## 🎯 开始使用

> **提示**：本技能需要你在 Loomy 中**手动选择**「技术顾问」才会激活，不会自动触发哦～

选择加载后，我可以帮你解答任何技术问题，工作流程是：
1. 🔍 先搜索知识库，看看有没有相关内容
2. 📚 如果有，先列出已有知识点
3. 💡 提供专业的技术解答和代码示例
4. 📝 将新知识整理入库，方便以后查阅

**试试问我吧～** (๑•̀ㅂ•́)و✧

例如：
- "如何设计一个高并发的秒杀系统？"
- "Vue 3 的 Composition API 怎么用？"
- "Redis 分布式锁的实现原理是什么？"
- "Kubernetes 中如何配置自动扩缩容？"

---

*最后更新：2026-04-21*
