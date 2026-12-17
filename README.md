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

> **Last Updated (Sri Lanka Time):** `2026-12-18 02:56:53 AM`

### National Lottery Board (NLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Sampatha | [ada-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ada-sampatha.txt) | 427 Rows | 20.69 KB |
| Ayubo | [ayubo.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ayubo.txt) | 67 Rows | 2.73 KB |
| Dhana Nidhanaya | [dhana-nidhanaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/dhana-nidhanaya.txt) | 435 Rows | 18.70 KB |
| Govisetha | [govisetha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/govisetha.txt) | 434 Rows | 18.46 KB |
| Handahana | [handahana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/handahana.txt) | 434 Rows | 18.00 KB |
| Lucky 7 | [lucky-7.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/lucky-7.txt) | 0 Rows | 28 Bytes |
| Mahajana Sampatha | [mahajana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mahajana-sampatha.txt) | 434 Rows | 18.58 KB |
| Mega Power | [mega-power.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mega-power.txt) | 434 Rows | 19.71 KB |
| Nlb Jaya | [nlb-jaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/nlb-jaya.txt) | 425 Rows | 16.65 KB |
| Samurdhi Scratch Lottery | [samurdhi-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/samurdhi-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Sevana Scratch Lottery | [sevana-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/sevana-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Suba Dawasak | [suba-dawasak.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/suba-dawasak.txt) | 434 Rows | 20.05 KB |

### Development Lottery Board (DLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Kotipathi | [ada-kotipathi.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/ada-kotipathi.txt) | 1953 Rows | 74.69 KB |
| Jaya Sampatha | [jaya-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jaya-sampatha.txt) | 0 Rows | 28 Bytes |
| Jayoda | [jayoda.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jayoda.txt) | 427 Rows | 16.50 KB |
| Kapruka | [kapruka.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/kapruka.txt) | 1841 Rows | 75.26 KB |
| Lagna Wasana | [lagna-wasana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/lagna-wasana.txt) | 1960 Rows | 73.04 KB |
| Sasiri | [sasiri.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/sasiri.txt) | 1138 Rows | 37.84 KB |
| Shanida | [shanida.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/shanida.txt) | 0 Rows | 28 Bytes |
| Super Ball | [super-ball.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/super-ball.txt) | 1954 Rows | 74.73 KB |
| Supiri Dhana Sampatha | [supiri-dhana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/supiri-dhana-sampatha.txt) | 1112 Rows | 41.46 KB |

---

## 📈 Lottery Data Analytic Report

> **Analytic Report Last Updated:** `2026-12-18 02:56:53 AM` (Sri Lanka Time)
>
> *This table is auto-generated based on the current dataset. It displays the top 5 most frequently drawn numbers and letters (Hits / Total Draws).*

### 🏢 National Lottery Board (NLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Sampatha** | **2** (155/427)<br>**6** (153/427)<br>**5** (149/427)<br>**3** (148/427)<br>**4** (147/427) | **D** (28/427)<br>**G** (26/427)<br>**J** (25/427)<br>**N** (24/427)<br>**Q** (23/427) |
| **Ayubo** | **9** (29/67)<br>**8** (27/67)<br>**0** (27/67)<br>**7** (24/67)<br>**1** (24/67) | **T** (5/67)<br>**U** (5/67)<br>**Q** (5/67)<br>**Z** (4/67)<br>**F** (4/67) |
| **Dhana Nidhanaya** | **9** (36/435)<br>**7** (34/435)<br>**4** (32/435)<br>**19** (32/435)<br>**80** (30/435) | **U** (26/435)<br>**W** (23/435)<br>**Z** (21/435)<br>**M** (21/435)<br>**F** (20/435) |
| **Govisetha** | **55** (33/434)<br>**60** (32/434)<br>**10** (29/434)<br>**57** (28/434)<br>**29** (28/434) | **I** (22/434)<br>**A** (21/434)<br>**P** (21/434)<br>**W** (20/434)<br>**U** (20/434) |
| **Handahana** | **55** (39/434)<br>**6** (39/434)<br>**58** (38/434)<br>**11** (37/434)<br>**56** (35/434) | N/A |
| **Mahajana Sampatha** | **2** (215/434)<br>**1** (214/434)<br>**4** (208/434)<br>**5** (208/434)<br>**6** (208/434) | **D** (28/434)<br>**G** (26/434)<br>**J** (25/434)<br>**N** (23/434)<br>**Q** (23/434) |
| **Mega Power** | **13** (48/434)<br>**11** (47/434)<br>**26** (46/434)<br>**3** (42/434)<br>**5** (42/434) | **U** (27/434)<br>**T** (25/434)<br>**V** (25/434)<br>**K** (21/434)<br>**J** (21/434) |
| **Nlb Jaya** | **5** (180/425)<br>**6** (164/425)<br>**2** (158/425)<br>**3** (157/425)<br>**0** (157/425) | **T** (25/425)<br>**G** (25/425)<br>**P** (23/425)<br>**I** (23/425)<br>**O** (23/425) |
| **Suba Dawasak** | **4** (169/434)<br>**3** (154/434)<br>**9** (152/434)<br>**1** (150/434)<br>**8** (148/434) | N/A |

### 🏢 Development Lottery Board (DLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Kotipathi** | **9** (130/1953)<br>**20** (130/1953)<br>**57** (130/1953)<br>**13** (121/1953)<br>**29** (120/1953) | **B** (91/1953)<br>**R** (87/1953)<br>**M** (86/1953)<br>**N** (85/1953)<br>**P** (84/1953) |
| **Jayoda** | **30** (37/427)<br>**3** (32/427)<br>**16** (32/427)<br>**59** (31/427)<br>**64** (31/427) | **G** (26/427)<br>**C** (21/427)<br>**Y** (21/427)<br>**F** (21/427)<br>**U** (20/427) |
| **Kapruka** | **28** (167/1841)<br>**21** (156/1841)<br>**10** (154/1841)<br>**16** (152/1841)<br>**15** (151/1841) | **H** (90/1841)<br>**U** (83/1841)<br>**M** (81/1841)<br>**G** (78/1841)<br>**S** (77/1841) |
| **Lagna Wasana** | **23** (149/1960)<br>**5** (146/1960)<br>**25** (145/1960)<br>**39** (143/1960)<br>**36** (143/1960) | N/A |
| **Sasiri** | **9** (88/1138)<br>**20** (86/1138)<br>**19** (86/1138)<br>**22** (84/1138)<br>**26** (79/1138) | N/A |
| **Super Ball** | **52** (118/1954)<br>**9** (118/1954)<br>**45** (118/1954)<br>**3** (117/1954)<br>**74** (117/1954) | **I** (98/1954)<br>**V** (87/1954)<br>**T** (86/1954)<br>**A** (86/1954)<br>**D** (85/1954) |
| **Supiri Dhana Sampatha** | **0** (561/1112)<br>**2** (551/1112)<br>**3** (547/1112)<br>**7** (542/1112)<br>**5** (525/1112) | **V** (60/1112)<br>**K** (54/1112)<br>**S** (52/1112)<br>**T** (52/1112)<br>**A** (50/1112) |

