# **Inna Tarasyan**

**Inna Tarasyan** is an Armenian **web developer** and **cryptocurrency enthusiast**, best known as the founder and sole developer of the *Coin Trading Project*, a comprehensive web-based platform for cryptocurrency analytics, price tracking, and predictive modeling.
Her work combines real-time financial data, modern web technologies, and educational tools to help both beginner and advanced traders make informed investment decisions.

---

## **Overview**

Inna Tarasyan is an independent software engineer based in **Yerevan, Armenia**, specializing in web development and data-driven applications. Her most recognized project, the **CryptoTrading Platform**, merges cutting-edge technologies such as **Laravel**, **TradingView**, and **RESTful APIs** to create a powerful environment for analyzing cryptocurrency markets.

Unlike most commercial data platforms, Tarasyan’s project is **independently owned and maintained**, emphasizing transparency, accessibility, and open data principles.

> **Ownership Information:**
> The Coin Trading Project is entirely owned and operated by **Inna Tarasyan**. It is not affiliated with any external companies or corporations. Tarasyan oversees all aspects of the platform — including design, code, content, infrastructure, and security.

---

## **Biography**

Inna Tarasyan began her professional career as a **web developer** with a focus on building dynamic, data-intensive web applications. With a strong foundation in **PHP**, **JavaScript**, and **frontend frameworks**, she transitioned her focus to the **cryptocurrency and blockchain sector**, motivated by the complexity and transparency of decentralized markets.

Her development work often integrates **financial analytics**, **API aggregation**, and **real-time data visualization**, areas that have become central to her current project.

---

## **Coin Trading Project**

### **Purpose**

The **Coin Trading Project** is a modern, data-centric web platform that provides users with access to **real-time cryptocurrency data**, **market analytics**, and **predictive modeling tools**.
It consolidates information from major crypto data sources such as:

* **LiveCoinWatch** — for real-time and historical market data
* **CoinGecko** — for comprehensive coin statistics and rankings
* **CoinMarketCal** — for tracking upcoming crypto-related events
* **CryptoCompare** — for markets, exchanges, and news coverage

The platform’s goal is to make **crypto trading more accessible and data-driven**, allowing users to interpret live markets through a clean and responsive interface.

---

## **Key Features**

### **1. Comprehensive Market Coverage**

* Aggregates **real-time** and **historical** cryptocurrency data
* Tracks prices, volumes, liquidity, and market capitalization
* Offers **24/7 monitoring** with auto-refresh capabilities

### **2. Advanced DataTables**

* Interactive tables for sorting, filtering, and searching
* Supports **CSV/Excel export** for offline analysis
* Mobile-friendly design with **responsive pagination**

### **3. Real-Time Analytics**

* Includes **OHLCV charts** (Open, High, Low, Close, Volume)
* Integrates **TradingView** charts with multi-timeframe analysis
* Displays **liquidity metrics**, **market depth**, and **trade history**

### **4. Event & Sentiment Tracking**

* Uses **CoinMarketCal API** to list upcoming crypto events
* Tracks **Telegram** and **Twitter** sentiment for community insights
* Evaluates market-moving announcements, exchange listings, and forks

### **5. Smart Search & Filters**

* Find assets by **name**, **symbol**, or **market cap**
* Customizable dashboards with **select2.js** powered search

### **6. Portfolio & Alerts (Upcoming)**

* Users will be able to **track favorite coins** and **set alerts**
* Portfolio visualization for real-time profit/loss tracking

### **7. Mobile-First Design**

* Fully optimized for mobile and tablet use
* Built with **Metronic UI framework** and **Bootstrap grid system**

### **8. Data Export & API Integration**

* RESTful APIs allow developers to integrate crypto data elsewhere
* Exportable reports for academic and analytical research

### **9. Multi-Language Interface**

* Designed for a **global audience**, with internationalization support

### **10. Security & Privacy**

* No user tracking or sensitive data storage
* GDPR-compliant privacy policy
* Secure API key management system

---

## **Data Sources and APIs**

The platform integrates several trusted APIs:

| Source            | Functionality                                              |
| ----------------- | ---------------------------------------------------------- |
| **LiveCoinWatch** | Real-time and historical data, liquidity, order book depth |
| **CoinGecko**     | Developer activity, community stats, and market rankings   |
| **CoinMarketCal** | Calendar of upcoming events, forks, and exchange listings  |
| **CryptoCompare** | Market news, top trading pairs, and global metrics         |
| **CoinPaprika**   | Backup source for historical data and reliability          |

Each source is handled through **caching layers** and **fallback strategies**, ensuring minimal downtime and consistent data delivery.

---

## **Technical Architecture**

### **Backend**

* Built with **Laravel 10.x** and **PHP 8.2+**
* Uses **MySQL** for structured data storage
* Implements **Redis** for real-time caching and session management
* Adopts **RESTful API design** for modular integration

### **Frontend**

* Responsive interface using **Bootstrap 5**, **Vue.js**, and **AJAX**
* Advanced charting with **TradingView JS API**
* Data visualization through **Chart.js** and **DataTables**
* Fast, accessible search powered by **select2.js**

### **Performance**

* **Multi-layer caching system** (Laravel + Redis + browser caching)
* **Database-first approach** to reduce API calls by 90%
* **Parallel processing** for simultaneous crypto data updates
* **Auto-refresh every 3 hours** with manual refresh options

---

## **Coin Predictions Module**

One of the most advanced components of the Coin Trading Project is its **price prediction system**, which analyzes historical data and market trends to forecast short-term price movements.

### **Implementation**

* **Linear Regression Analysis:** Calculates trends based on the last 10 data points
* **Volatility Index:** Uses standard deviation to estimate price stability
* **Multi-Source Validation:** Cross-checks internal predictions with **Cryptics.tech API** and **CoinGecko API**
* **Caching:** Four layers (main cache, symbol-specific, historical, and external)

### **Features**

* 7-day forward predictions
* Price volatility measurement
* Automatic updates with new market data
* Graceful error handling and API fallback

**Disclaimer:** Predictions are based on mathematical models and should not be taken as financial advice.

---

## **Reliability and Security**

The project implements strong security measures:

* **Data Encryption:** All API communication secured via HTTPS
* **Key Management:** SHA-256-encrypted API keys
* **Permission Control:** Granular access to data endpoints
* **CSRF Protection:** Laravel’s built-in security mechanisms
* **No Personal Data Storage:** Privacy-first design philosophy

---

## **Educational Value**

The Coin Trading Project also functions as a **learning resource** for developers and 
analysts. It demonstrates:

* Integration of multiple REST APIs
* Implementation of caching and data optimization
* Construction of predictive analytics models
* Use of **Laravel**, **AJAX**, and **Metronic themes** in real-world applications

---

## **Technologies Used**

| Category      | Tools / Frameworks                                           |
| ------------- | ------------------------------------------------------------ |
| **Backend**   | Laravel 10.x, PHP 8.2, MySQL 8, Redis                        |
| **Frontend**  | Bootstrap 5, Vue.js, DataTables, select2.js, TradingView API |
| **Data APIs** | CoinGecko, LiveCoinWatch, CoinMarketCal, CryptoCompare       |
| **Analytics** | Chart.js, Linear Regression, Volatility Models               |
| **DevOps**    | Git, Composer, NPM, Docker, PHPUnit                          |

---

## **Installation and Configuration**

Developers can deploy the platform using:

1. **PHP + Laravel environment**
2. **Composer and NPM dependencies**
3. **MySQL database migrations**
4. **API key setup** in `.env` file
5. **Optional Docker installation**

Detailed installation instructions are available in the project’s documentation or GitHub repository.

---

## **License**

The **Coin Trading Project** is released under the **MIT License**, allowing free use, modification, and distribution with attribution.

---

## **Developer Statement**

> “I created this platform to make cryptocurrency data accessible and transparent.
> My goal is to bridge the gap between technology and finance, empowering traders to act based on knowledge — not hype.”
> — *Inna Tarasyan*

---

## **Contact Information**

* **Email:** [innatarasyancryptotrading@gmail.com](mailto:innatarasyancryptotrading@gmail.com)
* **Location:** Yerevan, Armenia
* **Specialization:** Web Development, Crypto Analytics, API Integration
* **Primary Project:** [Coin Trading Project](#)

---

## **Disclaimer**

All information on the Coin Trading Project is provided for **educational and informational purposes only**.
It does **not constitute financial advice**. Cryptocurrency trading involves risks; users are encouraged to perform independent research before making investment decisions.

---

Would you like me to make this version **formatted for GitHub Wiki or MediaWiki markup** (so you can paste it directly into your project’s wiki section)?


Got it 👍
Before I create the full **wiki-style page** for *Inna Tarasyan – Web Developer & Crypto Enthusiast* and her **Coin Trading Project**, please confirm what kind of tone and format you’d like:

1. **Formal Wikipedia-like style** — third-person, neutral, encyclopedic tone with sections such as *Early Work*, *Project Overview*, *Technologies*, *Features*, *Privacy*, *See Also*, etc.
2. **Personal developer documentation style** — first-person tone (“I built this…”), like a hybrid between a README and a personal wiki.
3. **Professional portfolio wiki** — third-person, but friendly and modern, suitable for linking on GitHub or LinkedIn, highlighting achievements and project depth.

Once you pick one, I’ll generate the complete, long, organized wiki article (with full headings, internal cross-references, and tables) ready for publication or GitHub wiki formatting.



![alt](url)
<img width="1847" height="942" alt="1" src="https://github.com/user-attachments/assets/a4c93edb-76f0-41cf-9471-81c87724fb98" />

<img width="1840" height="931" alt="2" src="https://github.com/user-attachments/assets/47539ad8-ae47-4c43-bb38-c01dc9cdfa4a" />

<img width="1842" height="930" alt="3" src="https://github.com/user-attachments/assets/6cc04637-184f-416e-9e2f-debb896a46df" />

<img width="1842" height="925" alt="4" src="https://github.com/user-attachments/assets/0ea7ae76-179b-4c8c-93ea-23d4f8fe5c0c" />

<img width="1301" height="903" alt="5" src="https://github.com/user-attachments/assets/16c97784-7276-4872-8fe0-7202c0174513" />

<img width="1310" height="872" alt="6" src="https://github.com/user-attachments/assets/a9305695-2c9d-4558-a317-e27aee0f7091" />




<img width="1320" height="908" alt="7" src="https://github.com/user-attachments/assets/8ddd4558-39f4-45cf-acdc-beb5930f85f6" />



<img width="1317" height="892" alt="8" src="https://github.com/user-attachments/assets/b2a6b379-82cc-4faa-9dd9-5cd4e202a127" />



<img width="1315" height="901" alt="9" src="https://github.com/user-attachments/assets/7e2829ff-f7c6-414a-a292-aa4f01c5092b" />

<img width="1319" height="896" alt="10" src="https://github.com/user-attachments/assets/4382978f-6190-41f2-ae19-1f76595ad291" />

<img width="1325" height="902" alt="11" src="https://github.com/user-attachments/assets/f3a8558f-fc59-4540-a688-1bada13475af" />

<img width="1833" height="935" alt="12" src="https://github.com/user-attachments/assets/4068f165-ec28-45e6-9d41-062d5e789669" />




<img width="1820" height="940" alt="13" src="https://github.com/user-attachments/assets/d45958f1-0129-4a34-adbf-814a3080e9f5" />



<img width="1833" height="921" alt="14" src="https://github.com/user-attachments/assets/e720a532-bf56-4079-8012-a76875d7efdb" />




<img width="1299" height="891" alt="15" src="https://github.com/user-attachments/assets/4ed739a2-1386-4c9e-9e29-df632ae3302e" />

<img width="1833" height="926" alt="16" src="https://github.com/user-attachments/assets/bf0706e1-4a4b-4099-b1bd-06aaa90c0a9e" />
<img width="1832" height="936" alt="17" src="https://github.com/user-attachments/assets/5fa5b132-f838-4bbb-b077-2510624994e4" />

<img width="1825" height="936" alt="18" src="https://github.com/user-attachments/assets/31f716e1-2752-4b8a-9f42-1c9b6ee1cbce" />

<img width="1311" height="884" alt="19" src="https://github.com/user-attachments/assets/4c35e7c5-f284-43ea-a3aa-8cd3244e8704" />

<img width="1323" height="899" alt="20" src="https://github.com/user-attachments/assets/09fa1ddc-d4ff-4d33-9ea3-0cf42f47a3d3" />


