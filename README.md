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

> **Last Updated (Sri Lanka Time):** `2026-11-30 04:48:07 AM`

### National Lottery Board (NLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Sampatha | [ada-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ada-sampatha.txt) | 409 Rows | 19.79 KB |
| Ayubo | [ayubo.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ayubo.txt) | 49 Rows | 2.01 KB |
| Dhana Nidhanaya | [dhana-nidhanaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/dhana-nidhanaya.txt) | 417 Rows | 17.90 KB |
| Govisetha | [govisetha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/govisetha.txt) | 416 Rows | 17.67 KB |
| Handahana | [handahana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/handahana.txt) | 416 Rows | 17.23 KB |
| Lucky 7 | [lucky-7.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/lucky-7.txt) | 0 Rows | 28 Bytes |
| Mahajana Sampatha | [mahajana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mahajana-sampatha.txt) | 416 Rows | 17.74 KB |
| Mega Power | [mega-power.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mega-power.txt) | 416 Rows | 18.86 KB |
| Nlb Jaya | [nlb-jaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/nlb-jaya.txt) | 407 Rows | 15.92 KB |
| Samurdhi Scratch Lottery | [samurdhi-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/samurdhi-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Sevana Scratch Lottery | [sevana-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/sevana-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Suba Dawasak | [suba-dawasak.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/suba-dawasak.txt) | 416 Rows | 19.08 KB |

### Development Lottery Board (DLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Kotipathi | [ada-kotipathi.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/ada-kotipathi.txt) | 1935 Rows | 74.00 KB |
| Jaya Sampatha | [jaya-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jaya-sampatha.txt) | 0 Rows | 28 Bytes |
| Jayoda | [jayoda.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jayoda.txt) | 427 Rows | 16.50 KB |
| Kapruka | [kapruka.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/kapruka.txt) | 1823 Rows | 74.52 KB |
| Lagna Wasana | [lagna-wasana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/lagna-wasana.txt) | 1942 Rows | 72.37 KB |
| Sasiri | [sasiri.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/sasiri.txt) | 1120 Rows | 37.22 KB |
| Shanida | [shanida.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/shanida.txt) | 0 Rows | 28 Bytes |
| Super Ball | [super-ball.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/super-ball.txt) | 1936 Rows | 74.04 KB |
| Supiri Dhana Sampatha | [supiri-dhana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/supiri-dhana-sampatha.txt) | 1094 Rows | 40.77 KB |

---

## 📈 Lottery Data Analytic Report

> **Analytic Report Last Updated:** `2026-11-30 04:48:07 AM` (Sri Lanka Time)
>
> *This table is auto-generated based on the current dataset. It displays the top 5 most frequently drawn numbers and letters (Hits / Total Draws).*

### 🏢 National Lottery Board (NLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Sampatha** | **2** (148/409)<br>**6** (147/409)<br>**5** (144/409)<br>**8** (144/409)<br>**3** (143/409) | **D** (27/409)<br>**G** (26/409)<br>**N** (23/409)<br>**J** (23/409)<br>**Q** (22/409) |
| **Ayubo** | **8** (22/49)<br>**9** (21/49)<br>**5** (20/49)<br>**7** (19/49)<br>**0** (16/49) | **T** (4/49)<br>**U** (4/49)<br>**A** (3/49)<br>**Z** (3/49)<br>**I** (3/49) |
| **Dhana Nidhanaya** | **9** (36/417)<br>**4** (31/417)<br>**7** (31/417)<br>**19** (31/417)<br>**80** (30/417) | **U** (24/417)<br>**W** (22/417)<br>**M** (21/417)<br>**Z** (20/417)<br>**F** (20/417) |
| **Govisetha** | **55** (32/416)<br>**10** (29/416)<br>**29** (28/416)<br>**60** (27/416)<br>**32** (27/416) | **P** (21/416)<br>**I** (21/416)<br>**A** (19/416)<br>**W** (19/416)<br>**C** (19/416) |
| **Handahana** | **58** (37/416)<br>**55** (37/416)<br>**6** (37/416)<br>**11** (34/416)<br>**53** (34/416) | N/A |
| **Mahajana Sampatha** | **2** (205/416)<br>**1** (205/416)<br>**5** (201/416)<br>**8** (200/416)<br>**3** (199/416) | **D** (27/416)<br>**G** (26/416)<br>**J** (23/416)<br>**N** (22/416)<br>**Q** (22/416) |
| **Mega Power** | **13** (47/416)<br>**11** (45/416)<br>**3** (42/416)<br>**26** (42/416)<br>**4** (41/416) | **U** (27/416)<br>**V** (24/416)<br>**T** (23/416)<br>**K** (20/416)<br>**J** (20/416) |
| **Nlb Jaya** | **5** (171/407)<br>**6** (157/407)<br>**2** (155/407)<br>**0** (153/407)<br>**3** (150/407) | **T** (24/407)<br>**G** (24/407)<br>**O** (23/407)<br>**I** (22/407)<br>**P** (19/407) |
| **Suba Dawasak** | **4** (159/416)<br>**3** (147/416)<br>**1** (146/416)<br>**2** (145/416)<br>**9** (144/416) | N/A |

### 🏢 Development Lottery Board (DLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Kotipathi** | **9** (129/1935)<br>**20** (127/1935)<br>**57** (126/1935)<br>**29** (120/1935)<br>**13** (120/1935) | **B** (91/1935)<br>**R** (87/1935)<br>**M** (85/1935)<br>**P** (84/1935)<br>**N** (84/1935) |
| **Jayoda** | **30** (37/427)<br>**3** (32/427)<br>**16** (32/427)<br>**59** (31/427)<br>**64** (31/427) | **G** (26/427)<br>**C** (21/427)<br>**Y** (21/427)<br>**F** (21/427)<br>**U** (20/427) |
| **Kapruka** | **28** (167/1823)<br>**21** (155/1823)<br>**16** (152/1823)<br>**10** (152/1823)<br>**15** (151/1823) | **H** (90/1823)<br>**U** (82/1823)<br>**M** (80/1823)<br>**G** (78/1823)<br>**S** (77/1823) |
| **Lagna Wasana** | **23** (147/1942)<br>**5** (145/1942)<br>**39** (143/1942)<br>**36** (143/1942)<br>**25** (143/1942) | N/A |
| **Sasiri** | **9** (87/1120)<br>**20** (85/1120)<br>**19** (83/1120)<br>**22** (82/1120)<br>**26** (79/1120) | N/A |
| **Super Ball** | **52** (117/1936)<br>**9** (116/1936)<br>**45** (116/1936)<br>**3** (115/1936)<br>**74** (115/1936) | **I** (97/1936)<br>**V** (86/1936)<br>**T** (86/1936)<br>**A** (85/1936)<br>**D** (84/1936) |
| **Supiri Dhana Sampatha** | **0** (550/1094)<br>**2** (542/1094)<br>**3** (541/1094)<br>**7** (535/1094)<br>**5** (517/1094) | **V** (58/1094)<br>**K** (54/1094)<br>**S** (52/1094)<br>**T** (51/1094)<br>**G** (49/1094) |

