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

> **Last Updated (Sri Lanka Time):** `2026-12-10 12:34:54 PM`

### National Lottery Board (NLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Sampatha | [ada-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ada-sampatha.txt) | 419 Rows | 20.29 KB |
| Ayubo | [ayubo.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ayubo.txt) | 59 Rows | 2.41 KB |
| Dhana Nidhanaya | [dhana-nidhanaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/dhana-nidhanaya.txt) | 427 Rows | 18.34 KB |
| Govisetha | [govisetha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/govisetha.txt) | 426 Rows | 18.11 KB |
| Handahana | [handahana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/handahana.txt) | 426 Rows | 17.66 KB |
| Lucky 7 | [lucky-7.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/lucky-7.txt) | 0 Rows | 28 Bytes |
| Mahajana Sampatha | [mahajana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mahajana-sampatha.txt) | 426 Rows | 18.22 KB |
| Mega Power | [mega-power.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mega-power.txt) | 426 Rows | 19.33 KB |
| Nlb Jaya | [nlb-jaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/nlb-jaya.txt) | 417 Rows | 16.32 KB |
| Samurdhi Scratch Lottery | [samurdhi-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/samurdhi-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Sevana Scratch Lottery | [sevana-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/sevana-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Suba Dawasak | [suba-dawasak.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/suba-dawasak.txt) | 426 Rows | 19.62 KB |

### Development Lottery Board (DLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Kotipathi | [ada-kotipathi.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/ada-kotipathi.txt) | 1945 Rows | 74.38 KB |
| Jaya Sampatha | [jaya-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jaya-sampatha.txt) | 0 Rows | 28 Bytes |
| Jayoda | [jayoda.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jayoda.txt) | 427 Rows | 16.50 KB |
| Kapruka | [kapruka.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/kapruka.txt) | 1833 Rows | 74.93 KB |
| Lagna Wasana | [lagna-wasana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/lagna-wasana.txt) | 1952 Rows | 72.75 KB |
| Sasiri | [sasiri.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/sasiri.txt) | 1130 Rows | 37.56 KB |
| Shanida | [shanida.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/shanida.txt) | 0 Rows | 28 Bytes |
| Super Ball | [super-ball.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/super-ball.txt) | 1946 Rows | 74.42 KB |
| Supiri Dhana Sampatha | [supiri-dhana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/supiri-dhana-sampatha.txt) | 1104 Rows | 41.15 KB |

---

## 📈 Lottery Data Analytic Report

> **Analytic Report Last Updated:** `2026-12-10 12:34:54 PM` (Sri Lanka Time)
>
> *This table is auto-generated based on the current dataset. It displays the top 5 most frequently drawn numbers and letters (Hits / Total Draws).*

### 🏢 National Lottery Board (NLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Sampatha** | **2** (153/419)<br>**6** (150/419)<br>**5** (146/419)<br>**3** (145/419)<br>**4** (145/419) | **D** (28/419)<br>**G** (26/419)<br>**N** (24/419)<br>**J** (24/419)<br>**Q** (23/419) |
| **Ayubo** | **8** (26/59)<br>**9** (26/59)<br>**0** (22/59)<br>**4** (21/59)<br>**5** (21/59) | **U** (5/59)<br>**Z** (4/59)<br>**T** (4/59)<br>**F** (4/59)<br>**I** (4/59) |
| **Dhana Nidhanaya** | **9** (36/427)<br>**7** (33/427)<br>**19** (32/427)<br>**4** (31/427)<br>**80** (30/427) | **U** (25/427)<br>**W** (23/427)<br>**M** (21/427)<br>**Z** (20/427)<br>**F** (20/427) |
| **Govisetha** | **55** (32/426)<br>**60** (31/426)<br>**10** (29/426)<br>**57** (28/426)<br>**29** (28/426) | **P** (21/426)<br>**I** (21/426)<br>**A** (20/426)<br>**W** (20/426)<br>**X** (20/426) |
| **Handahana** | **55** (39/426)<br>**58** (38/426)<br>**6** (38/426)<br>**11** (35/426)<br>**53** (34/426) | N/A |
| **Mahajana Sampatha** | **2** (212/426)<br>**1** (212/426)<br>**5** (204/426)<br>**6** (204/426)<br>**3** (203/426) | **D** (28/426)<br>**G** (26/426)<br>**J** (24/426)<br>**N** (23/426)<br>**Q** (23/426) |
| **Mega Power** | **13** (48/426)<br>**11** (46/426)<br>**26** (44/426)<br>**3** (42/426)<br>**22** (41/426) | **U** (27/426)<br>**V** (25/426)<br>**T** (24/426)<br>**J** (21/426)<br>**S** (21/426) |
| **Nlb Jaya** | **5** (176/417)<br>**6** (160/417)<br>**2** (157/417)<br>**3** (155/417)<br>**0** (153/417) | **T** (25/417)<br>**G** (24/417)<br>**I** (23/417)<br>**O** (23/417)<br>**P** (22/417) |
| **Suba Dawasak** | **4** (163/426)<br>**3** (151/426)<br>**1** (148/426)<br>**9** (148/426)<br>**8** (145/426) | N/A |

### 🏢 Development Lottery Board (DLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Kotipathi** | **9** (130/1945)<br>**20** (128/1945)<br>**57** (128/1945)<br>**29** (120/1945)<br>**13** (120/1945) | **B** (91/1945)<br>**R** (87/1945)<br>**M** (86/1945)<br>**N** (85/1945)<br>**P** (84/1945) |
| **Jayoda** | **30** (37/427)<br>**3** (32/427)<br>**16** (32/427)<br>**59** (31/427)<br>**64** (31/427) | **G** (26/427)<br>**C** (21/427)<br>**Y** (21/427)<br>**F** (21/427)<br>**U** (20/427) |
| **Kapruka** | **28** (167/1833)<br>**21** (155/1833)<br>**10** (153/1833)<br>**16** (152/1833)<br>**15** (151/1833) | **H** (90/1833)<br>**U** (82/1833)<br>**M** (80/1833)<br>**G** (78/1833)<br>**S** (77/1833) |
| **Lagna Wasana** | **23** (149/1952)<br>**5** (145/1952)<br>**39** (143/1952)<br>**36** (143/1952)<br>**25** (143/1952) | N/A |
| **Sasiri** | **9** (88/1130)<br>**20** (85/1130)<br>**19** (84/1130)<br>**22** (82/1130)<br>**26** (79/1130) | N/A |
| **Super Ball** | **9** (118/1946)<br>**52** (117/1946)<br>**45** (117/1946)<br>**74** (116/1946)<br>**3** (115/1946) | **I** (98/1946)<br>**V** (87/1946)<br>**T** (86/1946)<br>**A** (85/1946)<br>**D** (84/1946) |
| **Supiri Dhana Sampatha** | **0** (556/1104)<br>**2** (548/1104)<br>**3** (544/1104)<br>**7** (540/1104)<br>**5** (522/1104) | **V** (59/1104)<br>**K** (54/1104)<br>**S** (52/1104)<br>**T** (51/1104)<br>**G** (49/1104) |

