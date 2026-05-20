<p align="center">
  <a href="README.md">中文</a> | <b>English</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Type-Ganoderma_Dataset-green?logo=robotframework" alt="Dataset">
  <img src="https://img.shields.io/badge/Task-Object_Detection_|_Classification-blue?logo=opencv" alt="Task">
  <img src="https://img.shields.io/badge/Format-YOLOv8-orange?logo=yolo" alt="YOLOv8">
  <img src="https://img.shields.io/badge/License-Non--Commercial_Academic-red?logo=creativecommons" alt="License">
  <img src="https://img.shields.io/badge/Size-~366MB-lightgrey?logo=databricks" alt="Size">
</p>

# Ganoderma Dataset

A Ganoderma (Reishi mushroom) image dataset for computer vision research.

## Data Sources

| # | Source | Link |
|---|--------|------|
| 01 | Guangdong Academy of Agricultural Sciences (GDAAS) | [Link](https://www.gdaas.cn/gdvri/sqgk/mtjj/content/post_1246063.html) |
| 02 | Ganoderma Computer Vision Model (Roboflow) | [Link](https://universe.roboflow.com/project01-610ou/ganoderma-bn3pi) |
| 03 | PPBC Plant Photo Bank of China (link only, data not included) | [Link](https://ppbc.iplant.cn/sp/824278) |
| 04 | Baidu PaddlePaddle AI Studio (link only, data not included) | [Link](https://aistudio.baidu.com/dataset/detail/370305/file) |
| 05 | Thesis Dataset Annotation (Roboflow) | [Link](https://universe.roboflow.com/5-fungi-dataset/thesis-dataset-annotation) |
| 06 | Guangdong Forestry Bureau | [Link](https://lyj.gd.gov.cn/lmgd/gdxd/content/post_4453975.html) |
| 07 | Tencent News — Bolo Purple Reishi Harvest Season | [Link](https://news.qq.com/rain/a/20250706A00B2000) |
| 08 | Exploring the Growth Environment of Ganoderma | [Link](https://www.pycu.cn/article-151696-1.html) |
| 09 | Ganoderma Cultivation Methods | [Link](https://www.nongbaotong.com/a/f2bfcf.html) |
| 10 | Agricultural Encyclopedia (multiple cultivation articles) | See details |

## Source Licenses & Redistribution

| # | License / Agreement | Redistribution | Notes |
|---|---------------------|----------------|-------|
| 01 | Government public information | Unclear | Copyright belongs to GDAAS; cite for non-commercial academic use |
| 02 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Allowed (attribution required)** | 1,635 images, 2 classes (Ganoderma / else), by project01 |
| 03 | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) | **Limited (educational use)** | Watermark must be retained, no modification, non-commercial. **Data not included** in this repo |
| 04 | [AI Studio User Agreement](https://ai.baidu.com/ai-doc/AISTUDIO/3k39vrahw) §2.11 | **Strictly prohibited** | No transfer, licensing, or third-party use allowed. **Data not included** in this repo |
| 05 | Roboflow Universe user-uploaded | **Depends on uploader** | Check "Cite this Project" on the original page; defaults to All Rights Reserved if unspecified |
| 06 | Government public information | Unclear | Copyright belongs to Guangdong Forestry Bureau |
| 07 | Tencent platform copyright | Unclear | Copyright belongs to Tencent / original author |
| 08 | pycu.cn website copyright | Unclear | Copyright belongs to original author |
| 09 | nongbaotong.com website copyright | Unclear | Copyright belongs to original author |
| 10 | nongyie.com website copyright | Unclear | Article compilation; copyright belongs to original authors |

> Sources 06-10 are publicly available articles from the internet. Copyright belongs to the original authors/platforms. This repository only compiles and organizes them without claiming any copyright.

## Not Yet Included

- [MyceliumSeg: Mycelium Semantic Segmentation Dataset](https://www.nature.com/articles/s41597-025-06265-1)
- Douyin (TikTok): Ganoderma cultivation videos

## Directory Structure

```
├── 01-GDAAS/
├── 02-Ganoderma Computer Vision Model/
├── 05-Thesis Dataset Annotation Computer Vision Model/
├── 06-Guangdong Forestry Bureau/
├── 07-Tencent News/
├── 08-Ganoderma Growth Environment/
├── 09-Ganoderma Cultivation/
├── 10-Agricultural Encyclopedia/
└── README.md
```

## Scraping Script — [Data Source 03](#data-sources)

> The following is a web scraping script for PPBC Plant Photo Bank of China. **Note**: images from this source belong to the original photographers / PPBC (CC BY-NC-ND 4.0). This repository does **not** include their data; the script is provided for educational reference only.

```python
import os
import time
import requests
from playwright.sync_api import sync_playwright

if __name__ == "__main__":
    TARGET_URL = "https://ppbc.iplant.cn/sp/824278"
    SAVE_DIR = "03-PPBC"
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
        print("Page loaded, scrolling to load all images...")
        for _ in range(15):
            page.evaluate("window.scrollTo(0, document.body.scrollHeight)")
            time.sleep(2)
        imgs = page.locator(".item3 .item_t .img a img")
        total = imgs.count()
        print(f"Found {total} Ganoderma images, starting download...")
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
                    print(f"Skipping {i+1}: no valid URL")
                    continue
                resp = requests.get(img_url, headers=HEADERS, timeout=15)
                resp.raise_for_status()
                img_name = f"ganoderma_{i+1:03d}.jpg"
                with open(os.path.join(SAVE_DIR, img_name), "wb") as f:
                    f.write(resp.content)
                success += 1
                print(f"Downloaded: {img_name} ({success}/{total})")
                time.sleep(0.3)
            except Exception as e:
                print(f"Image {i+1} failed: {str(e)}")
        browser.close()
    print(f"\nTotal: {total}\nSuccess: {success}")
```

## License / Copyright

This dataset is intended for **non-commercial academic research and educational purposes only**.

All images and text materials in this dataset originate from publicly available internet resources. Copyright belongs to the original authors or publishing platforms. This repository only compiles and organizes publicly available data and does **not** claim any copyright over the original materials.

### Usage Notes

- **Non-commercial only**: limited to academic research and personal study. Any commercial use is strictly prohibited.
- **Cite sources**: please credit the original data sources listed above when using this dataset.
- **Takedown requests**: if you believe any content in this repository infringes your rights, please file a GitHub Issue and we will promptly remove it upon verification.
- **Data quality**: `02-Ganoderma Computer Vision Model` may contain non-Ganoderma images. Please filter as needed.

### Disclaimer

The maintainers make no warranties, express or implied, regarding the accuracy, completeness, or fitness of this dataset. Users should assess suitability at their own discretion and assume all risks associated with its use.
