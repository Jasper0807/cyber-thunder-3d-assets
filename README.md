# NEON THUNDER: CYBER APEX — 远程 3D 模型与音轨资产仓库

本仓库作为网页版 3D 赛博朋克雷霆战机 [cyber-thunder-3d](https://github.com/Jasper0807/cyber-thunder-3d) 的 **独立公开远程资产源**。  
游戏运行时通过 **jsDelivr CDN（主通道）+ GitHub Raw（备用通道）** 使用 `fetch(..., { cache: 'no-store' })` 按需流式拉取至易失运行内存，**不占用用户本地磁盘或浏览器离线存储（IndexedDB / CacheStorage）**。

## 目录结构

```text
├── assets-manifest.json          # 清单副本参考
├── models/
│   ├── ships/
│   │   ├── neon_falcon.glb       # 霓虹隼 MK-IV（已内置首版标准 GLB）
│   │   ├── iron_hammer.glb       # 铁幕重锤 TITAN
│   │   ├── ghost_wasp.glb        # 幽灵蜂 PHANTOM
│   │   └── wingman_drone.glb     # 3D 伴飞僚机
│   ├── enemies/
│   │   ├── wasp.glb              # 蜂刺截击机
│   │   ├── bastion.glb           # 壁垒护盾炮艇
│   │   ├── sniper.glb            # 幽影激光狙击机
│   │   └── seeker.glb            # 过载自爆无人机
│   └── bosses/
│       ├── colossus_k09.glb      # Ch.1 Boss 巨像哨兵 · K-09
│       ├── phantom_vx.glb        # Ch.2 Boss 幻影织网者 · VX
│       └── omega_core.glb        # Ch.3 Boss 天幕主脑 · OMEGA
└── audio/
    ├── bgm/                      # 可放入 neon_canyon.mp3, data_highway.mp3, omega_core.mp3, boss_theme.mp3
    └── sfx/                      # 可放入 laser.mp3, explosion.mp3（未上传时由 Web Audio Synthwave 兜底）
```

## 外部美术热替换规范（Blender / Maya）
只需用同名 `.glb` 覆盖对应路径并推送至 `main` 分支，游戏即可零代码改动热替换模型：

- **坐标系**：右手系，`+Y` 向上，玩家战机机头朝 `-Z`；敌机/Boss 面向 `+Z`。
- **材质规范**：标准 glTF PBR Metallic-Roughness，霓虹发光条请绘制在 `Emissive` 通道。
- **挂点命名协议（Empty / Sub-mesh Node Name）**：
  - `socket_muzzle_L` / `socket_muzzle_R` / `socket_muzzle_C`：武器发射原点
  - `socket_thruster_1`, `socket_thruster_2`：引擎推进尾焰点
  - `socket_wingman_L`, `socket_wingman_R`：伴飞僚机锚点
  - `overdrive_wings`：赛博超频暴走时自动展开的能量翼节点
  - `weakpoint_left_gun` / `weakpoint_right_pod` / `weakpoint_core`：Boss 可破坏独立弱点部位节点
