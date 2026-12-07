---
orphan: true
---

# Intel XPU CI 测试方案摘要

## 目标与资源

- **以 C++、Python 单测和轻量组件集成为主，仅保留两个model-level E2E测试。**
- 资源提供两种 proposal，见下节；**Proposal 1：首期两个双卡 runner（共四卡）后按需规划增至八卡；Proposal 2: Kubernetes 动态分配八卡**。
- 现有 C++ 测试程序混合了单卡与双卡用例，core 在一个 job 内集中、顺序执行，不为调度而强拆测试。
- 不包含 RDMA、跨节点、GDS，以及超过两张卡的 EP 测试。

## 资源方案

| 方案 | 配置与执行方式 | 优势 | 代价与限制 |
|---|---|---|---|
| **Proposal 1：固定 runner，按需扩容** | 首期两个双卡 runner，每个独占两张同机 B60，最多两个 job 并行。后期增设四卡或单卡runner，实现不同需求，总共八卡 | 接近现有 ROCm 等固定硬件分配方式，接入和维护成本低 | 单卡阶段仍占双卡配额；两个 runner 都忙时仍需排队。后续根据排队时间、测试耗时及需求增加单卡、双卡或更大 runner，并配置对应 label |
| **Proposal 2：Kubernetes 动态分配** | GitHub Actions 通过 `kubectl` 提交 Kubernetes Job，由 scheduler 与 Intel GPU device plugin 按请求分配设备 | 减少固定配额闲置，通过独占分配避免 job 重复占用同一卡；后续增加四卡及以上测试可自动支持，无需规划 | 与 Mooncake 当前主流固定 runner / profile 方式不同；需维护集群、GPU 插件、权限、镜像、结果回传和取消清理，且需验证 IPC/P2P、io_uring 及模型存储兼容性 |

- Proposal 1 的两个 runner 必须使用互不重叠的设备集合；同机部署还需隔离进程、端口和临时目录。资源锁按 runner / 设备集合设置，不能用一个全局锁把两个 runner 串行化。
- Proposal 2 中，`kubectl` 只是提交入口，实际调度由 Kubernetes 完成；需验证 B60 插件的资源计数与隔离，并确保测试只访问获分配设备，不在同一设备集合上混跑固定 runner 任务。
- **动态分配不等于无需排队**：资源不足或同节点没有两张空闲卡时仍会 Pending。若要减少双卡任务被单卡任务挤占，仍需预留容量或规划队列/优先级；若要求不抢占运行中任务，应禁用抢占策略。


## 要接入的测试


| 测试类别与入口 | 主要覆盖内容 | 用卡数及附加资源 | 预期触发频率 |
|---|---|---|---|
| CPU侧 C++ / Python UT | 可脱离设备验证的配置、路由策略、参数校验与错误处理；复用或按需补充 | 0；hosted CPU runner | 每次相关 PR 更新、main push；nightly |
| XPU 构建与 wheel 检查 | 编译、打包、干净环境安装、native 扩展加载、打包的 master 启动检查 | 0；oneAPI 编译环境及匹配的运行时 | 每次相关 PR 更新、main push；nightly |
| C++ platform / transport | USM 分配和指针识别、H2D/D2H/D2D、偏移访问、注册与生命周期、跨卡复制 | 2; 单卡用例 1，双卡用例 2 | maintainer触发；nightly |
| C++ engine / IPC | 选路、TCP staging、IPC、失败回退、io_uring 文件读写；含真实跨进程验证 | 2; 单卡用例 1，双卡用例 2；IPC 权限和 io_uring 支持 | maintainer触发；nightly |
| C++ Store 组件集成 | foreign USM buffer 经 Store 写入、读回，验证字节一致 | 1；轻量本地 master | maintainer触发；nightly |
| Python UT / Store 组件集成 | 绑定层参数、异常与返回值、tensor/buffer 生命周期；PyTorch XPU tensor 注册及 Store put/get | 1；XPU PyTorch；Store 用例需本地 master | maintainer触发；nightly |
| Python EP 组件集成 | 合成激活与路由数据的 native dispatch/combine、BF16/FP8、空 token、交叠与跨 stream 正确性 |  2；XPU PyTorch 及分布式运行环境；不加载模型 | maintainer触发；nightly |
| 单实例 vLLM Store E2E | 保存 KV 后从 Store 加载，检查真实 save/load 指标、失败数与生成结果 | 1；一个 vLLM 实例、固定小模型、本地 master | 每晚一次；可手动重跑，不进入 PR core |
| 双卡 vLLM PD E2E | 独立 prefill/producer 与 decode/consumer，经 TCP 交接 KV，检查 key 和生成结果 | 2，每个角色一卡；两个 vLLM 实例、固定小模型、本地 master | **每晚一次**；可手动重跑，不进入 PR core |

已有入口：

- C++：[TENT XPU 测试](../../../mooncake-transfer-engine/tent/tests/CMakeLists.txt)；
  [Store XPU roundtrip](../../../mooncake-store/tests/pybind_client_test.cpp)
  中的 `RealClientTest.XpuDeviceBufferPutGetRoundTrips`。
- Python：[Store XPU 用例](../../../mooncake-wheel/tests/test_put_get_tensor.py)
  中的 `test_xpu_local_copy_paths`；
  [EP 正确性脚本](../../../python/tests/ep/test_mooncake_ep_xpu.py)。
- 应用：[单实例 Store smoke](../../../scripts/xpu/vllm_store_smoke.py)、
  [双卡 PD smoke](../../../scripts/xpu/vllm_store_pd_smoke.py)。


## 触发与执行方式

```text
相关 PR 更新 / main push
  -> CPU runner：构建、CPU侧 UT、wheel 检查

维护者给 PR 添加 run-xpu-ci，或手动选择版本
  -> 固定被测 SHA，准备对应 wheel 和 C++ 测试产物
  -> 双卡 runner：一个 core job 顺序执行 C++、Store Python、EP 测试

Nightly（硬件测试启用后，每晚）
  -> 扩展 core job
  -> 独立应用 job：单实例 vLLM smoke -> 双卡 PD smoke
```


## 与 ROCm 当前 CI 的对比

以下比较的是 **XPU 拟定方案**与**仓库现有 ROCm CI**，不是两者都已实现。

| 维度 | ROCm 当前做法 | XPU 本方案 |
|---|---|---|
| 构建与打包 | Hosted runner 构建 wheel，无需 GPU | 沿用；额外准备 core 所需 C++ 测试产物 |
| C++ 硬件测试 | 已有 HIP transport、ROCm platform 等用例，但专用 CI 关闭 `BUILD_UNIT_TESTS`，未执行这些测试 | 将 platform、transport、engine、IPC、Store 纳入 core |
| Python 底层测试 | 已有 HIP transfer Python 用例，但当前 ROCm 硬件 workflow 未直接调用 | 接入 Store tensor/API、EP 合成数据验证，并按需补 UT |
| 硬件应用测试 | 主要运行 SGLang HiCache、SGLang PD/EPD、vLLM PD | 仅保留单实例 vLLM Store 与双卡 PD，放 nightly |
| 模型依赖 | 硬件应用 suite 需要模型环境 | core 不加载模型；只有应用 E2E 需要模型 |
| 硬件分配 | 固定 `core-4gpu` profile，双节点应用脚本显式设置卡号与 TP；整组资源串行复用 | Proposal 1：两个双卡 runner，job 间最多两路并行、job 内顺序执行；Proposal 2：Kubernetes 按 job 需求分配 |
| 触发 | PR 的 `run-e2e-ci` / 手动入口；nightly 硬件测试可配置启用 | 延用，PR label / 手动入口；nightly配置运行 core 与两项应用 E2E |


**最终原则：应用 E2E 发现问题后，优先在最低可行层补充 C++ / Python 回归测试，
而不是仅增加一个昂贵的模型场景来防止复发。**
