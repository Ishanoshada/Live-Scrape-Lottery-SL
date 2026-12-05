# 🎰 Sri Lanka Lottery Results Archive (Automated)

![Python](https://img.shields.io/badge/python-3.6%2B-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

This repository provides a fully automated, up-to-date, and clean archive of lottery results from the **National Lottery Board (NLB)** and the **Development Lottery Board (DLB)** of Sri Lanka. 

All data extraction is powered by the official [srilanka-lottery](https://pypi.org/project/srilanka-lottery/) Python package.

---

## 📑 Table of Contents
* [🚀 Features & How It Works](#-features--how-it-works)
* [📁 Data Structure](#-data-structure)
* [🛠 Usage for Developers](#-usage-for-developers)
* [⚖️ License](#️-license)
* [👨‍💻 Author](#-author)
* [📊 Data Summary](#-data-summary)
* [📈 Lottery Data Analytic Report](#-lottery-data-analytic-report)

---

## 🚀 Features & How It Works

This repository is more than just a storage folder; it is a live, self-updating data pipeline.

1. **Scheduled Automation:** A GitHub Action is configured to run automatically every few hours to check for the latest lottery draw results from the official websites.
2. **Robust Extraction:** Data is scraped securely using the `srilanka-lottery` package, handling sessions and cookies automatically.
3. **Data Deduplication:** The scripts utilize set-based logic to ensure that no duplicate draws are ever recorded. The data remains clean and perfectly sorted by draw number.
4. **Live Analytics:** Every time new results are fetched, a secondary script analyzes the entire historical dataset to calculate the most frequently drawn numbers and letters (Frequency Analysis).
5. **Text-Based Storage:** Results are stored in lightweight `.txt` files, making it incredibly fast to read and process for data scientists and developers.

<p align="center">
  <a href="https://www.paypal.com/donate/?business=ic31908%40gmail.com&currency_code=USD">
    <img src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif" alt="Donate with PayPal" height="80">
  </a>
</p>

<p align="center">
  <a href="https://www.paypal.com/donate/?business=ic31908%40gmail.com&currency_code=USD">
    <img src="https://raw.githubusercontent.com/elestyle/elepay-payment-logos/master/payment_logos/svg/paypal.svg" alt="Donate with PayPal" height="100">
  </a>
</p>
---

## 📁 Data Structure

The results are saved in a Comma-Separated Values (CSV) compatible text format. You can easily import these files into Excel, Pandas, or any database.

**Format:**
`Draw_Number, Date, Winning_Letter, Numbers...`

**Directory Layout:**
* `/nlb_txt`: Contains results for NLB lotteries (e.g., Mega Power, Mahajana Sampatha, Govisetha, Dhana Nidhanaya).
* `/dlb_txt`: Contains results for DLB lotteries (e.g., Ada Kotipathi, Jayoda, Lagna Wasana, Kapruka).

---

## 🛠 Usage for Developers

If you want to use this data in your own projects, you can fetch the raw text files directly from this repository via GitHub Raw URLs.

Alternatively, if you want to scrape live data directly in your own Python projects, install the core scraping package:

```bash
pip install srilanka-lottery
```

### Basic Example using the Package
```python
from srilanka_lottery import scrape_dlb_latest_results

results = scrape_dlb_latest_results("Ada Kotipathi", limit=5)
print(results)
```

---

## ⚖️ License
This project is licensed under the **MIT License** - meaning you are free to use, modify, and distribute this data and software for personal or commercial projects.

## 👨‍💻 Author
Developed and maintained by **Ishan Oshada**.
* **GitHub:** [@Ishanoshada](https://github.com/Ishanoshada)
* **PyPI Package:** [srilanka-lottery](https://pypi.org/project/srilanka-lottery/)




![Views](https://dynamic-repo-badges.vercel.app/svg/count/7/Repository%20Views/lotterylive2)



## 📊 Data Summary

> **Last Updated (Sri Lanka Time):** `2026-12-06 04:54:37 AM`

### National Lottery Board (NLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Sampatha | [ada-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ada-sampatha.txt) | 415 Rows | 20.09 KB |
| Ayubo | [ayubo.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ayubo.txt) | 55 Rows | 2.25 KB |
| Dhana Nidhanaya | [dhana-nidhanaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/dhana-nidhanaya.txt) | 423 Rows | 18.17 KB |
| Govisetha | [govisetha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/govisetha.txt) | 422 Rows | 17.93 KB |
| Handahana | [handahana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/handahana.txt) | 422 Rows | 17.49 KB |
| Lucky 7 | [lucky-7.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/lucky-7.txt) | 0 Rows | 28 Bytes |
| Mahajana Sampatha | [mahajana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mahajana-sampatha.txt) | 422 Rows | 18.05 KB |
| Mega Power | [mega-power.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mega-power.txt) | 422 Rows | 19.15 KB |
| Nlb Jaya | [nlb-jaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/nlb-jaya.txt) | 413 Rows | 16.16 KB |
| Samurdhi Scratch Lottery | [samurdhi-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/samurdhi-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Sevana Scratch Lottery | [sevana-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/sevana-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Suba Dawasak | [suba-dawasak.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/suba-dawasak.txt) | 422 Rows | 19.40 KB |

### Development Lottery Board (DLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Kotipathi | [ada-kotipathi.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/ada-kotipathi.txt) | 1941 Rows | 74.23 KB |
| Jaya Sampatha | [jaya-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jaya-sampatha.txt) | 0 Rows | 28 Bytes |
| Jayoda | [jayoda.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jayoda.txt) | 427 Rows | 16.50 KB |
| Kapruka | [kapruka.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/kapruka.txt) | 1829 Rows | 74.77 KB |
| Lagna Wasana | [lagna-wasana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/lagna-wasana.txt) | 1948 Rows | 72.60 KB |
| Sasiri | [sasiri.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/sasiri.txt) | 1126 Rows | 37.42 KB |
| Shanida | [shanida.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/shanida.txt) | 0 Rows | 28 Bytes |
| Super Ball | [super-ball.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/super-ball.txt) | 1942 Rows | 74.27 KB |
| Supiri Dhana Sampatha | [supiri-dhana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/supiri-dhana-sampatha.txt) | 1100 Rows | 41.00 KB |

---

## 📈 Lottery Data Analytic Report

> **Analytic Report Last Updated:** `2026-12-06 04:54:38 AM` (Sri Lanka Time)
>
> *This table is auto-generated based on the current dataset. It displays the top 5 most frequently drawn numbers and letters (Hits / Total Draws).*

### 🏢 National Lottery Board (NLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Sampatha** | **2** (151/415)<br>**6** (149/415)<br>**5** (146/415)<br>**3** (144/415)<br>**8** (144/415) | **D** (28/415)<br>**G** (26/415)<br>**N** (24/415)<br>**J** (23/415)<br>**Q** (22/415) |
| **Ayubo** | **8** (25/55)<br>**9** (24/55)<br>**5** (21/55)<br>**7** (20/55)<br>**4** (20/55) | **U** (5/55)<br>**T** (4/55)<br>**J** (3/55)<br>**A** (3/55)<br>**Z** (3/55) |
| **Dhana Nidhanaya** | **9** (36/423)<br>**7** (32/423)<br>**4** (31/423)<br>**19** (31/423)<br>**80** (30/423) | **U** (25/423)<br>**W** (23/423)<br>**M** (21/423)<br>**Z** (20/423)<br>**F** (20/423) |
| **Govisetha** | **55** (32/422)<br>**60** (29/422)<br>**10** (29/422)<br>**29** (28/422)<br>**32** (27/422) | **P** (21/422)<br>**I** (21/422)<br>**W** (20/422)<br>**X** (20/422)<br>**A** (19/422) |
| **Handahana** | **55** (38/422)<br>**6** (38/422)<br>**58** (37/422)<br>**11** (35/422)<br>**53** (34/422) | N/A |
| **Mahajana Sampatha** | **1** (209/422)<br>**2** (208/422)<br>**5** (204/422)<br>**8** (203/422)<br>**3** (202/422) | **D** (28/422)<br>**G** (26/422)<br>**N** (23/422)<br>**J** (23/422)<br>**Q** (22/422) |
| **Mega Power** | **13** (48/422)<br>**11** (45/422)<br>**26** (44/422)<br>**3** (42/422)<br>**22** (41/422) | **U** (27/422)<br>**T** (24/422)<br>**V** (24/422)<br>**S** (21/422)<br>**K** (20/422) |
| **Nlb Jaya** | **5** (175/413)<br>**6** (158/413)<br>**2** (157/413)<br>**3** (153/413)<br>**0** (153/413) | **T** (25/413)<br>**G** (24/413)<br>**I** (23/413)<br>**O** (23/413)<br>**P** (21/413) |
| **Suba Dawasak** | **4** (161/422)<br>**3** (150/422)<br>**1** (148/422)<br>**9** (147/422)<br>**2** (145/422) | N/A |

### 🏢 Development Lottery Board (DLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Kotipathi** | **9** (130/1941)<br>**20** (128/1941)<br>**57** (126/1941)<br>**29** (120/1941)<br>**13** (120/1941) | **B** (91/1941)<br>**R** (87/1941)<br>**M** (86/1941)<br>**N** (85/1941)<br>**P** (84/1941) |
| **Jayoda** | **30** (37/427)<br>**3** (32/427)<br>**16** (32/427)<br>**59** (31/427)<br>**64** (31/427) | **G** (26/427)<br>**C** (21/427)<br>**Y** (21/427)<br>**F** (21/427)<br>**U** (20/427) |
| **Kapruka** | **28** (167/1829)<br>**21** (155/1829)<br>**10** (153/1829)<br>**16** (152/1829)<br>**15** (151/1829) | **H** (90/1829)<br>**U** (82/1829)<br>**M** (80/1829)<br>**G** (78/1829)<br>**S** (77/1829) |
| **Lagna Wasana** | **23** (149/1948)<br>**5** (145/1948)<br>**39** (143/1948)<br>**36** (143/1948)<br>**25** (143/1948) | N/A |
| **Sasiri** | **9** (87/1126)<br>**20** (85/1126)<br>**19** (83/1126)<br>**22** (82/1126)<br>**26** (79/1126) | N/A |
| **Super Ball** | **52** (117/1942)<br>**9** (117/1942)<br>**45** (117/1942)<br>**74** (116/1942)<br>**3** (115/1942) | **I** (98/1942)<br>**V** (87/1942)<br>**T** (86/1942)<br>**A** (85/1942)<br>**D** (84/1942) |
| **Supiri Dhana Sampatha** | **0** (552/1100)<br>**2** (547/1100)<br>**3** (544/1100)<br>**7** (538/1100)<br>**5** (520/1100) | **V** (58/1100)<br>**K** (54/1100)<br>**S** (52/1100)<br>**T** (51/1100)<br>**G** (49/1100) |

