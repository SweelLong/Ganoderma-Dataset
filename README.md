<p align="center">
  <b>中文</b> | <a href="README_EN.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/类型-灵芝图像数据集-green?logo=robotframework" alt="Dataset">
  <img src="https://img.shields.io/badge/任务-目标检测_分类-blue?logo=opencv" alt="Task">
  <img src="https://img.shields.io/badge/格式-YOLOv8-orange?logo=yolo" alt="YOLOv8">
  <img src="https://img.shields.io/badge/许可-非商业_学术研究-red?logo=creativecommons" alt="License">
  <img src="https://img.shields.io/badge/大小-~828MB-lightgrey?logo=databricks" alt="Size">
</p>

# 灵芝数据集

灵芝（Ganoderma）图像数据集，用于计算机视觉相关研究。

## 数据来源

| 编号 | 来源 | 链接 |
|------|------|------|
| 01 | 广东省农业科学院蔬菜研究所 | [链接](https://www.gdaas.cn/gdvri/sqgk/mtjj/content/post_1246063.html) |
| 02 | Ganoderma Computer Vision Model (Roboflow) | [链接](https://universe.roboflow.com/project01-610ou/ganoderma-bn3pi) |
| 03 | PPBC 中国植物图像库（仅链接，数据未包含） | [链接](https://ppbc.iplant.cn/sp/824278) |
| 04 | 百度飞桨星河社区 | [链接](https://aistudio.baidu.com/dataset/detail/370305/file) |
| 05 | Thesis Dataset Annotation (Roboflow) | [链接](https://universe.roboflow.com/5-fungi-dataset/thesis-dataset-annotation) |
| 06 | 广东省林业局 | [链接](https://lyj.gd.gov.cn/lmgd/gdxd/content/post_4453975.html) |
| 07 | 腾讯网·惠州博罗紫灵芝迎来采收时节 | [链接](https://news.qq.com/rain/a/20250706A00B2000) |
| 08 | 探寻灵芝草的生长环境 | [链接](https://www.pycu.cn/article-151696-1.html) |
| 09 | 灵芝的种植方法，将温度控制在25℃左右 | [链接](https://www.nongbaotong.com/a/f2bfcf.html) |
| 10 | 农业百科（多篇灵芝种植技术文章） | 见数据说明 |

## 各数据源许可协议

| 编号 | 许可 / 协议 | 再分发 | 备注 |
|------|------------|--------|------|
| 01 | 政府网站公开信息 | 未明确 | 版权归广东省农业科学院蔬菜研究所所有，非商业学术用途引用 |
| 02 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **允许（需署名）** | 1635 张图片，2 类别（Ganoderma / else），上传者 project01 |
| 03 | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) | **教学用途有限允许** | 须保留水印、禁止修改、非商业。本仓库**未包含该数据**，仅保留链接及爬虫代码 |
| 04 | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | **允许（需署名）** | 百度飞桨星河社区数据集，可自由使用及再分发，146 张图片 |
| 05 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **允许（需署名）** | 500 张图片，6 类别（含 Ganoderma Lucidum 等），上传者 5 Fungi Dataset |
| 06 | 政府网站公开信息 | 未明确 | 版权归广东省林业局所有 |
| 07 | 腾讯网平台版权 | 未明确 | 版权归腾讯 / 原作者所有 |
| 08 | pycu.cn 网站版权 | 未明确 | 版权归原作者所有 |
| 09 | nongbaotong.com 网站版权 | 未明确 | 版权归原作者所有 |
| 10 | nongyie.com 网站版权 | 未明确 | 多篇文章汇编，版权归原作者所有 |

> 06-10 来源内容为互联网公开文章，版权归原作者/平台所有。本仓库仅作整理汇编，不主张任何版权。

## 暂未收录

- [MyceliumSeg：菌丝语义分割数据集](https://www.nature.com/articles/s41597-025-06265-1)
- 抖音：灵芝种植相关视频

## 目录结构

```
├── 01-广东省农业科学院蔬菜研究所/
├── 02-Ganoderma Computer Vision Model/
├── 04-百度飞桨星河社区/
├── 05-Thesis Dataset Annotation Computer Vision Model/
├── 06-广东省林业局/
├── 07-腾讯网惠州博罗紫灵芝迎来采收时节/
├── 08-探寻灵芝草的生长环境/
├── 09-灵芝的种植方法/
├── 10-农业百科/
└── README.md
```

## 爬虫代码 — [数据来源 03](#数据来源)

> 以下为 PPBC 中国植物图像库的图片爬取脚本。**注意**：该来源图片版权归原作者/PPBC 所有（CC BY-NC-ND 4.0），本仓库未包含其数据，仅保留代码供学习参考。

```python
import os
import time
import requests
from playwright.sync_api import sync_playwright

if __name__ == "__main__":
    TARGET_URL = "https://ppbc.iplant.cn/sp/824278"
    SAVE_DIR = "03-PPBC中国植物图像库"
    HEADERS = {
        "accept": "image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8",
        "accept-encoding": "gzip, deflate, br, zstd",
        "accept-language": "zh-CN,zh;q=0.9,en;q=0.8,en-GB;q=0.7,en-US;q=0.6",
        "referer": "https://ppbc.iplant.cn/",
        "sec-ch-ua": '"Microsoft Edge";v="147", "Not.A/Brand";v="8", "Chromium";v="147"',
        "sec-ch-ua-mobile": "?0",
        "sec-ch-ua-platform": '"macOS"',
        "sec-fetch-dest": "image",
        "sec-fetch-mode": "no-cors",
        "sec-fetch-site": "same-site",
        "user-agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36 Edg/147.0.0.0"
    }
    os.chdir(os.path.dirname(os.path.abspath(__file__)))
    os.makedirs(SAVE_DIR, exist_ok=True)
    with sync_playwright() as p:
        browser = p.chromium.launch(channel="msedge", headless=False, slow_mo=200)
        page = browser.new_page()
        page.goto(TARGET_URL, timeout=60000)
        print("页面加载完成，滚动加载所有图片...")
        for _ in range(15):
            page.evaluate("window.scrollTo(0, document.body.scrollHeight)")
            time.sleep(2)
        imgs = page.locator(".item3 .item_t .img a img")
        total = imgs.count()
        print(f"共找到 {total} 张灵芝原图，开始下载...")
        success = 0
        for i in range(total):
            try:
                img = imgs.nth(i)
                img.wait_for(timeout=5000)
                real_src = img.get_attribute("data-src") or img.get_attribute("src")
                real_src = real_src.strip() if real_src else ""
                if real_src.startswith("//"):
                    img_url = "https:" + real_src
                elif real_src.startswith("http"):
                    img_url = real_src
                else:
                    print(f"跳过 {i+1}：无有效地址")
                    continue
                resp = requests.get(img_url, headers=HEADERS, timeout=15)
                resp.raise_for_status()
                img_name = f"灵芝_{i+1:03d}.jpg"
                with open(os.path.join(SAVE_DIR, img_name), "wb") as f:
                    f.write(resp.content)
                success += 1
                print(f"下载成功：{img_name} ({success}/{total})")
                time.sleep(0.3)
            except Exception as e:
                print(f"第 {i+1} 张失败：{str(e)}")
        browser.close()
    print(f"\n总计：{total} 张\n成功：{success} 张")
```

## 版权声明

本数据集仅供学术研究、学习交流等非商业用途使用。

数据集中的图片和文字资料来源于互联网公开资源，版权归原作者或原发布平台所有。本仓库仅对公开数据进行整理和汇总，不对原始数据的版权归属做任何主张。

### 使用须知

- **非商业用途**：本数据集仅限用于学术研究和个人学习，严禁用于任何商业目的。
- **引用来源**：使用本数据集时，请注明上述原始数据来源。
- **侵权处理**：如果您认为本仓库中的内容侵犯了您的合法权益，请通过 GitHub Issue 联系，我们将在核实后及时删除相关内容。
- **数据准确性**：`02-Ganoderma Computer Vision Model` 中的数据疑似包含非灵芝图片，使用时请注意筛选。

### 免责声明

本仓库维护者不对数据集的准确性、完整性或适用性做任何明示或暗示的保证。使用者应自行判断数据的适用性，并承担使用风险。
