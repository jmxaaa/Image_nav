# Go2 长距离导航改进 · qwer10029

本分支基于助教仓库的 `de36403`。默认运行原版时序策略和 1 Hz 视觉更新，使用原版 EKF，关闭重锚定。[推荐配置](config/recommended.json) 启用几何路径跟踪、2 Hz 视觉更新和实验版重锚定，保留原版 EKF 噪声参数。

## 快速验证

按 [Docker 环境说明](DOCKER.md) 构建并启动服务。首次运行需等待 CUDA 扩展编译完成。以下命令在检出目录的另一个终端运行。

```bash
docker compose exec -T sim bash scripts/python.sh -m go2_gs_image_nav.gsnav.cli check
docker compose exec -T sim bash scripts/run_go2_sim.sh --headless --case 0
docker compose exec -T sim bash scripts/run_go2_sim.sh --headless --case 0 --config config/recommended.json
```

在已配置依赖的原生 Linux 环境中，检出目录应命名为 `go2_gs_image_nav`，直接执行上面从 `bash` 开始的命令。图形演示可在空闲的 6080 端口上运行 `docker compose run --rm --service-ports sim --config config/recommended.json --start`，浏览器访问 http://localhost:6080/ 。

## 个人实现

- **几何路径跟踪**。在 [导航器](gsnav/navigator.py) 中将已有的 `RouteFollower` 接入图像目标导航。目标照片和实时观测仍用于定位，几何后端直接根据估计位姿跟踪全局路线，跳过时序网络的动作预测。该模式下 GUI 子目标图为空。
- **位姿估计**。在 [PoseTracker](navigator.py) 中拆分 `ekf.mode` 和 `ekf.reanchor`。调参版同时改变平移、偏航过程噪声和缺省测量噪声。实验版重锚定在连续至少三次创新门限拒绝且当前测量有至少 25 个内点时，用传播到当前时刻的视觉位姿及测量协方差恢复滤波。误匹配重复出现时仍可能发生错误重置。
- **实验与复现**。加入 Docker 环境、固定任务和种子的批量评测、结果汇总及逐回合归档。[复现命令](EXPERIMENTS.md)覆盖后端对照、组件消融及候选验证。

## 如何解读结果

| 同组比较 | 任务与种子 | 控制器到达且真实剩余距离 ≤ 0.35 m |
| --- | --- | --- |
| 原版定位下，时序策略 → 几何跟踪 | seed7，36 条 × 3 | 48/108 → 73/108 |
| 几何跟踪、原版 EKF、1 Hz，重锚定关 → 开 | seed13，24 条 × 2 | 29/48 → 42/48 |
| 推荐配置 | seed21，36 条 × 3 | 93/108，长路线 34/36 |

推荐配置在 0.22 m 严格标准下为 39/108。单一走廊地图、相同路线的多种子重复和候选复用验证集限制了结果的推广范围。跨行的成功率来自不同任务集。典型失败包括首次目标关联被拒绝，以及估计位置已到达但真实位置仍超出目标半径。详见[完整分析](experiment_results/analysis/README.md)。

12 月 13 日在 RTX 4060 Laptop GPU 上复测，原版与推荐配置的 case 0 均到达，真实剩余分别为 0.161 m、0.060 m。推荐配置在 seed21 的 long-00（传感器种子 101，规划距离 8.15 m）用时 25.2 s，真实剩余 0.213 m。三次均无接触或跌倒。表格中的批量结果来自 12 月 5 日的归档。

[后续诊断版重锚定](https://github.com/KASAKIza/Image_nav/pull/2)额外检查连续测量的一致性与跳变幅度，单独在组员的诊断分支上验证。本分支使用与归档实验对应的触发规则。
