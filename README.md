# Les-Miserables-echarts

基于 ECharts 的《悲惨世界》人物关系图示例。

## 功能特性

- 使用 ECharts `graph + force` 力引导布局
- 按类别 A~I 固定颜色显示节点
- 统一节点大小、浅灰色连线、黑色背景
- 关闭节点标签，保留图例与右下角标题 `Les Miserables`
- 支持鼠标悬浮高亮节点及关联边

## 运行方式

项目已内置本地数据文件 `data/les-miserables.json`，默认同源加载，不依赖跨域请求。

### 方式一：直接打开

直接在浏览器打开 `index.html`。

### 方式二：本地 HTTP 服务（推荐）

```bash
python -m http.server 8000
```

然后访问：

```text
http://localhost:8000
```

## 数据来源

- 本地文件：`data/les-miserables.json`
- 原始地址：https://echarts.apache.org/examples/data/asset/data/les-miserables.json
