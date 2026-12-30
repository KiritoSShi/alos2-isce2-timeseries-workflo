# 230505–240126 全幅三窗口 POT

把本代码包内的 `.py`、`.slurm`、`.sh` 文件复制到：

```bash
/work/home/panada/insar/proc/126-740-RU2_7-20230505-240126
```

本配置固定使用：

- 参考日期：`230505`
- 辅助日期：`240126`
- 全带宽初配准 SLC：`dates_resampled/*/f1_0740/s1/*.slc`
- 窗口：`64×64`、`96×96`、`128×128`
- 半搜索范围：距离向和方位向均为 `16` 个原始 SLC 像元
- 匹配中心间距：距离向和方位向均为 `8` 个原始 SLC 像元
- 陆地：WBD 值严格等于 `0`，且最大窗口支撑区陆地比例不低于 `0.80`
- 距离向像元：`1.4304222392897463 m`（斜距）
- 方位向像元：`2.13232498588031 m`（地面方位向）

## 提交

```bash
cd /work/home/panada/insar/proc/126-740-RU2_7-20230505-240126
chmod +x submit_pot_fullscene.sh
nohup bash submit_pot_fullscene.sh > submit_pot_fullscene.log 2>&1 &
tail -f submit_pot_fullscene.log
```

脚本先建立统一网格和任务清单。考虑到集群曾出现 QOS submit quota，2208 个任务按每批 19 个 array 元素依次提交；一批成功后才提交下一批。全部匹配块完成后，再提交两个单视幅度任务和拼接任务。

## 监控

```bash
squeue -u panada
tail -f pot_logs/tile_JOBID_TASKID.log
```

若部分 array task 因节点问题失败，可只重投失败的 task；已经存在的 `.npz` 块会自动跳过。

## 输出

根目录：

```text
pot_fullscene_230505-240126/
```

主要内容：

```text
amplitude/230505_singlelook_amplitude.tif
amplitude/240126_singlelook_amplitude.tif
common/common_land_mask.tif
common/land_fraction_max_support.tif
common/center_latitude.tif
common/center_longitude.tif
W064/
W096/
W128/
processing_summary.json
```

每个 `Wxxx` 包含原始距离/方位偏移、米制版本、SNR、三项 Ampcor 协方差、最终有效掩膜及筛选平滑后的偏移场。所有偏移 TIFF 的像元中心坐标均是原始单视 SLC 雷达像元坐标。

每个浮点产品旁边还有 `*.geoloc.vrt`。需要生成 EPSG:4326 北向上产品时，例如：

```bash
gdalwarp -geoloc -t_srs EPSG:4326 \
  -r bilinear -dstnodata -9999 \
  pot_fullscene_230505-240126/W128/range_offset_filtered_px.geoloc.vrt \
  pot_fullscene_230505-240126/W128/range_offset_filtered_px_geo.tif
```

原始偏移定义为“辅助影像对应位置减参考影像位置”；正距离向为列号增大，正方位向为行号增大。

ISCE2 DenseAmpcor 原生提供 SNR 和三项相关峰协方差，但不提供第二相关峰值，因此本流程没有伪造 peak-ratio/uniqueness。质量筛选使用相同的 SNR 阈值、搜索范围约束、局部趋势离群阈值和平滑参数。

