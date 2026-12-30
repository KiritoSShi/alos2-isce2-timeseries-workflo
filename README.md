# ALOS-2 ISCE2 + POT + MintPy 可复用统一处理流程

本文档将已经实测跑通的 **ALOS-2 常规 InSAR / MintPy 时序流程**、**全幅多窗口 POT 形变获取流程** 与 **基于 POT 偏移的单次复数 SLC 精配准及干涉出图流程** 整合为一套可快速替换数据、支持批量部署的统一模板。以后换区域或换时间对时，按本文分叉执行，不要直接修改旧成功工程。

典型参考工程路径：
- 常规多期时序工程：`/work/home/panada/insar/proc/alos2_stack`
- 震前/震后无 POT 短基线对工程：`/work/home/panada/insar/proc/alos2_stack_NEW`
- 跨震 POT + 精配准工程：`/work/home/panada/insar/proc/126-740-RU2_7-20230505-240126`

---

## 目录

- [0. 整体流程分流：不进行 POT vs 进行 POT](#sec-0)
- [1. 工程和数据准备（两条路线共用）](#sec-1)
  - [1.1 新区域/新时间对需要改什么](#sec-1-1)
  - [1.2 新建工程，只复制流程文件](#sec-1-2)
  - [1.3 准备或确认数据、DEM、water mask](#sec-1-3)
  - [1.4 一键替换旧工程参数（升级版 `retarget_project.sh`）](#sec-1-4)
  - [1.5 检查替换结果](#sec-1-5)
  - [1.6 检查 `alosStack.xml` 并重新生成 `cmd`](#sec-1-6)
- [2. 常规处理步骤（含共同前置与【不进行 POT】路线 A）](#sec-2)
  - [2.1 先确认所有 Slurm 都在](#sec-2-1)
  - [2.2 阶段 0：读取数据，生成 `dates/` 与 `baseline/`（A/B 共用）](#sec-2-2)
  - [2.3 阶段 1：几何准备与初配准 SLC（A/B 共用）](#sec-2-3)
  - [2.4 阶段 2：干涉图、多视、几何多视（A/B 共用）](#sec-2-4)
  - [2.4.1 【路线 A1 终点】批量地理编码导出缠绕相位与单像元清晰相干图](#sec-2-4-1)
  - [2.5 【仅路线 A2】阶段 3：电离层估计与人工筛查](#sec-2-5)
  - [2.6 【仅路线 A2】阶段 4：应用电离层校正](#sec-2-6)
  - [2.7 【仅路线 A2】阶段 5：滤波、解缠、地理编码、MintPy](#sec-2-7)
- [3. 其它说明](#sec-3)
  - [3.1 water mask 与 DEM 阴影/叠掩掩膜怎么用](#sec-3-1)
  - [3.2 Slurm 核数、并发与磁盘配额](#sec-3-2)
  - [3.3 MintPy / QGIS 结果怎么看](#sec-3-3)
  - [3.4 哪些脚本保留但不作为主线](#sec-3-4)
  - [3.5 归档建议](#sec-3-5)
- [4. 包裹干涉相位、相干性与相位梯度说明](#sec-4)
- [5. 【路线 B1】全幅多窗口 POT 形变获取（单对与批量替换）](#sec-5)
  - [5.1 适用场景与核心约定](#sec-5-1)
  - [5.2 代码文件清单](#sec-5-2)
  - [5.3 快速替换参数与批量部署（`pot_pairs.tsv`）](#sec-5-3)
  - [5.4 提交、断点续跑与输出结果](#sec-5-4)
- [6. 【路线 B2】基于 POT 偏移的单次复数 SLC 精配准与干涉出图（批量通用版）](#sec-6)
  - [6.1 原理、映射公式与关键约束](#sec-6-1)
  - [6.2 代码文件清单](#sec-6-2)
  - [6.3 一键提交与自动串联（复用 `pot_pair_REF-SEC.conf`）](#sec-6-3)
  - [6.4 检验脚本与放行标准（残差路径测试 + 闭合测试）](#sec-6-4)
  - [6.5 输出文件清单与四窗口公平量化对比](#sec-6-5)

---

<a id="sec-0"></a>

## 0. 整体流程分流：不进行 POT vs 进行 POT

根据形变量级和研究目标，先确定走哪一条路线：

| 路线 | 适用场景 | 需执行的阶段 | 跳过/注意事项 |
|---|---|---|---|
| **路线 A1（不进行 POT，轻量出图）** | 震前/震后 14 天短基线对、只需未滤波差分缠绕相位图和相干图 | 第 1 节 → `2.2` 阶段 0 → `2.3` 阶段 1 → `2.4` 阶段 2 → `2.4.1` 批量导出 | **关闭 `-subband`（省 2/3 硬盘与耗时）**；跳过 `2.5–2.7` 和第 5–6 节 |
| **路线 A2（不进行 POT，完整时序）** | 常规慢速形变、需电离层校正 + 解缠 + MintPy 时序速度场 | 第 1 节 → `2.2` 阶段 0 → `2.3` 阶段 1 → `2.4` 阶段 2 → `2.5–2.7` 阶段 3–5 | **保留 `-subband`**；跳过第 5–6 节 |
| **路线 B（进行 POT 偏移 + POT 精配准）** | 跨震大位移（米级错位）、强变形滑坡、常规初配准失相干的像对 | 第 1 节 → `2.2` 阶段 0 → `2.3` 阶段 1 → `2.4` 阶段 2（获取 `rg_rect.off` 与 `8×12` 几何） → **第 5 节（B1：全幅多窗口 POT）** → **第 6 节（B2：POT 单次复数重采样 + 干涉/相干/梯度）** | **关闭 `-subband`**；跳过 `2.5–2.7`（如需电离层/解缠可再单独衔接） |

整体分叉示意：

```text
[共同前置：第 1 节准备 -> 2.2 阶段 0 (读数据) -> 2.3 阶段 1 (初配准/几何) -> 2.4 阶段 2 (rg_rect.off 与 8x12 几何)]
         │
         ├── 不做 POT ──┬── 只要相位图 + 相干图（震前/震后单对）──> [2.4.1 批量地理编码导出] -> 结束（路线 A1）
         │              └── 要电离层 + 解缠 + MintPy 时序 ────────> [2.5 阶段 3 -> 2.6 阶段 4 -> 2.7 阶段 5] -> 结束（路线 A2）
         │
         └── 要做 POT ────> [第 5 节 B1：pot_pairs.tsv 批量部署 -> 全幅多窗口 POT 形变获取]
                              └──> [第 6 节 B2：T0 复现门控 -> 单次复数重采样 -> 差分干涉/96视相干/复数相位梯度] -> 结束（路线 B）
```

> **重要概念区分（避免混淆 `NEW_REF`）**：
> - `NEW_REF`（Stack 几何参考日期）只决定“所有日期重采样到哪同一套雷达像素网格（共用一套 `lat/lon/wbd`）”，**不会**强行把所有干涉对都变成以 `NEW_REF` 为起点。
> - 每个干涉对 `DATE1-DATE2` 永远以横杠前的**前时间 `DATE1`** 为干涉参考、后时间 `DATE2` 为辅景（$I = S_{\text{DATE1}} \cdot S_{\text{DATE2}}^*$）。例如把 `NEW_REF=230505` 用于 `230421-230505`、`240126-240209`、`240209-240223` 三对时，三对各自以前时间为参考，但空间网格与跨震 `230505-240126` 完全像素对齐。

---

<a id="sec-1"></a>

## 1. 工程和数据准备（两条路线共用）

<a id="sec-1-1"></a>

### 1.1 新区域/新时间对需要改什么

每次换区域或换时间对，主要修改以下参数：

```text
OLD_PROC / NEW_PROC  旧模板目录 / 新处理目录
OLD_DATA / NEW_DATA  ALOS-2 原始数据目录（沿用原目录则不变）
OLD_DEM  / NEW_DEM   DEM 文件路径（沿用则不变）
OLD_WBD  / NEW_WBD   water mask 文件路径（沿用则不变）
OLD_REF  / NEW_REF   旧参考日期 / 新 Stack 参考日期（6 位 YYMMDD）
DATES                全部日期（6 位 YYMMDD 升序）
DATES2               非参考日期（脚本自动从 DATES 中剔除 NEW_REF）
CUSTOM_PAIRS         为空则自动生成全部两两组合；填入具体 pair 则只算指定对
ENABLE_SUBBAND       0 = 不生成子带（路线 A1 和路线 B 推荐，省 2/3 空间）；1 = 生成子带（路线 A2 电离层必需）
```

<a id="sec-1-2"></a>

### 1.2 新建工程，只复制流程文件

不要直接修改旧成功工程，也不要 `cp -a` 复制 `dates_resampled/`、`pairs/`、`MintPy .h5` 等大文件。推荐只复制脚本和配置：

```bash
cd /work/home/panada/insar/proc
mkdir -p alos2_stack_NEW
cd alos2_stack_NEW

cp ../alos2_stack/*.slurm ./
cp ../alos2_stack/alosStack.xml ./
cp ../alos2_stack/*.md ./ 2>/dev/null || true

# 仅路线 A2 需要 MintPy 时再复制 mintpy/
mkdir -p mintpy
cp ../alos2_stack/mintpy/*.slurm mintpy/ 2>/dev/null || true
cp ../alos2_stack/mintpy/*.txt mintpy/ 2>/dev/null || true
cp ../alos2_stack/mintpy/*.cfg mintpy/ 2>/dev/null || true
```

确认 Slurm 文件齐全：

```bash
find . -maxdepth 2 -name "*.slurm" | sort
```

<a id="sec-1-3"></a>

### 1.3 准备或确认数据、DEM、water mask

确认原始数据目录、DEM、water mask 覆盖新区域且 `.xml/.vrt` 存在：

```bash
ls /work/home/panada/insar/data/alos2
ls -lh /work/home/panada/insar/data/dem/dem_aw3d30.dem.wgs84*
grep -A2 -n "FILE_NAME" /work/home/panada/insar/data/dem/dem_aw3d30.dem.wgs84.xml
ls -lh /work/home/panada/insar/data/dem/wbd_1_arcsec/asf_watermask_clip.wbd*
grep -A2 -n "FILE_NAME" /work/home/panada/insar/data/dem/wbd_1_arcsec/asf_watermask_clip.wbd.xml
```

<a id="sec-1-4"></a>

### 1.4 一键替换旧工程参数（升级版 `retarget_project.sh`）

相比旧版，本升级版补齐了实测中发现的所有漏改项：
1. 支持 `CUSTOM_PAIRS`：可只跑指定像对（如震前/震后 3 对），不再强制生成全组合；
2. 自动同步修复 `run_cmd1_tail.slurm`（`-idir dates` 写全日期，`-idir dates_resampled` 仅写 `$NEW_REF`）；
3. 自动修复 `run_radar_dem_offset.slurm` 的 `-amp` 路径指向实际包含 `$NEW_REF` 的 pair；
4. 自动清理 `run_offset_array.slurm` 中的 `-wbd/-dem`（防止 `estimate_slc_offset.py` 第 393 行报 `lat.rdr` 不存在）；
5. 支持 `ENABLE_SUBBAND=0/1` 开关控制是否写入上下子带 SLC；
6. 不再因未复制 `mintpy/` 而在最后一行报错。

创建脚本：

```bash
cd /work/home/panada/insar/proc/alos2_stack_NEW
nano retarget_project.sh
```

写入：

```bash
#!/bin/bash
set -euo pipefail

# ===== CHANGE THESE =====
OLD_PROC="/work/home/panada/insar/proc/alos2_stack"
NEW_PROC="/work/home/panada/insar/proc/alos2_stack_NEW"

OLD_DATA="/work/home/panada/insar/data/alos2"
NEW_DATA="/work/home/panada/insar/data/alos2"

OLD_DEM="/work/home/panada/insar/data/dem/dem_aw3d30.dem.wgs84"
NEW_DEM="/work/home/panada/insar/data/dem/dem_aw3d30.dem.wgs84"

OLD_WBD="/work/home/panada/insar/data/dem/wbd_1_arcsec/asf_watermask_clip.wbd"
NEW_WBD="/work/home/panada/insar/data/dem/wbd_1_arcsec/asf_watermask_clip.wbd"

OLD_REF="221221"
NEW_REF="230505"

DATES=(230421 230505 240126 240209 240223)

# 留空 () 则自动生成全部两两组合；填入具体 pair 则只计算指定对
CUSTOM_PAIRS=(230421-230505 240126-240209 240209-240223)

# 0 = 关闭 -subband（路线 A1 与路线 B 强烈推荐，省 2/3 空间与耗时）
# 1 = 保留 -subband（路线 A2 做电离层校正时必须开启）
ENABLE_SUBBAND=0

PAIR_CONCURRENCY=8
ION_CONCURRENCY=4
DATE2_CONCURRENCY=3
RESAMPLE_CONCURRENCY=2

# ===== DO NOT EDIT BELOW unless needed =====
files=$(find . -maxdepth 2 \( -name "*.slurm" -o -name "alosStack.xml" -o -name "alos2_noto.txt" -o -name "smallbaselineApp.cfg" \) | sort)

DATES2=()
for d in "${DATES[@]}"; do
  [ "$d" = "$NEW_REF" ] || DATES2+=("$d")
done

if [ "${#CUSTOM_PAIRS[@]}" -gt 0 ]; then
  PAIRS=("${CUSTOM_PAIRS[@]}")
else
  PAIRS=()
  for ((i=0; i<${#DATES[@]}; i++)); do
    for ((j=i+1; j<${#DATES[@]}; j++)); do
      PAIRS+=("${DATES[$i]}-${DATES[$j]}")
    done
  done
fi

# 选出第一个包含 NEW_REF 的 pair 供 run_radar_dem_offset.slurm 的 -amp 使用
AMP_PAIR="${PAIRS[0]}"
for p in "${PAIRS[@]}"; do
  if [[ "$p" == "${NEW_REF}-"* ]] || [[ "$p" == *"-${NEW_REF}" ]]; then
    AMP_PAIR="$p"
    break
  fi
done

date_block="${DATES[*]}"
date2_block="${DATES2[*]}"
pair_block="${PAIRS[*]}"

pair_last=$((${#PAIRS[@]} - 1))
date_last=$((${#DATES[@]} - 1))
date2_last=$((${#DATES2[@]} - 1))

for f in $files; do
  perl -0pi -e "s#\Q$OLD_PROC\E(?![A-Za-z0-9_])#$NEW_PROC#g" "$f"
  perl -0pi -e "s#\Q$OLD_DATA\E#$NEW_DATA#g" "$f"
  perl -0pi -e "s#\Q$OLD_DEM\E#$NEW_DEM#g" "$f"
  perl -0pi -e "s#\Q$OLD_WBD\E#$NEW_WBD#g" "$f"
  perl -0pi -e "s#\Q$OLD_REF\E#$NEW_REF#g" "$f"
  perl -0pi -e "s#\Q${NEW_PROC}_NEW\E#$NEW_PROC#g" "$f"
done

# 更新数组变量
[ -f run_resample_array.slurm ] && perl -0pi -e "s/dates=\([^)]*\)/dates=($date_block)/s" run_resample_array.slurm
for f in run_offset_array.slurm run_geo2rdr_array.slurm run_rect_range_offset.slurm; do
  [ -f "$f" ] && perl -0pi -e "s/dates2=\([^)]*\)/dates2=($date2_block)/s" "$f"
done
for f in run_form_array.slurm run_mosaic_array.slurm run_diff_array.slurm run_look_array.slurm run_filt_array.slurm run_unwrap_array.slurm run_geocode_array.slurm run_ion_correct_array.slurm; do
  [ -f "$f" ] && perl -0pi -e "s/insarpair=\([^)]*\)/insarpair=($pair_block)/s" "$f"
done
for f in run_ion_array.slurm run_ion_unwrap_array.slurm run_ion_filt_array.slurm run_ion_prep_array.slurm run_ion_cal_array.slurm; do
  [ -f "$f" ] && perl -0pi -e "s/ionpair=\([^)]*\)/ionpair=($pair_block)/s" "$f"
done
[ -f run_quicklook_gdal.slurm ] && perl -0pi -e "s/pairs=\([^)]*\)/pairs=($pair_block)/s" run_quicklook_gdal.slurm

# 修复 run_cmd1_tail.slurm 两行 mosaic_parameter.py（dates 写全部日期，dates_resampled 只写 NEW_REF）
if [ -f run_cmd1_tail.slurm ]; then
  perl -pi -e "s/(-idir dates -ref_date \d{6} -sec_date)\s+[0-9 ]+/\$1 $date_block /" run_cmd1_tail.slurm
  perl -pi -e "s/(-idir dates_resampled -ref_date \d{6} -sec_date)\s+[0-9 ]+/\$1 $NEW_REF /" run_cmd1_tail.slurm
fi

# 修复 run_radar_dem_offset.slurm 的 -amp 路径
if [ -f run_radar_dem_offset.slurm ]; then
  perl -pi -e "s#pairs/[0-9]{6}-[0-9]{6}/insar/[0-9]{6}-[0-9]{6}_2rlks_3alks\.amp#pairs/${AMP_PAIR}/insar/${AMP_PAIR}_2rlks_3alks.amp#g" run_radar_dem_offset.slurm
fi

# 清理 run_offset_array.slurm 中的 -wbd/-dem 防止 lat.rdr 报错
if [ -f run_offset_array.slurm ]; then
  sed -i '/-wbd /d; /-dem /d; s/-sec_date \$d \\/-sec_date \$d/' run_offset_array.slurm
fi

# 按需关闭 -subband（路线 A1 / B 省空间与耗时）
if [ "$ENABLE_SUBBAND" -eq 0 ] && [ -f run_resample_array.slurm ]; then
  sed -i '/-subband/d; s/-nalks1 3 \\/-nalks1 3/' run_resample_array.slurm
fi

# 更新数组上下界
for f in run_form_array.slurm run_mosaic_array.slurm run_diff_array.slurm run_look_array.slurm run_filt_array.slurm run_unwrap_array.slurm run_geocode_array.slurm run_ion_correct_array.slurm; do
  [ -f "$f" ] && perl -0pi -e "s/#SBATCH --array=0-\d+(?:%\d+)?/#SBATCH --array=0-$pair_last%$PAIR_CONCURRENCY/" "$f"
done
for f in run_ion_array.slurm run_ion_unwrap_array.slurm run_ion_filt_array.slurm run_ion_prep_array.slurm run_ion_cal_array.slurm; do
  [ -f "$f" ] && perl -0pi -e "s/#SBATCH --array=0-\d+(?:%\d+)?/#SBATCH --array=0-$pair_last%$ION_CONCURRENCY/" "$f"
done
for f in run_offset_array.slurm run_geo2rdr_array.slurm run_rect_range_offset.slurm; do
  [ -f "$f" ] && perl -0pi -e "s/#SBATCH --array=0-\d+(?:%\d+)?/#SBATCH --array=0-$date2_last%$DATE2_CONCURRENCY/" "$f"
done
[ -f run_resample_array.slurm ] && perl -0pi -e "s/#SBATCH --array=0-\d+(?:%\d+)?/#SBATCH --array=0-$date_last%$RESAMPLE_CONCURRENCY/" run_resample_array.slurm

echo "=== key commands check ==="
grep -n "mosaic_parameter" run_cmd1_tail.slurm 2>/dev/null || true
grep -n "\-amp" run_radar_dem_offset.slurm 2>/dev/null || true
tail -n 6 run_offset_array.slurm 2>/dev/null || true
tail -n 6 run_resample_array.slurm 2>/dev/null || true

echo "=== generated dates ==="
echo "DATES (${#DATES[@]}): ${DATES[*]}"
echo "DATES2 (${#DATES2[@]}): ${DATES2[*]}"
echo "PAIRS (${#PAIRS[@]}): ${PAIRS[*]}"
echo "AMP_PAIR: ${AMP_PAIR}"
echo "ENABLE_SUBBAND: ${ENABLE_SUBBAND}"

echo "=== bash syntax check ==="
bash -n *.slurm
compgen -G "mintpy/*.slurm" >/dev/null && bash -n mintpy/*.slurm || true
```

运行：

```bash
chmod +x retarget_project.sh
./retarget_project.sh
```

<a id="sec-1-5"></a>

### 1.5 检查替换结果

核对旧目录、旧日期有没有残留在主线脚本中，同时确认当前目录没有残留上次跑过的旧 `dates/` / `dates_resampled/` / `pairs/`：

```bash
ls -ld dates dates_resampled baseline pairs 2>/dev/null || echo "OK: no old data dirs"
grep -Rn "221221\|220316\|220413\|230315\|230412\|231206" \
  run_offset_array.slurm run_resample_array.slurm run_cmd1_tail.slurm run_geo2rdr_array.slurm \
  run_form_array.slurm run_mosaic_array.slurm run_radar_dem_offset.slurm run_rect_range_offset.slurm \
  run_diff_array.slurm run_look_array.slurm run_look_geom.slurm alosStack.xml 2>/dev/null || echo "OK: clean"
bash -n *.slurm
```

<a id="sec-1-6"></a>

### 1.6 检查 `alosStack.xml` 并重新生成 `cmd`

检查关键字段：

```bash
grep -n -iE "data directory|dem for|water body|reference date|dates to be included|use water body" alosStack.xml
```

- 如果 `/work/home/panada/insar/data/alos2` 里混放了其他日期/其他轨道的数据，务必取消 `alosStack.xml` 中 `dates to be included` 的注释，写明本次需要的日期列表，例如：
  ```xml
  <property name="dates to be included">['230421', '230505', '240126', '240209', '240223']</property>
  ```
- 确认 `use water body to dertermine number of matching offsets` 为 `None`。

重新生成 `cmd_*.sh`：

```bash
source /work/home/panada/env/scons_env/bin/activate
source /work/home/panada/isce2_env.sh
export ISCE_STACK=/work/home/panada/isce/isce2-main/contrib/stack

cd /work/home/panada/insar/proc/alos2_stack_NEW

${ISCE_STACK}/alosStack/create_cmds.py -stack_par alosStack.xml

# 从 cmd_1.sh 的 estimate_slc_offset.py 删除 -wbd/-dem/-use_wbd_offset
perl -0pi -e '
s{
  (\bestimate_slc_offset\.py[^\n]*?)
  \s+-wbd\s+\S+
  \s+-dem\s+\S+
  (?:\s+-use_wbd_offset)?
}{
  $1
}gx
' cmd_1.sh

grep -n "estimate_slc_offset\|use_wbd_offset" cmd_1.sh
```

---

<a id="sec-2"></a>

## 2. 常规处理步骤（含共同前置与【不进行 POT】路线 A）

总表（标明了**路线 A/B 共用**与**路线分叉点**）：

| 阶段 | 所属路线 | 自动连跑的 Slurm | 跑完后必须手动检查什么 |
|---|---|---|---|
| **阶段 0 读取数据** | **A/B 共用** | `run_cmd1_pre_offset.slurm` | `dates/`、`baseline/` 是否生成；参考日期是否在 `dates/` 里 |
| **阶段 1 几何准备** | **A/B 共用** | `run_offset_array` → `run_resample_array` → `run_cmd1_tail` → `run_geo2rdr_array` | `cull.off`、`dates_resampled/*.slc`、`lat/lon/hgt/los`、`rg/az.off` 是否齐全 |
| **阶段 2 干涉/多视/几何** | **A/B 共用** | `pair_up.py` → `form` → `mosaic` → `radar_dem_offset` → `rect_range_offset` → `diff` → `look` → `look_geom` | `rg_rect.off`、`diff_*_8rlks_12alks.int`、`.cor`、`8rlks_12alks.{lat,lon,wbd}` 齐全 |
| **2.4.1 批量相位+相干导出** | **仅路线 A1 终点** | `run_geo_phase_coh_array.slurm` | 各 pair 生成 `geo_raw_wrapped_phase_*_wbdmask.tif` 与 `geo_coherence_*_wbdmask.tif` |
| **阶段 3 电离层检查图** | **仅路线 A2** | `ion_pairup` → `subband/unwrap/filt/prep/cal` → `ion_check` | 人工看 `fig_ion/*.tif`，记录坏 pair |
| **阶段 4 应用 ion 校正** | **仅路线 A2** | `run_ion_ls` → `run_ion_correct_array` | `dates_ion` 生成、`diff_*_ori.int` 备份 |
| **阶段 5 解缠与 MintPy** | **仅路线 A2** | `filt` → `unwrap` → `geocode` → `geocode_los` → `mintpy` | `.unw`、`.geo`、MintPy `.h5` 合理 |
| **第 5–6 节 POT 获取与精配准** | **仅路线 B** | `submit_pot_fullscene.sh` → `submit_pot_coreg_and_ifg.sh` | POT 偏移图、T0 复现 RMS=0、W000 vs Wxxx 干涉/相干/梯度对比 |

<a id="sec-2-1"></a>

### 2.1 先确认所有 Slurm 都在

```bash
cd /work/home/panada/insar/proc/alos2_stack_NEW

ls run_offset_array.slurm run_resample_array.slurm run_cmd1_tail.slurm run_geo2rdr_array.slurm
ls run_form_array.slurm run_mosaic_array.slurm run_radar_dem_offset.slurm run_rect_range_offset.slurm run_diff_array.slurm run_look_array.slurm run_look_geom.slurm
# 仅路线 A2 需要检查以下两行：
ls run_ion_pairup.slurm run_ion_unwrap_array.slurm run_ion_filt_array.slurm run_ion_prep_array.slurm run_ion_cal_array.slurm run_ion_check.slurm run_ion_ls.slurm run_ion_correct_array.slurm 2>/dev/null || true
ls run_filt_array.slurm run_unwrap_array.slurm run_geocode_array.slurm run_geocode_los.slurm mintpy/run_mintpy_load.slurm mintpy/run_mintpy_all.slurm 2>/dev/null || true
```

<a id="sec-2-2"></a>

### 2.2 阶段 0：读取数据，生成 `dates/` 与 `baseline/`（A/B 共用）

提取 `cmd_1.sh` 中 offset 之前的读数据命令并提交：

```bash
cd /work/home/panada/insar/proc/alos2_stack_NEW

awk '/^# estimate SLC offsets$/ {exit} {print}' cmd_1.sh > run_cmd1_pre_offset.sh
chmod +x run_cmd1_pre_offset.sh
bash -n run_cmd1_pre_offset.sh
```

创建 Slurm：

```bash
nano run_cmd1_pre_offset.slurm
```

写入：

```bash
#!/bin/bash
#SBATCH --job-name=alos_pre_offset
#SBATCH --output=%x_%j.log
#SBATCH --error=%x_%j.err
#SBATCH -c 8
#SBATCH --export=NONE
#SBATCH -p wzhctest

set -e
source /etc/profile
module purge
source /work/home/panada/env/scons_env/bin/activate
source /work/home/panada/isce2_env.sh
export ISCE_STACK=/work/home/panada/isce/isce2-main/contrib/stack
export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK

cd /work/home/panada/insar/proc/alos2_stack_NEW
bash run_cmd1_pre_offset.sh
find dates -maxdepth 1 -type d | sort
find baseline -maxdepth 2 -type f | sort | head -50
```

提交：

```bash
jid_pre=$(sbatch --parsable run_cmd1_pre_offset.slurm)
echo "pre_offset/read_data job: $jid_pre"
squeue -j "$jid_pre"
```

检查通过条件：`sacct -j "$jid_pre"` 为 `COMPLETED 0:0`，且 `dates/` 中已生成全部所需日期目录及 `baseline/`。

<a id="sec-2-3"></a>

### 2.3 阶段 1：几何准备与初配准 SLC（A/B 共用）

生成初配准多项式偏移 `cull.off`、重采样共同网格单视 SLC（`dates_resampled/`）、参考日期几何 `lat/lon/hgt/los/wbd` 与各辅日期几何偏移 `rg.off/az.off`。

创建提交脚本：

```bash
cd /work/home/panada/insar/proc/alos2_stack_NEW
nano submit_01_geometry.sh
```

写入：

```bash
#!/bin/bash
set -euo pipefail
cd /work/home/panada/insar/proc/alos2_stack_NEW

CHUNK_SIZE=19
QOS_WAIT=30

get_count_from_array () {
  grep "^${2}=" "$1" | sed 's/.*=(//; s/).*//' | wc -w
}

wait_job () {
  local jid=$1 label=$2
  echo "waiting $label $jid"
  while squeue -j "$jid" -h | grep -q .; do sleep 20; done
  sacct -j "$jid" --format=JobID,JobName,State,ExitCode,Elapsed,MaxRSS
  if sacct -j "$jid" --format=State -n | grep -E "FAILED|CANCELLED|TIMEOUT|OUT_OF_MEMORY|NODE_FAIL" >/dev/null; then
    echo "ERROR: $label failed: $jid"
    exit 1
  fi
  sleep "$QOS_WAIT"
}

submit_array_chunks () {
  local script=$1 arr_var=$2 max_run=$3 label=$4
  local total=$(get_count_from_array "$script" "$arr_var")
  local last=$((total - 1))
  echo "=== $label (count=$total) ==="
  local start=0
  while [ "$start" -le "$last" ]; do
    local end=$((start + CHUNK_SIZE - 1))
    [ "$end" -gt "$last" ] && end="$last"
    local n=$((end - start + 1))
    local conc="$max_run"
    [ "$n" -lt "$conc" ] && conc="$n"
    local jid=$(sbatch --parsable --array=${start}-${end}%${conc} "$script")
    echo "$label ${start}-${end}%${conc} $jid"
    wait_job "$jid" "$label ${start}-${end}%${conc}"
    start=$((end + 1))
  done
}

submit_array_chunks run_offset_array.slurm dates2 3 offset
submit_array_chunks run_resample_array.slurm dates 2 resample
jid_tail=$(sbatch --parsable run_cmd1_tail.slurm)
echo "rdr2geo $jid_tail"
wait_job "$jid_tail" rdr2geo
submit_array_chunks run_geo2rdr_array.slurm dates2 3 geo2rdr
echo "=== submit_01_geometry done ==="
date
```

运行（超过 19 个日期时自动按 19 分块，建议放后台 `nohup` 跑）：

```bash
chmod +x submit_01_geometry.sh
bash -n submit_01_geometry.sh
nohup bash submit_01_geometry.sh > submit_01_geometry.log 2>&1 &
tail -f submit_01_geometry.log
```

阶段 1 硬检查（全部通过才能进阶段 2）：

```bash
REF=230505  # 改为本次 NEW_REF
find dates -name cull.off | wc -l                           # 应 = 非参考日期数
find dates_resampled -path "*/s1/*.slc" -type f | wc -l     # 应 = 总日期数（不含子带时）
find dates_resampled -path "*/insar/*_rg.off" -type f | wc -l   # 应 = 非参考日期数
find dates_resampled -path "*/insar/*_az.off" -type f | wc -l   # 应 = 非参考日期数
find dates_resampled/${REF}/insar -name "*lat*" -o -name "*lon*" -o -name "*hgt*" -o -name "*los*"
```

<a id="sec-2-4"></a>

### 2.4 阶段 2：干涉图、多视、几何多视（A/B 共用）

> **为什么路线 B（POT 精配准）也需要先跑完 2.4？**
> 因为 POT 精配准之后的第八步需要 `dates_resampled/<sec>/insar/<sec>_2rlks_3alks_rg_rect.off`（去平地+地形相位）以及 `dates_resampled/<REF>/insar/<REF>_8rlks_12alks.{lat,lon,wbd}`（陆地掩膜与地理编码），这些正是在 2.4 生成的。

1. 先按本次 `REF` 和 `PAIRS` 运行 `pair_up.py`（自动从 `run_form_array.slurm` 读取 `insarpair`，无需手敲长列表）：

```bash
source /work/home/panada/env/scons_env/bin/activate
source /work/home/panada/isce2_env.sh
cd /work/home/panada/insar/proc/alos2_stack_NEW

REF=230505
PAIRS=($(grep "^insarpair=" run_form_array.slurm | sed 's/.*=(//; s/).*//'))
/work/home/panada/isce/isce2-main/contrib/stack/alosStack/pair_up.py \
  -idir1 dates \
  -idir2 dates_resampled \
  -odir pairs \
  -ref_date "${REF}" \
  -pairs "${PAIRS[@]}"

ls -d pairs/*/f1_*/s1
```

2. 创建分块提交脚本 `submit_02_pairs_chunked.sh`（自动规避 `QOSMaxSubmitJobPerUserLimit=20` 限制）：

```bash
nano submit_02_pairs_chunked.sh
```

写入：

```bash
#!/bin/bash
set -euo pipefail

cd /work/home/panada/insar/proc/alos2_stack_NEW

PAIR_CHUNK_SIZE=19
PAIR_MAX_RUNNING=8
DATE_MAX_RUNNING=3
QOS_WAIT=30

get_count_from_array () {
  grep "^${2}=" "$1" | sed 's/.*=(//; s/).*//' | wc -w
}

wait_job () {
  local jid=$1 label=$2
  echo "waiting $label $jid"
  while squeue -j "$jid" -h | grep -q .; do sleep 20; done
  sacct -j "$jid" --format=JobID,JobName,State,ExitCode,Elapsed,MaxRSS
  if sacct -j "$jid" --format=State -n | grep -E "FAILED|CANCELLED|TIMEOUT|OUT_OF_MEMORY|NODE_FAIL" >/dev/null; then
    echo "ERROR: $label failed: $jid"
    exit 1
  fi
  sleep "$QOS_WAIT"
}

submit_pair_chunks () {
  local script=$1 label=$2
  local pair_count=$(get_count_from_array "$script" insarpair)
  local last_index=$((pair_count - 1))
  echo "=== $label (count=$pair_count) ==="
  local start=0
  while [ "$start" -le "$last_index" ]; do
    local end=$((start + PAIR_CHUNK_SIZE - 1))
    [ "$end" -gt "$last_index" ] && end="$last_index"
    local n=$((end - start + 1))
    local conc="$PAIR_MAX_RUNNING"
    [ "$n" -lt "$conc" ] && conc="$n"
    local jid=$(sbatch --parsable --array=${start}-${end}%${conc} "$script")
    echo "$label ${start}-${end}%${conc} $jid"
    wait_job "$jid" "$label ${start}-${end}%${conc}"
    start=$((end + 1))
  done
}

submit_dates2_array () {
  local script=$1 label=$2
  local date_count=$(get_count_from_array "$script" dates2)
  local last_index=$((date_count - 1))
  echo "=== $label (count=$date_count) ==="
  local start=0
  while [ "$start" -le "$last_index" ]; do
    local end=$((start + PAIR_CHUNK_SIZE - 1))
    [ "$end" -gt "$last_index" ] && end="$last_index"
    local n=$((end - start + 1))
    local conc="$DATE_MAX_RUNNING"
    [ "$n" -lt "$conc" ] && conc="$n"
    local jid=$(sbatch --parsable --array=${start}-${end}%${conc} "$script")
    echo "$label ${start}-${end}%${conc} $jid"
    wait_job "$jid" "$label ${start}-${end}%${conc}"
    start=$((end + 1))
  done
}

submit_pair_chunks run_form_array.slurm form
submit_pair_chunks run_mosaic_array.slurm mosaic
jid_rdrdem=$(sbatch --parsable run_radar_dem_offset.slurm)
echo "rdrdem $jid_rdrdem"
wait_job "$jid_rdrdem" rdrdem
submit_dates2_array run_rect_range_offset.slurm rect
submit_pair_chunks run_diff_array.slurm diff
submit_pair_chunks run_look_array.slurm look
jid_geom=$(sbatch --parsable run_look_geom.slurm)
echo "lookgeom $jid_geom"
wait_job "$jid_geom" lookgeom
echo "=== submit_02_pairs_chunked done ==="
date
```

运行：

```bash
chmod +x submit_02_pairs_chunked.sh
bash -n submit_02_pairs_chunked.sh
nohup bash submit_02_pairs_chunked.sh > submit_02_pairs_chunked.log 2>&1 &
tail -f submit_02_pairs_chunked.log
```

阶段 2 验收：

```bash
REF=230505
find dates_resampled -path "*/insar/*_rg_rect.off" -type f | wc -l
find pairs -path "*/insar/diff_*_8rlks_12alks.int" -type f | wc -l
find pairs -path "*/insar/*_8rlks_12alks.cor" -type f | wc -l
cat dates_resampled/${REF}/insar/affine_transform.txt
ls -lh dates_resampled/${REF}/insar/${REF}_8rlks_12alks.{lat,lon,hgt,los,wbd}
```

**此处为三条路线的正式分叉点：**
- **路线 A1（不做 POT，只要相位图 + 相干图）**：直接执行下方 `2.4.1`，跑完即结束；
- **路线 A2（不做 POT，完整电离层 + 解缠 + MintPy）**：继续执行 `2.5` → `2.6` → `2.7`；
- **路线 B（要做 POT 获取形变 + POT 精配准）**：直接跳到 **第 5 节 → 第 6 节**。

---

<a id="sec-2-4-1"></a>

### 2.4.1 【路线 A1 终点】批量地理编码导出缠绕相位与单像元清晰相干图

升级自旧版单对脚本：现在支持**任意数量的 pair 批量串行导出**，同时输出**差分缠绕相位**和**无插值单像元清晰相干图**（`geocode.py -interp_method nearest`，自动识别 `.cor` 的 Band 2，并输出未掩膜版与 `WBD==0` 水体掩膜版）：

创建 Slurm：

```bash
cd /work/home/panada/insar/proc/alos2_stack_NEW
nano run_geo_phase_coh_array.slurm
```

写入：

```bash
#!/bin/bash
#SBATCH --job-name=geo_phs_coh
#SBATCH --output=%x_%A_%a.log
#SBATCH --error=%x_%A_%a.err
#SBATCH -c 8
#SBATCH --mem-per-cpu=3G
#SBATCH --array=0-2%1
#SBATCH --export=NONE
#SBATCH -p wzhctest

set -eo pipefail
source /etc/profile
module purge
source /work/home/panada/env/scons_env/bin/activate
source /work/home/panada/isce2_env.sh
export ISCE_STACK=/work/home/panada/isce/isce2-main/contrib/stack
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK:-8}

ROOT=/work/home/panada/insar/proc/alos2_stack_NEW
REF=230505
PAIRS=($(grep "^insarpair=" "${ROOT}/run_form_array.slurm" | sed 's/.*=(//; s/).*//'))
PAIR=${PAIRS[$SLURM_ARRAY_TASK_ID]}
NRLKS=8
NALKS=12
DEM=/work/home/panada/insar/data/dem/dem_aw3d30.dem.wgs84

PAIR_INSAR=${ROOT}/pairs/${PAIR}/insar
REF_TRACK=${ROOT}/dates_resampled/${REF}/${REF}.track.xml
INT_NAME=diff_${PAIR}_${NRLKS}rlks_${NALKS}alks.int
COR_NAME=${PAIR}_${NRLKS}rlks_${NALKS}alks.cor
WBD_DIR=${ROOT}/dates_resampled/${REF}/insar
WBD_NAME=${REF}_${NRLKS}rlks_${NALKS}alks.wbd

if [ ! -f "${WBD_DIR}/${WBD_NAME}.geo.vrt" ]; then
  cd "${WBD_DIR}"
  ${ISCE_STACK}/alosStack/geocode.py \
    -ref_date_stack_track "${REF_TRACK}" -dem "${DEM}" \
    -input "${WBD_NAME}" -interp_method nearest \
    -nrlks "${NRLKS}" -nalks "${NALKS}"
fi

cd "${PAIR_INSAR}"
${ISCE_STACK}/alosStack/geocode.py \
  -ref_date_stack_track "${REF_TRACK}" -dem "${DEM}" \
  -input "${INT_NAME}" -interp_method nearest \
  -nrlks "${NRLKS}" -nalks "${NALKS}"

${ISCE_STACK}/alosStack/geocode.py \
  -ref_date_stack_track "${REF_TRACK}" -dem "${DEM}" \
  -input "${COR_NAME}" -interp_method nearest \
  -nrlks "${NRLKS}" -nalks "${NALKS}"

python3 - "${INT_NAME}.geo.vrt" "${COR_NAME}.geo.vrt" "${WBD_DIR}/${WBD_NAME}.geo.vrt" "${PAIR}" <<'PY'
import sys, numpy as np
from osgeo import gdal

int_vrt, cor_vrt, wbd_vrt, pair = sys.argv[1:5]
NODATA = -9999.0

int_ds = gdal.Open(int_vrt)
cor_ds = gdal.Open(cor_vrt)
wbd_ds = gdal.Open(wbd_vrt)
gt, proj = int_ds.GetGeoTransform(), int_ds.GetProjection()
nx, ny = int_ds.RasterXSize, int_ds.RasterYSize

z = int_ds.GetRasterBand(1).ReadAsArray()
c_band = 2 if cor_ds.RasterCount >= 2 else 1
c = cor_ds.GetRasterBand(c_band).ReadAsArray().astype(np.float32)
w = wbd_ds.GetRasterBand(1).ReadAsArray()
int_ds = cor_ds = wbd_ds = None

valid_z = np.isfinite(z.real) & np.isfinite(z.imag) & (np.abs(z) > 0)
valid_c = np.isfinite(c) & (c > 0) & (c <= 1.0001)
land = (w == 0)

def save_tif(name, arr):
    ds = gdal.GetDriverByName("GTiff").Create(
        name, nx, ny, 1, gdal.GDT_Float32,
        options=["TILED=YES", "COMPRESS=DEFLATE", "PREDICTOR=3"])
    ds.SetGeoTransform(gt); ds.SetProjection(proj)
    b = ds.GetRasterBand(1); b.SetNoDataValue(NODATA); b.WriteArray(arr); b.FlushCache()
    ds = None

save_tif(f"geo_raw_wrapped_phase_{pair}.tif",         np.where(valid_z,        np.angle(z),    NODATA).astype(np.float32))
save_tif(f"geo_raw_wrapped_phase_{pair}_wbdmask.tif", np.where(valid_z & land, np.angle(z),    NODATA).astype(np.float32))
save_tif(f"geo_coherence_{pair}.tif",                 np.where(valid_c,        np.clip(c,0,1), NODATA).astype(np.float32))
save_tif(f"geo_coherence_{pair}_wbdmask.tif",         np.where(valid_c & land, np.clip(c,0,1), NODATA).astype(np.float32))

lc = c[valid_c & land]
print(f"{pair}: cor_band={c_band}, land_px={lc.size}, coh mean={lc.mean():.4f}, med={np.median(lc):.4f}, >0.2={(lc>=0.2).mean():.3f}, >0.3={(lc>=0.3).mean():.3f}")
PY
```

提交（自动按 pair 数量提交，`%1` 串行防止写同一个 `wbd.geo` 冲突）：

```bash
bash -n run_geo_phase_coh_array.slurm
n_pairs=$(grep "^insarpair=" run_form_array.slurm | sed 's/.*=(//; s/).*//' | wc -w)
sbatch --array=0-$((n_pairs - 1))%1 run_geo_phase_coh_array.slurm
```

输出结果（每个 `pairs/<PAIR>/insar/` 下）：
- `geo_raw_wrapped_phase_<PAIR>_wbdmask.tif`（去平地+去地形后的陆地缠绕相位，$-\pi\sim+\pi$）
- `geo_coherence_<PAIR>_wbdmask.tif`（单像元清晰陆地相干图，$0\sim 1$）
- 以及各自不带 `_wbdmask` 的未掩膜版。

---

<a id="sec-2-5"></a>

### 2.5 【仅路线 A2】阶段 3：电离层估计与人工筛查

> **注意**：仅完整时序网络（连通图且 `ENABLE_SUBBAND=1`）需要运行 2.5–2.7；路线 A1（孤立单对/非连通子网）与路线 B 请跳过。

#### 2.5A 不剔除前：自动跑到 `fig_ion` 检查图

清理旧 ion 结果后创建自动分块脚本：

```bash
cd /work/home/panada/insar/proc/alos2_stack_NEW
rm -rf pairs_ion dates_ion fig_ion
nano submit_03_ion_until_check_chunked.sh
```

写入：

```bash
#!/bin/bash
set -euo pipefail
cd /work/home/panada/insar/proc/alos2_stack_NEW

PAIR_CHUNK_SIZE=19
ION_MAX_RUNNING=4
QOS_WAIT=90

get_ion_count () {
  grep "^ionpair=" run_ion_array.slurm | sed 's/.*=(//; s/).*//' | wc -w
}

wait_job () {
  local jid=$1 label=$2
  echo "waiting $label $jid"
  while squeue -j "$jid" -h | grep -q .; do sleep 30; done
  sacct -j "$jid" --format=JobID,JobName,State,ExitCode,Elapsed,MaxRSS
  if sacct -j "$jid" --format=State -n | grep -E "FAILED|CANCELLED|TIMEOUT|OUT_OF_MEMORY|NODE_FAIL" >/dev/null; then
    echo "ERROR: $label failed: $jid"
    exit 1
  fi
  sleep "$QOS_WAIT"
}

submit_stage_chunks () {
  local stage=$1 label="ion_${1}"
  local pair_count=$(get_ion_count)
  local last_index=$((pair_count - 1))
  local start=0
  while [ "$start" -le "$last_index" ]; do
    local end=$((start + PAIR_CHUNK_SIZE - 1))
    [ "$end" -gt "$last_index" ] && end="$last_index"
    local n=$((end - start + 1))
    local conc="$ION_MAX_RUNNING"
    [ "$n" -lt "$conc" ] && conc="$n"
    local jid=$(sbatch --parsable --array=${start}-${end}%${conc} run_ion_array.slurm "$stage")
    echo "$label ${start}-${end}%${conc} $jid"
    wait_job "$jid" "$label ${start}-${end}%${conc}"
    start=$((end + 1))
  done
}

jid_pairup=$(sbatch --parsable run_ion_pairup.slurm)
wait_job "$jid_pairup" ion_pairup
submit_stage_chunks subband
submit_stage_chunks unwrap
submit_stage_chunks filt
submit_stage_chunks prep
submit_stage_chunks cal
jid_check=$(sbatch --parsable run_ion_check.slurm)
wait_job "$jid_check" ion_check
echo "=== STOP: inspect fig_ion manually ==="
date
```

运行：

```bash
chmod +x submit_03_ion_until_check_chunked.sh
bash -n submit_03_ion_until_check_chunked.sh
nohup bash submit_03_ion_until_check_chunked.sh > submit_03_ion_until_check_chunked.log 2>&1 &
tail -f submit_03_ion_until_check_chunked.log
```

#### 2.5B 打包 `fig_ion` 下载人工筛查

```bash
tar -czf fig_ion_check.tar.gz fig_ion
```

剔除原则：若 `ionosphere` 出现密集彩色条纹或奇点、或 `corrected` 比 `original` 更乱，将对应 pair 记入 `EXCLUDE_ION_PAIRS`。

#### 2.5C 剔除坏 pair 后运行 `run_ion_ls.slurm`

在 `run_ion_ls.slurm` 中修改 `EXCLUDE_ION_PAIRS=(...)` 与 `-ref_date_stack <NEW_REF>` 后提交，确认 `dates_ion` 下生成的 `filt_ion_*_8rlks_12alks.ion` 数量等于总日期数。

<a id="sec-2-6"></a>

### 2.6 【仅路线 A2】阶段 4：应用电离层校正

运行 `submit_04_ion_apply_chunked.sh`（先 `run_ion_ls.slurm`，再按 19 个分块跑 `run_ion_correct_array.slurm`），检查 `pairs/*/insar/diff_*_8rlks_12alks_ori.int` 备份数量等于 pair 数。

<a id="sec-2-7"></a>

### 2.7 【仅路线 A2】阶段 5：滤波、解缠、地理编码、MintPy

运行 `submit_05_final_mintpy_chunked.sh`（`run_filt_array` → `run_unwrap_array` → `run_geocode_array` → `run_geocode_los` → `mintpy/run_mintpy_load` → `mintpy/run_mintpy_all`），检查 `filt_*_msk.unw` 与 `mintpy/geo/geo_velocity.h5`、`geo_timeseries.h5`。

---

<a id="sec-3"></a>

## 3. 其它说明

<a id="sec-3-1"></a>

### 3.1 water mask 与 DEM 阴影/叠掩掩膜怎么用

1. **water mask（`wbd == 0` 陆地）**：
   - `alosStack.xml` 中 `use water body to dertermine number of matching offsets = None` 只关闭粗配准匹配点筛查，后续 `rdr2geo / look_geom / 2.4.1 / POT` 仍正常使用 `*_8rlks_12alks.wbd`。
2. **高分辨率 DEM（如 1 m LiDAR）叠掩/阴影掩膜——必须“后掩膜”，切忌在单视 SLC 阶段清零**：
   - 不要在单视 SLC 阶段用 `match_visible_mask.tif` 把影像置 `0+0j`：如果 1 m DEM 只覆盖局部测区，未覆盖区（`255`）会被一刀切掉；且未平滑的 1 m DEM 上 `R <= 0` 会挖出大量碎洞，多视和 3×3 梯度滑窗跨洞还会进一步啃碎边缘。
   - **正确做法**：先用全幅未掩膜 SLC 算出覆盖整个 WBD 陆地（`wbd == 0`）的连续干涉图、相干图和相位梯度；随后在后处理阶段仅剔除明确判为阴影或叠掩的像元（`shadow==1 | layover==1`），保留 DEM 未覆盖区陆地（`*_noshlay`）。

<a id="sec-3-2"></a>

### 3.2 Slurm 核数、并发与磁盘配额

- **QOS 提交上限**：`wzhctest` 分区存在 `QOSMaxSubmitJobPerUserLimit`（约 20 个并发提交任务），array 任务数 > 19 必须分块提交；高内存大文件任务（如单视 SLC 重采样、POT 干涉图）使用 `%1` 串行最稳妥。
- **磁盘估算**：单景 ALOS-2 单视 SLC 约 `5.7 GB`。若开启 `-subband`，每日期会额外多出 `lower/upper` 约 `11.4 GB`；不需要电离层校正时务必保持 `ENABLE_SUBBAND=0`。

<a id="sec-3-3"></a>

### 3.3 MintPy / QGIS 结果怎么看

- **缠绕相位图**（`*_wrapped_phase*.tif`）：QGIS 选**单波段伪彩色**，范围 **`-3.1416 ~ 3.1416`**，循环色带（`Turbo` / `Spectral` / `HSV`），`-9999` 自动透明。
- **相干性图**（`coherence_8x12_near_geo.tif` / `geo_coherence_*_wbdmask.tif`）：**单波段灰度**或 `Viridis`，范围 **`0 ~ 1`**（或 `0 ~ 0.8` 增强对比度）。
- **相位梯度图**（`phase_gradient_*_near_geo.tif`）：`range` / `azimuth` 用对称色带（`RdBu`，`-1.5 ~ +1.5`）；`magnitude` 用单向色带（`Inferno` / `Viridis`，`0 ~ 1.5`）。注意地理编码后像素值仍为雷达距离向/方位向导数（`rad/8×12像元`）。
- **MintPy 结果**：`mintpy/geo/geo_velocity.h5` 看平均速率，`geo_timeseries.h5` 各波段对应各日期累计形变。

<a id="sec-3-4"></a>

### 3.4 哪些脚本保留但不作为主线

- `run_cmd1.slurm`：整段连跑易连锁失败，改用拆分后的阶段 0 + `submit_01_geometry.sh`。
- `run_quicklook*.slurm`、`run_ion_subband_*.slurm`：仅作为辅助或单对补救脚本归档。

<a id="sec-3-5"></a>

### 3.5 归档建议

跑完后建议把 `*.slurm`、`submit_*.sh`、`pot_pair_*.conf`、`alosStack.xml`、`cmd_*.sh`、`*.json` 报告和日志归档备份到 `/work/home/panada/insar/archive/<工程名>/`。

---

<a id="sec-4"></a>

## 4. 包裹干涉相位、相干性与相位梯度说明

1. **去平地效应与地形相位（两者一次性统一去除）**：
   - 重采样阶段保持 `proc.flatten = False`；
   - 干涉图生成阶段使用三维轨道 + WGS84 椭球 + AW3D30 DEM 模拟并仿射校正后的斜距偏移 `*_2rlks_3alks_rg_rect.off` 一次性扣除 $\phi_{\text{geom}} = \phi_{\text{flat-earth}} + \phi_{\text{topo}}$：
     - `ref == geometry_date`：$\exp(-i \cdot g_{\text{sec}} \cdot \frac{4\pi\cdot 2\Delta R}{\lambda})$
     - `sec == geometry_date`：$\exp(+i \cdot g_{\text{ref}} \cdot \frac{4\pi\cdot 2\Delta R}{\lambda})$
     - 其余情形：$\exp(+i \cdot (g_{\text{ref}} - g_{\text{sec}}) \cdot \frac{4\pi\cdot 2\Delta R}{\lambda})$
   - 因此最终 `diff_8rlks_12alks.int`、缠绕相位、相干性与相位梯度**均在去平地和去地形相位之后计算**，且不做 Goldstein 或 Gaussian 滤波（可直接接入后续高斯相位梯度分析，避免二次滤波）。
2. **两类相干性窗口的区别（避免误判清晰度）**：
   - **`coherence_8x12_near_geo.tif`（推荐）**：直接在 `8×12` 多视像元上算 $|\sum r s^*|/\sqrt{\sum|r|^2\sum|s|^2}$（等效 **`8×12 = 96` 视**，地面约 `19 m × 26 m`），再用 `-r near` 最近邻投影，颗粒清晰、无模糊；
   - **`coherence_5x5*.tif`**：在 `8×12` 上再叠 `5×5` 滑窗（等效 **`40×60 = 2,400` 视**，地面约 `93 m × 128 m`），有效平滑尺度接近 POT，若再加 `-r bilinear` 会发糊且数值易被条纹转相压低。
3. **复数域缠绕相位梯度**：
   - 先对 `diff_8rlks_12alks.int` 做 `3×3` 复数均值，再用中心复数共轭乘积 $\arg(z_{j+1}z_{j-1}^*)/2$ 求距离向/方位向梯度（避开 $\pm\pi$ 跳变假梯度），再求模 $G=\sqrt{g_r^2+g_a^2}$。分析滑坡时需结合相干图和幅度图共同判读。

---

<a id="sec-5"></a>

## 5. 【路线 B1】全幅多窗口 POT 形变获取（单对与批量替换）

<a id="sec-5-1"></a>

### 5.1 适用场景与核心约定

当像对存在米级同震或大型滑坡位移（超过 ~0.5–1 像元）时，先在**已完成初配准（阶段 1–2）**的两景共同网格单视 SLC 上用 ISCE2 `DenseAmpcor` 测算残余偏移（属于**情况 A**）：

- **输入 SLC 网格**：`dates_resampled/<REF>/f1_<FRAME>/s<SWATH>/<REF>.slc` 与 `dates_resampled/<SEC>/.../<SEC>.slc`（已对齐到共同单视 `CFloat32` 网格）。
- **网格中心原点（0-based）**：`center0 = 3*max_window//2 + 3*search - 1`（默认 `max_window=128, search=16` 时 `center0=239`），步长 `spacing=8`；通过 `margin = 3*(max_window - W)//2` 使 `W=64/96/128` 严格共用同一套匹配中心 `(center_x.npy, center_y.npy)`。
- **偏移正号约定**：`DenseAmpcor(ref, sec)` 原生输出，**`OFFSET_SIGN = 辅景对应位置减参考景位置`**（正距离向 = 列号增大，正方位向 = 行号增大），即参考景 $\mathbf x$ 对应初配准辅景 $\mathbf x + \delta$。
- **质量筛选与平滑**：按统一陆地掩膜（`wbd == 0` 且最大支持区陆地占比 $\ge 0.80$）、`SNR >= 5.0`、搜索范围约束、$\sigma=24$ 单视像元高斯趋势离群剔除（阈值 `2.0 px`）及最大填洞距离 `96 px` 生成 `range/azimuth_offset_filtered_px.tif`。

<a id="sec-5-2"></a>

### 5.2 代码文件清单

| 文件 | 作用 |
|---|---|
| `prepare_pot_fullscene.py` | 校验输入、构建共同陆地掩膜与中心坐标、生成 `config.json` 与分块任务表 `manifest.csv` |
| `run_pot_tile_denseampcor.py` | 按 `task_id` 裁剪局部块并运行 ISCE2 `DenseAmpcor`，写出 `.npz`（已存在块自动跳过，支持断点续跑） |
| `merge_filter_pot_fullscene.py` | 拼接所有分块、统一 SNR/离群筛选与高斯平滑、转换米制偏移并生成 `.geoloc.vrt` |
| `make_pot_singlelook_amplitude.py` | 输出两期全分辨率单视幅度 TIFF |
| `run_pot_tile_array.slurm` / `run_pot_merge.slurm` / `run_pot_amplitude_array.slurm` | 均读取环境变量 `POT_CONFIG`（完全参数化，换对无需改脚本） |
| `submit_pot_fullscene.sh` | 自动分块提交（默认每批 12 个）、QOS 限额自动等待重试、从首个缺失块断点续跑 |
| `deploy_pot_pair.sh` / `deploy_pot_batch.sh` | 一键校验输入、复制全部 B1+B2 通用脚本并生成独立的 `pot_pair_REF-SEC.conf` |

<a id="sec-5-3"></a>

### 5.3 快速替换参数与批量部署（`pot_pairs.tsv`）

所有通用脚本统一放在模板目录 `/work/home/panada/insar/pot`（包含 B1 的 9 个脚本 + B2 新增/更新的 6 个脚本，共 15 个文件）；所有工程参数集中由 `pot_pair_REF-SEC.conf` 驱动，**不再手改脚本内的日期和路径**。

#### 方式 1：部署单个时间对

```bash
cd /work/home/panada/insar/pot
bash deploy_pot_pair.sh \
  --target-root /work/home/panada/insar/proc/126-740-RU2_7-20230505-240126 \
  --ref 230505 \
  --sec 240126 \
  --geometry-date 230505 \
  --frame 0740 \
  --swath 1
```
*(若想自定义窗口或搜索半径，直接追加 `--windows "64 96 128" --search 16 --spacing 8`。)*

#### 方式 2：批量部署多个区域/多个时间对

在模板目录新建 6 列清单文件 `pot_pairs.tsv`（空格或 Tab 分隔，列依次为 `TARGET_ROOT REF SEC GEOMETRY_DATE FRAME SWATH`）：

```bash
cd /work/home/panada/insar/pot
nano pot_pairs.tsv
```

写入：

```text
# TARGET_ROOT REF SEC GEOMETRY_DATE FRAME SWATH
/work/home/panada/insar/proc/126-740-RU2_7-20230505-240126 230505 240126 230505 0740 1
/work/home/panada/insar/proc/alos2_stack_NEW 231105 240128 240128 2860 1
```

一键批量复制代码（同时部署 B1 与 B2 全部脚本）并生成各自独立的 `pot_pair_REF-SEC.conf`：

```bash
cd /work/home/panada/insar/pot
bash deploy_pot_batch.sh pot_pairs.tsv
```

<a id="sec-5-4"></a>

### 5.4 提交、断点续跑与输出结果

对每个需要计算的像对，依次启动（不建议多个大工程同时启动以免争抢 QOS 配额）：

```bash
cd /目标工程路径
nohup bash submit_pot_fullscene.sh \
  /目标工程路径/pot_pair_REF-SEC.conf \
  > submit_pot_REF-SEC.log 2>&1 &
tail -f submit_pot_REF-SEC.log
```

- **断点续跑**：若中途节点异常中断，直接重新执行上面同一条命令即可，脚本会自动从首个缺失的 `.npz` 块继续。
- **主要输出**（位于 `pot_fullscene_<REF>-<SEC>/`）：
  - `W{064,096,128}/range_offset_filtered_px.tif`、`azimuth_offset_filtered_px.tif`（单视像元单位，供阶段 B2 重采样直接读取）
  - `W{064,096,128}/*_slant_m.tif`、`*_ground_m.tif`、`snr.tif`、`quality_valid_mask.tif` 与 `.geoloc.vrt`
  - `common/common_land_mask.tif`、`center_latitude.tif`、`center_longitude.tif`、`processing_summary.json`

---

<a id="sec-6"></a>

## 6. 【路线 B2】基于 POT 偏移的单次复数 SLC 精配准与干涉出图（批量通用版）

<a id="sec-6-1"></a>

### 6.1 原理、映射公式与关键约束

1. **映射组合公式（情况 A，不重复叠加初始偏移）**：
   - 初配准辅景由初始映射 $T_0(\mathbf x) = \mathbf x + P(\mathbf x)$ 生成（对 `sec != geometry_date`，多项式 $P$ 由 `cull.off` 拟合；对 `sec == geometry_date` 则为线性/恒等映射）。
   - POT 测得残余偏移 $\delta(\mathbf x)$（辅景减参考景），故参考景 $\mathbf x$ 对应原始辅景坐标 $T_0(\mathbf x + \delta)$。
   - 转换成 ISCE `resamp_slc` 所需的逐像元残差影像：
     $$D(\mathbf x) = \delta(\mathbf x) + P\bigl(\mathbf x + \delta(\mathbf x)\bigr) - P(\mathbf x)$$
     代入 ISCE 内部求值即得 $\mathbf x + P(\mathbf x) + D(\mathbf x) = T_0(\mathbf x + \delta)$（代码内对 1-based `Poly2D` 显式加 `1.0`）。
2. **单次复数重采样**：永远从 `dates/<SEC>/.../<SEC>.slc` **原始辅景**做一次性复数 sinc 插值，绝不对已插值过的 `dates_resampled/<SEC>` 二次重采样。
3. **显式关闭 flatten**：`proc.flatten = False`，确保距离向 POT 残差只校正取样位置，不写入额外补偿相位抵消形变相位。
4. **先全陆地完整出图，后置掩膜**：重采样阶段输出完整未掩膜复数 SLC（`240126_Wxxx_coreg.slc`）；干涉/相干/相位梯度按全陆地 `wbd == 0` 连续输出；若存在 `dem_visibility_<PAIR>/{shadow,layover}_mask.tif`，仅后置剔除确认阴影/叠掩（`shadow==1 | layover==1`）另存 `*_noshlay` 版本。

<a id="sec-6-2"></a>

### 6.2 代码文件清单

| 文件 | 作用 |
|---|---|
| `pot_coreg_resample.py` | 通用单次复数重采样脚本：支持任意 `(REF, SEC, GEOMETRY_DATE, FRAME, SWATH)` 与任意窗口；内置 `--t0-check-only` 零 POT 复现门控与 `--reuse-residuals-dir` 残差复用 |
| `pot_coreg_make_ifg.py` | 通用干涉/相干/梯度脚本：自动适配 ISCE2 `diff_interferogram.py` 的全部 3 种几何偏移情形；同时输出**无插值 96 视 `coherence_8x12`**、**`5×5` 相干性**、**三方向复数相位梯度**与可选 `_noshlay` 后置掩膜 |
| `run_pot_coreg_resample_array.slurm` | 读取 `POT_CONFIG`，支持 T0 校验及各窗口 `%1` 串行重采样 |
| `run_pot_coreg_ifg_array.slurm` | 读取 `POT_CONFIG`，对 `W000`（无 POT 对照）+ 全部 POT 窗口做干涉、相干、梯度并用 **`gdalwarp -r near`** 地理编码 |
| `submit_pot_coreg_and_ifg.sh` | 一键串行编排脚本（`afterok` 依赖链：`T0 校验` → `各窗口重采样 (%1)` → `W000+各窗口干涉与地理编码 (%1)`） |
| `pot_residual_path_test.py` / `pot_closure_test.py`（独立验证工具） | 分别验证残差影像 0 偏移逐比特一致 + `(+1,+1)` 正向平移符号，以及重采样后子区 DenseAmpcor 闭合精度 |

<a id="sec-6-3"></a>

### 6.3 一键提交与自动串联（复用 `pot_pair_REF-SEC.conf`）

阶段 B1（第 5 节）跑完并生成 `pot_fullscene_<REF>-<SEC>/Wxxx/*_offset_filtered_px.tif` 后，直接复用**同一份** `pot_pair_REF-SEC.conf` 一键提交阶段 B2：

```bash
cd /目标工程路径
bash submit_pot_coreg_and_ifg.sh /目标工程路径/pot_pair_REF-SEC.conf
squeue -u panada
```

- 脚本会自动从 `pot_pair_REF-SEC.conf` 读取 `ROOT / REF / SEC / PAIR / GEOMETRY_DATE / FRAME / SWATH / WINDOWS`，自动计算 array 上下界并以 `%1` 串行提交，防止多窗口高内存和 QOS 越限。
- 若同一像对已跑过 `pot_t0_check_<PAIR>/reproduction_report.json` 并通过，再次提交会自动跳过 T0 校验（也可手动加 `--skip-t0-check`）。
- 如需批量串行跑完多对，只要在每对的 B1 完成后依次调用 `bash submit_pot_coreg_and_ifg.sh <对应conf>` 即可。

<a id="sec-6-4"></a>

### 6.4 检验脚本与放行标准（新区域/新轨道首次必查）

首次在新的轨道或新 ISCE2 环境启用路线 B2 时，建议按三道门控验收：
1. **T0 复现门控**（`submit_pot_coreg_and_ifg.sh` 已内置）：`pot_t0_check_<PAIR>/reproduction_report.json` 中 `relative_complex_rms < 0.01`（理想为 `0.0`），确认 `cull.off`、多项式、Doppler 和 `flatten=False` 与 `dates_resampled` 完全一致。
2. **残差路径符号测试**（`pot_residual_path_test.py`）：全 0 残差应 `relative_complex_rms = 0.0`；常数 `(+1,+1)` 残差与 `known(i+1,j+1)` 相关系数应 `> 0.99`（确认正向叠加）。
3. **重采样闭合测试**（`pot_closure_test.py`）：在未掩膜的全幅精配准 SLC 上对大位移子区复测 DenseAmpcor，配准后残余偏移中位数应收敛到 `±0.1 px` 以内，消除量 `(before - after)` 对 `delta_filtered` 的回归斜率应接近 `1.0`。

<a id="sec-6-5"></a>

### 6.5 输出文件清单与四窗口公平量化对比

#### 目录结构
- **精配准单视复数 SLC**：`pot_coreg_fullscene_<PAIR>/W{064,096,128}/<SEC>_Wxxx_coreg.slc`（及 `.xml/.vrt`、`pot_residual_support_8rlks_12alks.tif`、`resampling_report.json`）
- **干涉、相干性与相位梯度**：`pot_ifg_fullscene_<PAIR>/W{000,064,096,128}/`（`W000` 为无 POT 初配准对照组）

#### 可直接拖入 QGIS 的地理编码成品（全部采用 `-r near` 无插值纯单像元）

| 文件名 | 内容说明 |
|---|---|
| `raw_wrapped_phase_near_geo.tif` | 去几何相位前的原始缠绕相位（用于对照平地+地形条纹） |
| `diff_wrapped_phase_near_geo.tif` | 去平地+去地形相位后的差分缠绕相位（未滤波，全陆地 `wbd==0`） |
| `coherence_8x12_near_geo.tif` | **推荐**：无插值 96 视（`8×12`）单像元清晰相干图 |
| `coherence_5x5_near_geo.tif` | 叠加 `5×5` 滑窗（`2,400` 视）的平滑相干图 |
| `phase_gradient_range_near_geo.tif` | 雷达距离向复数相位梯度（`rad/8×12像元`） |
| `phase_gradient_azimuth_near_geo.tif` | 雷达方位向复数相位梯度（`rad/8×12像元`） |
| `phase_gradient_magnitude_near_geo.tif` | 复数相位梯度模（用于滑坡边界识别） |
| `phase_gradient_magnitude_coh020_near_geo.tif` | 仅保留 96 视相干性 $\ge 0.2$ 的梯度显示版 |
| `*_noshlay_near_geo.tif` | （可选）存在 `dem_visibility_<PAIR>/` 时自动生成的后置去阴影/叠掩版 |

#### 四窗口公平定量对比模板（严格限定在 `WBD陆地 ∩ W064 ∩ W096 ∩ W128` 共同覆盖区）

创建对比脚本：

```bash
cd /目标工程路径
nano compare_pot_windows.py
```

写入：

```python
#!/usr/bin/env python3
import sys
import numpy as np
from osgeo import gdal

# 读取 pot_pair_REF-SEC.conf 中的变量
cfg = {}
for line in open(sys.argv[1]):
    line = line.strip()
    if "=" in line and not line.startswith("#"):
        k, v = line.split("=", 1)
        cfg[k.strip()] = v.strip().strip("'\"")

pair, gdate = cfg["PAIR"], cfg["GEOMETRY_DATE"]
wins = ["W000"] + [f"W{int(w):03d}" for w in cfg["WINDOWS"].split()]

def rd(p, flt=False):
    ds = gdal.Open(p)
    a = ds.GetRasterBand(1).ReadAsArray()
    ds = None
    if flt:
        a = a.astype(np.float32); a[a <= -9000] = np.nan
    return a

land = rd(f"dates_resampled/{gdate}/insar/{gdate}_8rlks_12alks.wbd.vrt") == 0
common = land.copy()
for w in wins[1:]:
    common &= rd(f"pot_coreg_fullscene_{pair}/{w}/pot_residual_support_8rlks_12alks.tif") == 1

coh, grad = {}, {}
for w in wins:
    coh[w]  = rd(f"pot_ifg_fullscene_{pair}/{w}/coherence_8x12.tif", flt=True)
    grad[w] = rd(f"pot_ifg_fullscene_{pair}/{w}/phase_gradient_magnitude.tif", flt=True)
    common &= np.isfinite(coh[w]) & np.isfinite(grad[w])

print(f"=== {pair} common land pixels: n={int(common.sum())} ===")
c0 = coh["W000"][common]
for w in wins:
    c, g = coh[w][common], grad[w][common]
    dc = c - c0
    print(f"  {w}: coh96 mean={c.mean():.4f} med={np.median(c):.4f} "
          f"(>0.2:{(c>=0.2).mean():.3f} >0.3:{(c>=0.3).mean():.3f}) "
          f"dCoh={dc.mean():+.4f} (improved:{(dc>0).mean():.3f}) | grad med={np.median(g):.4f}")
```

运行：

```bash
source /work/home/panada/env/scons_env/bin/activate
python3 compare_pot_windows.py /目标工程路径/pot_pair_REF-SEC.conf
```
