# LEDE-ZTE

GitHub Actions 云端编译仓库，用于构建 [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede) 中 **ZTE ZX279133 / ZX279132** 系列全部机型的 OpenWrt/LEDE 固件，并把编译产物以 Release 形式发布到本仓库。

## 支持的机型（共 16 个）

| 品牌 / 型号 | Profile |
| --- | --- |
| 星网锐捷 SG350H | `star_sg350h` |
| 星网锐捷 HX5-9saLite | `cmdc_hx5-9salite` |
| 中兴 SR1010 | `zte_zxslc-sr1010` |
| 中兴 SR1010 Max | `zte_zxslc-sr1010-max` |
| 中兴 F7005MV3 | `zte_f7005mv3` |
| 中兴 F7005TV3 | `zte_f7005tv3` |
| 中兴 F7015TV3 | `zte_f7015tv3` |
| 中兴 F7015UV3B | `zte_f7015uv3b` |
| 中兴 F7615MV3 | `zte_f7615mv3` |
| 中兴 F7615UV3B | `zte_f7615uv3b` |
| 中兴 G7615 | `zte_g7615` |
| 中兴 G7615AV5 | `zte_g7615av5` |
| 中兴 G7615V2 | `zte_g7615v2` |
| 中兴 G7715V5 | `zte_g7715v5` |
| 创维 SK-D840N | `skyworth_sk-d840n` |
| 创维 SK-D849N-CU | `skyworth_sk-d849n-cu` |

## 如何编译

两种方式都会触发云编译：

1. 向 `main` 分支推送任意提交（如更新源码版本 `UPSTREAM_REF`）；
2. 在仓库 **Actions** 页面选择 `Build all ZTE ZX279133 firmware`，点击 **Run workflow**。

编译流程：检出上游 coolsnowwolf/lede 源码 → 安装依赖与 feeds → 生成全 profile 配置 → 下载源码 → 一次性编译全部机型（每个机型独立 rootfs）→ 校验镜像与软件包清单 → 发布 Release。

## 获取固件

编译成功后，固件会发布在本仓库的 **Releases** 页面。每个机型包含：

- `*-squashfs-sysupgrade.bin`：可刷入的正式固件（部分 RAM-only 机型只有 initramfs）；
- `*-initramfs.itb`：内存启动镜像；
- `*.manifest`：该机型的软件包清单；
- `sha256sums`：全部文件的 SHA-256 校验和。

刷机前请按你的**具体机型和闪存布局**选择对应镜像，并备份原厂分区。

## 定制

编辑 `.github/workflows/build-zte.yml` 顶部的 `env`：

- `UPSTREAM_REPO` / `UPSTREAM_REF`：固件源码仓库与分支（默认 `coolsnowwolf/lede` 的 `master`）。

编译配置集中在 `Configure and check all ZTE profiles` 步骤的 `options` 数组中，可按需增删软件包或启用多 profile 选项。
