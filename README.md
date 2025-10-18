# Yallakora Scraper 🔍

A **Python web scraping project** that automatically extracts daily football match information from [Yallakora](https://www.yallakora.com/), one of the most popular sports websites in the Arab world. This scraper gathers details such as match date, teams, scores, and tournament names — all neatly organized and exportable for analysis.

---

## 🌟 Features

* 🔄 **Automated Data Extraction**: Fetches all football matches for the current day from Yallakora.
* ⏰ **Daily Update Support**: Designed to scrape fresh data every day.
* 🔢 **Structured Output**: Saves match data in a clean and organized format (CSV or JSON).
* 👨‍💻 **Easy to Use**: Simple and efficient Python script that runs in seconds.
* 📊 **Data-Ready for Analysis**: Ideal for sports data analytics, dashboards, or machine learning experiments.

---

## 🔧 Technologies Used

* **Python 3**
* **BeautifulSoup4** (for HTML parsing)
* **Requests** (for fetching website content)
* **Pandas** (for structuring and exporting data)

---

## 🔖 Installation & Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/kirlosmagdy/Yallakora_Scraper.git
   cd Yallakora_Scraper
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the scraper:**

   ```bash
   python yallakora_scraper.py
   ```

4. **Output:**

   * A CSV file containing all matches of the day will be generated in the project directory.

---

## 🔍 Example Output

| Date       | Match                    | Time  | Score | Tournament              |
| ---------- | ------------------------ | ----- | ----- | ----------------------- |
| 2025-10-18 | Al Ahly vs Zamalek       | 21:00 | 2 - 1 | Egyptian Premier League |
| 2025-10-18 | Barcelona vs Real Madrid | 22:00 | 3 - 2 | La Liga                 |

---

## 💡 Future Enhancements

* 📅 Add support for scraping match results for past or upcoming days.
* 🔎 Include player statistics and lineups.
* 🔤 Automate daily scraping using a scheduler or cron job.

---

## 👤 Author

**Kirlos Magdy**
Junior Data Engineer | Python Developer | Web Scraping Enthusiast
✨ [GitHub](https://github.com/kirlosmagdy) | [LinkedIn](https://www.linkedin.com/in/kirlosmagdy)

---

## 💪 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to open a pull request or create an issue to improve this project.

---

## 🛠️ License

This project is licensed under the **MIT License** — feel free to use and modify it as you wish.
