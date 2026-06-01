# BJTU 智慧食堂仿真系统

这是一个面向软件实训课程的大作业项目，用 Flask + SQLite + HTML/Tailwind 实现食堂运行状态仿真。

## 当前功能

- 实时展示窗口排队、餐桌占用、维护状态和统计指标
- 支持新增、删除食堂窗口
- 支持调节仿真参数：排队人数范围、窗口关闭概率、餐桌占用概率、维护概率、餐桌数量、刷新间隔
- 提供平峰、午餐高峰、晚高峰、极端拥堵、设备维护、空闲时段等预设场景
- 后端接口根据用户参数动态生成不同食堂状态

## 启动方式

```bash
cd css
python3 init_database.py
cd ..
.venv/bin/python css/server.py
```

如果本地还没有 `.venv`，先安装依赖：

```bash
python3 -m venv .venv
.venv/bin/pip install -r css/requirements.txt
```

启动后访问：

```text
http://localhost:8888
```
