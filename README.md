# DCIM Rename tool
## DCIM 是啥

> the DCF specification mandates that a digital camera must store its photos in a "DCIM" directory. DCIM stands for "Digital Camera Images."
>
> The DCIM directory can — and usually does — contain multiple subdirectories. The subdirectories each consist of a unique three-digit number — from 100 to 999 — and five alphanumeric characters. The alphanumeric characters aren’t important, and each camera maker is free to choose their own. For example, Apple is lucky enough to have a five-digit name, so their code is APPLE. On an iPhone, the DCIM directory contains folders like “100APPLE,” “101APPLE,” and so on.
>
> Inside each subdirectory are the image files themselves, which represent the photos you take. Each image file’s name starts with a four-digit alphanumberic code — which can be anything the camera maker wants — followed by a four digit number. For example, you’ll often see files named DSC_0001.jpg, DSC_0002.jpg, and so on. The code doesn’t really matter, but it’s consistent to ensure the photos you take are displayed in the order you took them.

## 为啥需要改文件名

众所周知，Android 文件系统就是一个垃圾场，app可以无限制的读写内部存储空间，就算app使用了推荐的 API 保存照片和视频，文件名也不尽相同。

例如

- QQ | 在QQ中保存的照片、视频（除了通过“我的文件助手”传输的文件外）QQ都会命名为非常奇怪的名字，似乎是`MD5`值的开头。**而且完全没有**EXIF数据，难以对照片、视频进行管理
- 微信 | 微信保存的照片视频还算有良心，一般以mmexport开头，后面接一串13位毫秒级的时间戳，比较容易能转换为时间。

## 本脚本目的

- 尽可能通过文件名推断出拍摄日期，如没有则读取EXIF信息获取拍摄日期
- 批量重命名照片、视频文件，使其符合我个人强迫症文件名的要求。

### 当前支持的 patterns

规则集中在 `src/config.py`（`IMAGE_PATTERNS` / `VIDEO_PATTERNS`），主要覆盖：

- `IMG_YYYYMMDD_HHMMSS`、`Screenshot_...` 等已符合规范的文件名；`PANO_`、`PXL_` 前缀会被统一为 `IMG_`
- 13 位毫秒时间戳：`mmexport...`、`microMsg.`、`Image_`、`h_` 开头的文件名
- 缺少 `IMG_` / `VID_` 前缀、缺少下划线、带有多余后缀的文件名
- `YYYY-MM-DD HH.MM.SS` 日期格式
- 文件名中不含时间时读取 EXIF，仍无法确定则使用文件创建时间

同一秒内多个文件得到相同的新文件名时，会依次顺延 1 秒，避免重名。

### 目标文件名

- 照片 | `IMG_YYYYmmdd_HHMMSS.jpg`
- 视频 | `VID_YYYYmmdd_HHMMSS.mp4`

## 使用方法

### 安装依赖

```bash
pip install -r requirements.txt
```

### 运行

在项目根目录下执行（`Database` 路径按当前工作目录解析）：

```bash
python src/Main.py
```

Windows 下也可以直接双击 `!Run.cmd`。程序先扫描目录并把重命名计划写入 `Database/<名称>.json`（已被 git 忽略），确认后在菜单中执行：

- `all` / `err` / `good` / `next` | 查看全部、失败、已规范、待重命名的文件
- `rename` / `restore` | 执行重命名 / 恢复原名
- `q` | 退出

### 目录结构

- `src/` | 当前版本：`Main.py` 扫描并生成重命名计划，`Rename.py` 执行或恢复重命名，`config.py` 命名规则，`pattern_manager.py` 规则匹配
- `Mobile/` | 手机端使用的旧版脚本：`Check.py` 扫描，`Rename.py <数据库名>` 重命名；`OriginalMain.py` 为重构前的主程序留档
- `clean-sync-conflict.py` | 清理同步产生的 `.sync-conflict-*` 文件

<a href="https://github.com/Steven-nagisa-Y/dcim-rename">
  <img align="center" src="https://github-readme-stats.vercel.app/api/pin/?username=Steven-nagisa-Y&repo=dcim-rename" />
</a>
