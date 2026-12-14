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

> **Last Updated (Sri Lanka Time):** `2026-12-14 12:39:23 PM`

### National Lottery Board (NLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Sampatha | [ada-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ada-sampatha.txt) | 423 Rows | 20.49 KB |
| Ayubo | [ayubo.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ayubo.txt) | 63 Rows | 2.57 KB |
| Dhana Nidhanaya | [dhana-nidhanaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/dhana-nidhanaya.txt) | 431 Rows | 18.52 KB |
| Govisetha | [govisetha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/govisetha.txt) | 430 Rows | 18.28 KB |
| Handahana | [handahana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/handahana.txt) | 430 Rows | 17.83 KB |
| Lucky 7 | [lucky-7.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/lucky-7.txt) | 0 Rows | 28 Bytes |
| Mahajana Sampatha | [mahajana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mahajana-sampatha.txt) | 430 Rows | 18.40 KB |
| Mega Power | [mega-power.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mega-power.txt) | 430 Rows | 19.52 KB |
| Nlb Jaya | [nlb-jaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/nlb-jaya.txt) | 421 Rows | 16.48 KB |
| Samurdhi Scratch Lottery | [samurdhi-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/samurdhi-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Sevana Scratch Lottery | [sevana-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/sevana-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Suba Dawasak | [suba-dawasak.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/suba-dawasak.txt) | 430 Rows | 19.83 KB |

### Development Lottery Board (DLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Kotipathi | [ada-kotipathi.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/ada-kotipathi.txt) | 1949 Rows | 74.54 KB |
| Jaya Sampatha | [jaya-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jaya-sampatha.txt) | 0 Rows | 28 Bytes |
| Jayoda | [jayoda.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jayoda.txt) | 427 Rows | 16.50 KB |
| Kapruka | [kapruka.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/kapruka.txt) | 1837 Rows | 75.09 KB |
| Lagna Wasana | [lagna-wasana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/lagna-wasana.txt) | 1956 Rows | 72.89 KB |
| Sasiri | [sasiri.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/sasiri.txt) | 1134 Rows | 37.70 KB |
| Shanida | [shanida.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/shanida.txt) | 0 Rows | 28 Bytes |
| Super Ball | [super-ball.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/super-ball.txt) | 1950 Rows | 74.57 KB |
| Supiri Dhana Sampatha | [supiri-dhana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/supiri-dhana-sampatha.txt) | 1108 Rows | 41.31 KB |

---

## 📈 Lottery Data Analytic Report

> **Analytic Report Last Updated:** `2026-12-14 12:39:23 PM` (Sri Lanka Time)
>
> *This table is auto-generated based on the current dataset. It displays the top 5 most frequently drawn numbers and letters (Hits / Total Draws).*

### 🏢 National Lottery Board (NLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Sampatha** | **2** (154/423)<br>**6** (151/423)<br>**3** (147/423)<br>**5** (147/423)<br>**4** (147/423) | **D** (28/423)<br>**G** (26/423)<br>**J** (25/423)<br>**N** (24/423)<br>**Q** (23/423) |
| **Ayubo** | **9** (27/63)<br>**8** (26/63)<br>**0** (25/63)<br>**1** (23/63)<br>**7** (22/63) | **U** (5/63)<br>**Z** (4/63)<br>**T** (4/63)<br>**F** (4/63)<br>**I** (4/63) |
| **Dhana Nidhanaya** | **9** (36/431)<br>**7** (34/431)<br>**19** (32/431)<br>**4** (31/431)<br>**80** (30/431) | **U** (26/431)<br>**W** (23/431)<br>**M** (21/431)<br>**Z** (20/431)<br>**F** (20/431) |
| **Govisetha** | **55** (32/430)<br>**60** (31/430)<br>**10** (29/430)<br>**57** (28/430)<br>**29** (28/430) | **I** (22/430)<br>**P** (21/430)<br>**A** (20/430)<br>**W** (20/430)<br>**X** (20/430) |
| **Handahana** | **55** (39/430)<br>**58** (38/430)<br>**6** (38/430)<br>**11** (36/430)<br>**60** (34/430) | N/A |
| **Mahajana Sampatha** | **2** (214/430)<br>**1** (213/430)<br>**3** (206/430)<br>**6** (206/430)<br>**4** (205/430) | **D** (28/430)<br>**G** (26/430)<br>**J** (25/430)<br>**N** (23/430)<br>**Q** (23/430) |
| **Mega Power** | **13** (48/430)<br>**11** (47/430)<br>**26** (45/430)<br>**3** (42/430)<br>**5** (42/430) | **U** (27/430)<br>**T** (25/430)<br>**V** (25/430)<br>**J** (21/430)<br>**S** (21/430) |
| **Nlb Jaya** | **5** (178/421)<br>**6** (162/421)<br>**3** (157/421)<br>**2** (157/421)<br>**0** (155/421) | **T** (25/421)<br>**G** (25/421)<br>**P** (23/421)<br>**I** (23/421)<br>**O** (23/421) |
| **Suba Dawasak** | **4** (166/430)<br>**3** (152/430)<br>**1** (150/430)<br>**9** (150/430)<br>**2** (147/430) | N/A |

### 🏢 Development Lottery Board (DLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Kotipathi** | **9** (130/1949)<br>**20** (130/1949)<br>**57** (129/1949)<br>**29** (120/1949)<br>**13** (120/1949) | **B** (91/1949)<br>**R** (87/1949)<br>**M** (86/1949)<br>**N** (85/1949)<br>**P** (84/1949) |
| **Jayoda** | **30** (37/427)<br>**3** (32/427)<br>**16** (32/427)<br>**59** (31/427)<br>**64** (31/427) | **G** (26/427)<br>**C** (21/427)<br>**Y** (21/427)<br>**F** (21/427)<br>**U** (20/427) |
| **Kapruka** | **28** (167/1837)<br>**21** (155/1837)<br>**10** (153/1837)<br>**16** (152/1837)<br>**15** (151/1837) | **H** (90/1837)<br>**U** (83/1837)<br>**M** (80/1837)<br>**G** (78/1837)<br>**S** (77/1837) |
| **Lagna Wasana** | **23** (149/1956)<br>**5** (146/1956)<br>**39** (143/1956)<br>**36** (143/1956)<br>**25** (143/1956) | N/A |
| **Sasiri** | **9** (88/1134)<br>**20** (86/1134)<br>**19** (85/1134)<br>**22** (82/1134)<br>**26** (79/1134) | N/A |
| **Super Ball** | **52** (118/1950)<br>**9** (118/1950)<br>**45** (118/1950)<br>**74** (117/1950)<br>**3** (116/1950) | **I** (98/1950)<br>**V** (87/1950)<br>**T** (86/1950)<br>**D** (85/1950)<br>**A** (85/1950) |
| **Supiri Dhana Sampatha** | **0** (559/1108)<br>**2** (550/1108)<br>**3** (544/1108)<br>**7** (541/1108)<br>**5** (524/1108) | **V** (59/1108)<br>**K** (54/1108)<br>**S** (52/1108)<br>**T** (52/1108)<br>**G** (49/1108) |

