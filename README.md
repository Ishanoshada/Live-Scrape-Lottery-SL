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

> **Last Updated (Sri Lanka Time):** `2026-12-02 08:06:04 PM`

### National Lottery Board (NLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Sampatha | [ada-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ada-sampatha.txt) | 411 Rows | 19.89 KB |
| Ayubo | [ayubo.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/ayubo.txt) | 51 Rows | 2.09 KB |
| Dhana Nidhanaya | [dhana-nidhanaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/dhana-nidhanaya.txt) | 419 Rows | 17.99 KB |
| Govisetha | [govisetha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/govisetha.txt) | 418 Rows | 17.75 KB |
| Handahana | [handahana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/handahana.txt) | 418 Rows | 17.31 KB |
| Lucky 7 | [lucky-7.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/lucky-7.txt) | 0 Rows | 28 Bytes |
| Mahajana Sampatha | [mahajana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mahajana-sampatha.txt) | 418 Rows | 17.82 KB |
| Mega Power | [mega-power.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/mega-power.txt) | 418 Rows | 18.96 KB |
| Nlb Jaya | [nlb-jaya.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/nlb-jaya.txt) | 409 Rows | 16.00 KB |
| Samurdhi Scratch Lottery | [samurdhi-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/samurdhi-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Sevana Scratch Lottery | [sevana-scratch-lottery.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/sevana-scratch-lottery.txt) | 0 Rows | 28 Bytes |
| Suba Dawasak | [suba-dawasak.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/nlb_txt/suba-dawasak.txt) | 416 Rows | 19.08 KB |

### Development Lottery Board (DLB)
| Lottery Name | File Link | Data Length | File Size |
| :--- | :--- | :--- | :--- |
| Ada Kotipathi | [ada-kotipathi.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/ada-kotipathi.txt) | 1937 Rows | 74.08 KB |
| Jaya Sampatha | [jaya-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jaya-sampatha.txt) | 0 Rows | 28 Bytes |
| Jayoda | [jayoda.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/jayoda.txt) | 427 Rows | 16.50 KB |
| Kapruka | [kapruka.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/kapruka.txt) | 1825 Rows | 74.60 KB |
| Lagna Wasana | [lagna-wasana.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/lagna-wasana.txt) | 1944 Rows | 72.45 KB |
| Sasiri | [sasiri.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/sasiri.txt) | 1122 Rows | 37.28 KB |
| Shanida | [shanida.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/shanida.txt) | 0 Rows | 28 Bytes |
| Super Ball | [super-ball.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/super-ball.txt) | 1938 Rows | 74.11 KB |
| Supiri Dhana Sampatha | [supiri-dhana-sampatha.txt](https://github.com/Ishanoshada/Live-Scrape-Lottery-SL/blob/main/dlb_txt/supiri-dhana-sampatha.txt) | 1096 Rows | 40.85 KB |

---

## 📈 Lottery Data Analytic Report

> **Analytic Report Last Updated:** `2026-12-02 08:06:04 PM` (Sri Lanka Time)
>
> *This table is auto-generated based on the current dataset. It displays the top 5 most frequently drawn numbers and letters (Hits / Total Draws).*

### 🏢 National Lottery Board (NLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Sampatha** | **2** (149/411)<br>**6** (148/411)<br>**5** (145/411)<br>**8** (144/411)<br>**3** (143/411) | **D** (27/411)<br>**G** (26/411)<br>**N** (24/411)<br>**J** (23/411)<br>**Q** (22/411) |
| **Ayubo** | **8** (24/51)<br>**9** (23/51)<br>**5** (20/51)<br>**7** (20/51)<br>**0** (17/51) | **T** (4/51)<br>**U** (4/51)<br>**A** (3/51)<br>**Z** (3/51)<br>**F** (3/51) |
| **Dhana Nidhanaya** | **9** (36/419)<br>**4** (31/419)<br>**7** (31/419)<br>**19** (31/419)<br>**80** (30/419) | **U** (24/419)<br>**W** (22/419)<br>**M** (21/419)<br>**Z** (20/419)<br>**F** (20/419) |
| **Govisetha** | **55** (32/418)<br>**10** (29/418)<br>**60** (28/418)<br>**29** (28/418)<br>**32** (27/418) | **P** (21/418)<br>**I** (21/418)<br>**A** (19/418)<br>**W** (19/418)<br>**C** (19/418) |
| **Handahana** | **55** (38/418)<br>**58** (37/418)<br>**6** (37/418)<br>**11** (34/418)<br>**53** (34/418) | N/A |
| **Mahajana Sampatha** | **2** (206/418)<br>**1** (206/418)<br>**5** (202/418)<br>**8** (201/418)<br>**9** (200/418) | **D** (27/418)<br>**G** (26/418)<br>**N** (23/418)<br>**J** (23/418)<br>**Q** (22/418) |
| **Mega Power** | **13** (47/418)<br>**11** (45/418)<br>**3** (42/418)<br>**26** (42/418)<br>**4** (41/418) | **U** (27/418)<br>**V** (24/418)<br>**T** (23/418)<br>**K** (20/418)<br>**J** (20/418) |
| **Nlb Jaya** | **5** (172/409)<br>**6** (158/409)<br>**2** (155/409)<br>**0** (153/409)<br>**3** (150/409) | **T** (25/409)<br>**G** (24/409)<br>**O** (23/409)<br>**I** (22/409)<br>**P** (20/409) |
| **Suba Dawasak** | **4** (159/416)<br>**3** (147/416)<br>**1** (146/416)<br>**2** (145/416)<br>**9** (144/416) | N/A |

### 🏢 Development Lottery Board (DLB)

| Lottery Name | 🔥 Top 5 Numbers (Hits/Total) | 🔠 Top 5 Letters (Hits/Total) |
| :--- | :--- | :--- |
| **Ada Kotipathi** | **9** (129/1937)<br>**20** (127/1937)<br>**57** (126/1937)<br>**29** (120/1937)<br>**13** (120/1937) | **B** (91/1937)<br>**R** (87/1937)<br>**N** (85/1937)<br>**M** (85/1937)<br>**P** (84/1937) |
| **Jayoda** | **30** (37/427)<br>**3** (32/427)<br>**16** (32/427)<br>**59** (31/427)<br>**64** (31/427) | **G** (26/427)<br>**C** (21/427)<br>**Y** (21/427)<br>**F** (21/427)<br>**U** (20/427) |
| **Kapruka** | **28** (167/1825)<br>**21** (155/1825)<br>**16** (152/1825)<br>**10** (152/1825)<br>**15** (151/1825) | **H** (90/1825)<br>**U** (82/1825)<br>**M** (80/1825)<br>**G** (78/1825)<br>**S** (77/1825) |
| **Lagna Wasana** | **23** (148/1944)<br>**5** (145/1944)<br>**39** (143/1944)<br>**36** (143/1944)<br>**25** (143/1944) | N/A |
| **Sasiri** | **9** (87/1122)<br>**20** (85/1122)<br>**19** (83/1122)<br>**22** (82/1122)<br>**26** (79/1122) | N/A |
| **Super Ball** | **52** (117/1938)<br>**9** (117/1938)<br>**45** (117/1938)<br>**74** (116/1938)<br>**3** (115/1938) | **I** (98/1938)<br>**V** (86/1938)<br>**T** (86/1938)<br>**A** (85/1938)<br>**D** (84/1938) |
| **Supiri Dhana Sampatha** | **0** (550/1096)<br>**2** (543/1096)<br>**3** (542/1096)<br>**7** (535/1096)<br>**5** (519/1096) | **V** (58/1096)<br>**K** (54/1096)<br>**S** (52/1096)<br>**T** (51/1096)<br>**G** (49/1096) |

