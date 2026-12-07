# 凌波丽 PCB 艺术板

这套约 60.1 × 90.0 mm 的 PCB 艺术板包含 4 层 NFC 版和 2 层纯装饰版。工程使用嘉立创 EDA 专业版。

## 下载工程

| 下载 | PCB 层数 | 说明 |
| --- | :---: | --- |
| [凌波丽-NFC-4层.epro2](https://raw.githubusercontent.com/SAKIKO-NIKO/rei-pcb/main/%E5%87%8C%E6%B3%A2%E4%B8%BD-NFC-4%E5%B1%82.epro2) | 4 层 | 含 PCB NFC 线圈、两脚 NFC 芯片焊盘和 0805 LED 焊盘 |
| [凌波丽-无-2层.epro2](https://raw.githubusercontent.com/SAKIKO-NIKO/rei-pcb/main/%E5%87%8C%E6%B3%A2%E4%B8%BD-%E6%97%A0-2%E5%B1%82.epro2) | 2 层 | 纯装饰版，省去 NFC 线圈及相关元件 |
| [下载整个仓库 ZIP](https://github.com/SAKIKO-NIKO/rei-pcb/archive/refs/heads/main.zip) |  | 包含两个工程和正反面预览图。下载后先解压 |

在 GitHub 的 `.epro2` 文件页面，也可以点 **View raw** 或右上角的下载图标。保存工程文件后，用嘉立创 EDA 专业版导入。

## PCB 正反面预览

以下为 NFC 版工程的外观渲染。

| 正面 | 背面 |
| :---: | :---: |
| <img src="images/pcb-front.png" alt="凌波丽 NFC PCB 正面" width="320"> | <img src="images/pcb-back.png" alt="凌波丽 NFC PCB 背面" width="320"> |

## 查看和打样

1. 下载对应的 `.epro2`，在嘉立创 EDA 专业版中导入。
2. 按对应版本的层数复核设计规则，在制板预览中检查铜层、孔属性和阻焊开窗。
3. 想保留原设计的彩色图案与金色纹路，可导出带彩色丝印数据的制板压缩包，并在下单时选择白色阻焊、沉金及嘉立创 EDA 彩色丝印。
4. NFC 版焊接前请核对芯片触点尺寸。建议先验证 NFC 读写，再焊接并在线圈两端的 LED。

凌波丽角色、图案及第三方库元件的权利归各自权利人所有。
