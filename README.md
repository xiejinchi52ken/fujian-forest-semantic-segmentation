# 福建山区森林语义分割实验（Sentinel-2 + GLC_FCS10 弱参考标签）

私有科研仓库（`xiejinchi52ken/fujian-forest-semantic-segmentation`）。本仓库汇总福建山区三窗口（NP/SM/LY）森林语义分割实验的**代码、配置、空间划分、冻结结果、人工核验/影像数据集与论文材料**。为便于一次完整下载，全部内容以约 10 个归档包存于 `archives/`，并附 `DATA_INVENTORY.md`、`SHA256SUMS.txt`。

## 下载与解压
- 每个 zip 内已保留原目录层级（如 `datasets/...`、`src/...`、`paper/...`）；下载后分别解压到同名根目录即可合并成完整工程。
- 归档包（约 200 MB，均 <100 MB/文件，GitHub 无需 LFS）：
  - `archives/01_code_configs_splits_results_scripts.zip`：`src/`（训练/推理/评估/统计脚本）、`configs/`、`splits/`（146块划分、1,400 patch 清单、E4 90对）、`manifests/`、`results/`（冻结 CSV/表图）、`refs/`、`logs/`、`drafts/`、`prompts/`、`figures/`、`scripts/`。
  - `archives/02_paper_materials.zip`：论文 Word 两版（校对版含作者信息占位、盲审版）、校对版 PDF 预览、Carbon 源稿/自检、图表、提交说明与 Word 生成/公式补丁脚本。
  - `archives/03_evidence_bundle_final_20261226.tar.gz` + `.sha256`：最终证据归档（5.36 MB，510 文件，SHA256 见文件）。
          - `archives/08_dataset_e4_realcloud_review.zip`：E4 真实多云 18 对目检三联图（真实晴空/真实多云/SCL 掩膜）、`review_sheet_已完成.csv`（16 accept/2 reject）、`realcloud_pairs_最终90对.csv`。
  - `archives/09_dataset_annotation_2019.zip`：2019 初筛与 test-core 候选表。
  - `archives/10_evaluation_inputs.zip`：2023/2019 独立点评估输入表。
- `DATA_INVENTORY.md`：每个归档的文件数、字节数、SHA256；`SHA256SUMS.txt`：校验命令用清单。


> **分卷归档说明**：`04_dataset_field_survey_2019_raw.part01.zip`…、`05_dataset_validation_2023_new_points.part*.zip`、`06_dataset_annotation_2023_new_points.part*.zip`、`07_dataset_validation_2019_stable_points.part*.zip` 是因 GitHub API 单次写入限制而按原文件列表切分的独立 zip（每个约 ≤8 MB，无重复/无遗漏）；**请把同一数据集的所有 part 下载后解压到同一个根目录**即恢复原始目录层级。其余 `01/02/03/08/09/10` 为完整单包。

## 核心数据与结果摘要（完整版见归档内冻结 CSV；两套口径严禁相减）
- 三窗口：NP 约 21,341 km²、SM 约 14,526 km²、LY 约 9,754 km²（search_bbox 检索矩形，非官方省界）；GLC_FCS10 2023：0 非森林 / 1 针叶（71/72/81/82）/ 2 阔叶（51/52/61/62），91/92/150/181/185/0 忽略；三窗口针叶仅约 0.6% 像元。
- 空间块：146 个 20 km 块（四边内缩 500 m；块间≥1 km 缓冲），train/val/test=88/30/28；1,400 patch（1000/200/200；test 25 个独立块）；256×256、10 m、EPSG:32650；晴空单景 SCL 云+云影<0.05、覆盖≥80%。
- 输入 17 通道：10 个 Sentinel-2 L2A 反射率波段（B02–B12）+ 3 个植被指数（NDVI/EVI/NDMI）+ 4 个 Copernicus GLO-30 地形（elev/slope/sin_aspect/cos_aspect）；C10/C13/C14/C17 消融；训练集清晰像元标准化（ddof=0）。
- 模型：U-Net/ResNet34、DeepLabV3+/ResNet34、SegFormer/mit_b2；3 seeds{42,43,44}；E2 三架构 C17 ×3=9 权重；E3 U-Net C10/C13/C14 ×3=9 权重（C17 复用 E2）；RF 300 树 ×3 seeds（每类 50,000 像元，共 150,000）；损失 0.5×类加权 CE + 0.5×Dice。
- **产品一致性（相对 GLC_FCS10 参考产品，非独立真值精度；晴空 test 200 patch/25 块，3-seed 均值±SD）**：U-Net C17 mIoU 0.5929±0.0020（最高；OA 0.9469）；SegFormer C17 0.5902±0.0017；DeepLabV3+ C17 0.5735±0.0039；RF 0.4989±0.0001（OA 0.8289）。E3 C10/C13/C14/C17 mIoU 0.5907/0.5913/0.5909/0.5929。
- **真实多云 E4（最终 90/93 对；light29/medium31/heavy30；93−1自动质检−2目检=90）**：overall full mIoU 晴空→有云保持率：U-Net C17 0.5576→0.4130（74.07%）；SegFormer 0.5578→0.4623（82.88%）；DeepLabV3+ 0.5391→0.4147（76.92%）；C14(+DEM) 0.5549→0.4376（78.86%）。U-Net 分档保持率 light 82.68%、medium 75.91%、heavy 67.67%。
- **人工独立点条件真实精度（另一口径）**：2023 新点 171（0/1/2/uncertain=48/51/55/17；确定154、模型可评估147，GLC n=154）：RF 最好 OA 0.4898、macro-F1 0.4622、mIoU 0.3141、κ 0.2305；GLC 原产品 0.4675（拒判0、覆盖100%）；E2 U-Net 0.4354/SegFormer 0.4286/DeepLabV3+ 0.4490；深模几乎不识别针叶。2019 tier1（核验101、模型96、GLC101）：RF OA 0.5312（唯一 Holm 显著优于 U-Net，p_holm=0.00105）；GLC 0.3069；深模 0.3229–0.3333；tier2（16/15）仅敏感性；tier3 剔除9。
- 关键限制：更正共识标签非独立盲判（初版独立 5 类 κ=0.363/三类67点 κ=0.385；更正 90/90 一致 κ=1.000 仅共识）；GLC 弱标签针叶仅约 0.6%、866/899（96.3%）竹/混交归阔叶；产品一致性≠真实精度；E4 不是云下真实精度/不宣称抗云；三窗口非官方省界；DEM 为 DSM、无 GEE。
- 数据来源：GLC_FCS10 2023 Zenodo record 14729665（两包 MD5 e07350432684b06bb7aacc9d58907827 / 124483de40b0198ae19d2e0213550c20）；Sentinel-2 L2A：Element84 Earth Search STAC/sentinel-cogs COG；DEM：Copernicus GLO-30；Wayback 目视核验 release 11351（2019-10-09）/47963（2023-06-29）。2019 实地调查原始资料与照片仅限项目内部科研使用，遵循原项目授权与隐私要求。

## EBS 大文件（已上传 GitHub Release，2026-12-27 更新）
- Release 页面：https://github.com/xiejinchi52ken/fujian-forest-semantic-segmentation/releases/tag/ebs-training-artifacts-20261226
- 共 **64 个资产、6,547,880,240 B（约 6.10 GiB）**：18 个训练好的 `best.pt`（E2 三架构 C17×3 seeds + E3 U-Net C10/C13/C14×3 seeds）；3 个 RF `model.joblib`（s42/s43/s44，各约 1.18 GB）+ `rf_train_X/y/keys` + 重要性/混淆矩阵；GLC_FCS10 原始 4 个 TIFF + Copernicus DEM 原始 15 个 TIFF（约 1.20 GB）；`docs/` 与最终证据包 `evidence_bundle_final_20261226.tar.gz`。
- 资产名规则：相对 EBS 目录 `/home/ubuntu/fujian_forest_evidence_20261226` 的路径把 `/` 换成 `__`（例如 `models_best__runs__E2__unet__C17__s42__best.pt`、`models_rf__s42__model.joblib`、`data_backup__glc__GLC_FCS10_2023_E115N30.tif`、`docs__annotation_protocol.md`）。还原路径用仓库根 `EBS_RELEASE_MANIFEST.json`（含 name/原相对路径 rel/size/asset id/URL）。
- 上传完成后已对 GPU 实例 `i-0ca0077db5dc46ad5` 执行 OS 关机（`sudo poweroff`，EBS 卷保留）；本次数据已全部从 EBS 备份转到本仓库 Release 云端副本。
- 训练期临时缓存（`data/cache` 1,400 patch 张量、`data/e4_cache` npz 等）不在 EBS 备份中（NVMe 停机已清空），需按 `src/` 脚本与划分/清单重建；第三方参考论文 PDF 不在仓库内。
- 本地直连 GitHub Release CDN 速率受限（单流 ~20 KB/s、64 路并行 ~0.31 MB/s），因此本地磁盘目前未完整落盘 6.1 GiB；数据以本 Release 副本为准，可在网络条件好的环境直接下载或后续再同步。

## 复现入口
- 主要脚本：`src/`（训练/推理/评估/统计、`eval_points_*.py`、`eval2019_stats.py`、`make_tables.py`、`make_figures.py`、`make_fig4.py`、`screen_2019_s2.py`、`audit_2019_glc.py` 等）；论文 Word/公式/制图脚本在 `02_paper_materials.zip` 内 `paper/`。
- 权威状态与口径边界：`03_evidence_bundle...` 内 `docs/最新有效版本与剩余步骤_2026-12-26.md` 及归档内 README。
- 数据使用声明：本仓库为私有科研仓库；数据（尤其 2019 实地调查原始资料/照片、人工核验影像）请遵循原项目授权与隐私要求，未经作者许可不得公开再分发。

## 版本记录
- 2026-12-26/27 建仓；上次提交：初始 README（本提交为完整归档内容）。
- 待办：作者信息/基金/单位等 14 类占位；EBS 权重/GLC/DEM 大文件补传；最终投稿。
