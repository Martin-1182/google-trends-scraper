# 🧱 Scratch

## 🧩 Development Server
**DDEV**  
Documentation: [https://docs.ddev.com/en/stable/](https://docs.ddev.com/en/stable/)

---

## ⚙️ Stack
- **Laravel 12** + Breeze scaffold  
- **PEST** testing  
- **Spatie Crawler** ([github.com/spatie/crawler](https://github.com/spatie/crawler))  
- **Livewire 3** (minimalist approach – small, specific components)  
- **Tailwind CSS 4 use Flowbite components**
- **https://flowbite.com/docs/getting-started/laravel/**

---

## 🌍 Base URL
```
https://trends.google.com/trends/explore
```

## 🔗 URL with query parameters
```
https://trends.google.com/trends/explore?date=today%201-m&geo=SK&q=facebook,Instagram,pinterest,google,tiktok&hl=en
```

## 🔍 Research
```bash
   --file .docs/research.md
```
---

## 📘 Note
The comparison includes **Search terms and Topics**, which are measured differently.  
More info: [Google Trends Support](https://support.google.com/trends/answer/4359550)

We want a clean and minimalist page style, similar to GitHub documentation.  
We will use Flowbite components: [https://flowbite.com/docs/getting-started/introduction/](https://flowbite.com/docs/getting-started/introduction/)  
and icons: [https://flowbite.com/icons/](https://flowbite.com/icons/)

***WARNING 429 Error Too many requests can occur if requests are too frequent. Must be optimized and well-structured !!***

---

## 🧠 Architecture and Implementation Plan

### 1. Principles
- Follow **SOLID principles** in the Laravel project.  
- Use **MCP context7** and **sequential thinking** when designing solutions.

### 2. Controller
- Use **only CRUD methods**.  
- If another method is needed, create a new controller.  
- If the controller has only one method, use `__invoke`.  
- If the code grows too big, create an **Action class** and use it in the controller.  
- For new services, use **Services** or **Traits** with **Contracts**.

### 3. Livewire Components
- **Small, isolated components** that handle a specific part of the UI (e.g., form, section, widget).  
- Avoid large monolithic components or full-page Livewire views.  
- Goal: improve performance, readability, and reduce complexity.

### 4. Enums
- Use **PHP enums**, not database enums.

---

## 🚀 Functionality

### 1. Project Creation and Management
- Project may have a **UUID** (to be decided).  
- Project options: **create, delete (soft delete), open**.  
- Opening a project shows **Google Trends settings**.  
- Based on user input, a **query string** is generated, e.g.:
  ```
  ?date=today%201-m&geo=SK&q=facebook,Instagram,pinterest,google,tiktok&hl=en
  ```

### 2. Downloading CSV Files
- On the Google Trends page, CSV export buttons are available:
  ```html
  <button class="widget-actions-item export" title="CSV" ...>
    <i class="material-icons-extended gray">file_download</i>
  </button>
  ```
- We need to check all sections and **download CSV files**, e.g.:
  - *Interest over time*  
  - *Interest in subregion*  
  - *Related queries*  
- For each tracked brand (e.g., Instagram, Pinterest, etc.).

### 3. Technical Question – Scraping
- Content is loaded via **JavaScript**, so using **Spatie Crawler** may not work.  
- Need to decide which tool to use:
  - Puppeteer  
  - Playwright  
  - Laravel + Headless Chrome  
  - or other
  - read research.md 

### 4. Data Storage
- CSV files are **stored in the database** (likely in **JSON** format).  
- Data will be labeled by CSV/section.  
- For each project, a **sheet** with **tabs** will be created for each section (e.g., Instagram, Pinterest, etc.).

### 5. Cron Automatic Update
- Daily at 05:00, the process repeats if the project status is **Running**.

---

## 📤 Export to Google Sheets
- After data collection, results are exported to Google Sheets.  
- Check if it is possible to **create a new spreadsheet via API**.  
- Existing service account:  
  ```
  sheets-writer@invelity-49165.iam.gserviceaccount.com
  ```
- Check:
  - Account has sufficient permissions  
  - API authentication (OAuth / Service Account key JSON)  
  - Dynamic spreadsheet creation without manual intervention
- Data is written so that each section (e.g., “Interest over time”) has a separate **sheet tab**.

omaralalwi/laravel-py

Tento balík je wrapper pre php-py knižnicu, ktorý umožňuje bezpečne a efektívne spúšťať Python skripty v Laravel aplikácii bez potreby nastavovať samostatné API. Podporuje PHP 8.1 a vyššie.

Inštalácia je taktiež cez Composer:

composer require omaralalwi/laravel-py


Tento prístup je vhodný, ak chceš udržať všetko v rámci jednej aplikácie bez nutnosti nastavovať samostatné služby.

### 6. Packages for Python Integration
- ***https://github.com/omaralalwi/laravel-py?utm_source=chatgpt.com***
- omaralalwi/laravel-py
- Tento balík je wrapper pre php-py knižnicu, ktorý umožňuje bezpečne a efektívne spúšťať Python skripty v Laravel aplikácii bez potreby nastavovať samostatné API. Podporuje PHP 8.1 a vyššie.
- Inštalácia je taktiež cez Composer: composer require omaralalwi/laravel-py
- Tento prístup je vhodný, ak chceš udržať všetko v rámci jednej aplikácie bez nutnosti nastavovať samostatné služby.

