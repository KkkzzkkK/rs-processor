# RS-Processor

遥感影像处理框架 - 配准、锐化、归一化

## 功能

- **全色锐化**: Gram-Schmidt 算法，光谱保真度高
- **影像配准**: RPC 粗配准 + 相位相关/ORB 精配准
- **TIFF 读写**: 支持大图分块处理
- **坐标转换**: RPC 参数解析，像素/地理坐标互转
- **YOLO 标签处理**: OBB 格式读写，检测框裁剪

## 安装

```bash
pip install -e .
```

## 快速开始

```bash
# 融合 PAN + MSS
rs-fuse --pan pan.tif --mss mss.tif --output fused.tif

# 裁剪检测框
rs-crop --image fused.tif --labels labels.txt --output crops/

# 坐标转换
rs-convert --input labels.txt --rpb image.rpb --output global_labels.txt
```

## 项目结构

```
rs-processor/
├── rs_processor/           # 核心模块
│   ├── core/              # 基础功能
│   │   ├── normalize.py   # CLAHE 归一化
│   │   ├── pan_sharpen.py # Gram-Schmidt 锐化
│   │   ├── rpc_utils.py   # RPC 参数处理
│   │   └── tiff_io.py     # TIFF 读写
│   ├── processing/        # 处理流程
│   │   ├── registration.py    # 影像配准
│   │   ├── label_processor.py # 标签处理
│   │   ├── crop_exporter.py   # 裁剪导出
│   │   └── tile_processor.py  # 分块处理
│   ├── cli/               # 命令行工具
│   └── tests/             # 测试
├── scripts/               # 运行脚本
│   ├── run_full_pipeline.py   # 完整流水线
│   ├── run_fuse.py            # 融合脚本
│   └── run_crop.py            # 裁剪脚本
└── pyproject.toml         # 项目配置
```

## 依赖

- numpy >= 1.20.0
- rasterio >= 1.3.0
- opencv-python >= 4.5.0
- geopandas >= 0.12.0
- shapely >= 2.0.0
- pyproj >= 3.4.0

## License

MIT
