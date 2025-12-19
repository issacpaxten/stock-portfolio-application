<a href="https://investchest.derekwolpert.com">
    <img src="./readme_images/logo.png" alt="InvestChest Logo" title="InvestChest" align="right" height="60" />
</a>

# InvestChest

## Overview

**InvestChest** is a full-stack web-based stock portfolio application, developed as part of the Winter 2020 assessment for the NYC Tech Talent Pipeline. The application allows users to purchase stocks using **real-time values** fetched from a third-party finance API.

Key functionalities include **user registration, sign-in, stock purchase forms, portfolio tracking, transaction history**, and adherence to provided **wireframe styling guidelines**.

**Technologies used:**
**MERN stack (MongoDB, Express.js, React, Node.js), Redux, Webpack, Sass, CSS3, HTML5, Recharts, Docker, AWS (ECR, ECS, EC2)**.
**Third-party API:** IEX Cloud for real-time stock prices.

![Demo Gif](./readme_images/demo.gif)

---

## Architecture & Technologies

* **React** – Efficiently manages dynamic front-end data and SPA architecture.
* **Redux** – Centralized store for global state management.
* **Node.js** – Server-side JavaScript runtime.
* **Express.js** – Server framework to handle API requests and database interactions.
* **MongoDB** – NoSQL database for storing user, portfolio, and transaction data.
* **Webpack** – Bundler for development and production builds.
* **Sass, CSS3, HTML5** – Styling and layout management.
* **Recharts** – Data visualization library for interactive charts.
* **IEX Cloud API** – Provides stock price and company data (Sandbox mode used for chart data).
* **Docker** – Containerization for consistent deployment environments.
* **AWS (ECR, ECS, EC2)** – Cloud platform for deployment and storage.

> **Note:** Sandbox mode is used for stock chart data to avoid exceeding free-tier API limits. Real-time financial data for price, company, and last updated values remain accurate within ~15 minutes.

---

## Key Functionality

* **User Authentication:** Registration, sign-in, and session management.
* **Error Handling:** Validates input fields (duplicate emails, insufficient cash, invalid credentials).
* **Portfolio & Transaction Pages:**

  * Portfolio: Aggregated view of stocks, grouped by ticker, sorted alphabetically, with price change indicators (green/red).
  * Transactions: Reverse-chronological list of all trades.
* **Interactive Stock Charts:** Hover effects to review stock history before purchase.
* **Theme Support:** Dynamic light/dark mode with user toggle.
* **Responsive Design:** Intuitive, polished, and accessible across devices.

<p align="center">
    <img src="./readme_images/light_dark1.gif" width="430" />
    <img src="./readme_images/light_dark2.gif" width="430" />
</p>

---

## Folder Structure

### Backend

```
.
├── config          # Access keys & authentication configuration
├── frontend        # Frontend source folder
├── models          # Database schema definitions
├── readme_images   # Images for README documentation
├── routes
│   └── api         # API endpoints connecting frontend & backend
└── validation      # Input validation for registration and updates
```

### Frontend

```
frontend
├── dist            # Compiled JS & CSS
├── public          # Public assets including HTML
├── src
│   ├── actions     # Redux actions
│   ├── components  # React components
│   │   ├── footer
│   │   ├── header
│   │   ├── modal
│   │   ├── portfolio
│   │   ├── purchase
│   │   ├── session
│   │   ├── splash
│   │   ├── stock_chart
│   │   ├── theme_switch
│   │   └── transactions
│   ├── middleware  # Redux middleware (thunk)
│   ├── reducers    # Organizes state for Redux store
│   ├── store       # Defines Redux store
│   └── util        # API utility functions
└── styles          # Styling and theme files
```

---

## Wireframe vs Final Design

<p align="center">
    <img src="./readme_images/wireframe_signin.jpg" width="430" />
    <img src="./readme_images/final_signin.png" width="430" />
</p>
<p align="center">
    <img src="./readme_images/wireframe_register.jpg" width="430" />
    <img src="./readme_images/final_register.png" width="430" />
</p>
<p align="center">
    <img src="./readme_images/wireframe_portfolio.jpg" width="430" />
    <img src="./readme_images/final_portfolio.png" width="430" />
</p>
<p align="center">
    <img src="./readme_images/wireframe_transactions.jpg" width="430" />
    <img src="./readme_images/final_transactions.png" width="430" />
</p>

---

## Known Issues

* IEX Cloud API may return inaccurate prices **after-market hours**, affecting portfolio indicators and profit calculations. This is likely caused by timing discrepancies between IEX and its data sources.

---

## Potential Future Features

* Stock selling functionality, recorded as separate transaction entries.
* Enhanced responsiveness and mobile optimization.
* Improved ticker search with predictive input and company name querying.

---

## Resources & Credits

* Splash page background: César Couto, Unsplash ([link](https://unsplash.com/photos/TIvFLeqZ4ec))
* Loading spinner inspiration: [Loading.io](https://loading.io/css)
* CSS reset: [Meyerweb](https://meyerweb.com/eric/tools/css/reset)
* Color scheme: Base16 Default Colors ([link](http://chriskempson.com/projects/base16/))
