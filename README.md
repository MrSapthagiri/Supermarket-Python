# 🛒 Supermarket Sales Dashboard 📊

A modern, interactive web dashboard built with **Streamlit** for comprehensive supermarket sales analysis. Features real-time data filtering, 8 KPI metrics, advanced visualizations, and CSV export capabilities.

---

## 📑 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Running the Application](#running-the-application)
- [Dashboard Guide](#dashboard-guide)
- [Data Processing](#data-processing)
- [Troubleshooting](#troubleshooting)
- [File Structure](#file-structure)

---

## 📋 Overview

This project provides an **interactive Streamlit-based sales analytics dashboard** for analyzing supermarket transactions. It includes:

✅ **Real-time Data Filtering** - Filter by date range, city, product line, and payment method  
✅ **8 Key Performance Indicators (KPIs)** - Total sales, transactions, ratings, profit metrics  
✅ **Advanced Visualizations** - Sales trends, product analysis, payment methods, hourly patterns  
✅ **Data Export** - Download filtered data as CSV  
✅ **Responsive Design** - Dark sidebar, colored metric cards, professional layout  
✅ **Data Table** - View complete filtered dataset in the dashboard  

---

## 🚀 Features

### Dashboard Metrics (8 KPIs)
1. **💰 Total Sales** - Sum of all transactions with average basket comparison
2. **📊 Transactions** - Total number of completed transactions
3. **⭐ Average Rating** - Customer satisfaction score (0-5 scale)
4. **📦 Total Quantity** - Total items sold across all transactions
5. **💵 Gross Profit** - Total profit before costs
6. **📈 Profit Margin** - Profitability percentage
7. **👥 Customer Types** - Count of unique customer segments
8. **🛍️ Average Sale Value** - Mean transaction value

### Visualizations
- **📈 Sales Over Time** - Line chart showing daily sales trends
- **🏆 Top Products by Revenue** - Bar chart of best-selling product lines
- **💳 Sales by Payment Method** - Pie chart (Cash, Credit Card, E-wallet)
- **🔥 Product Sales by Day Heatmap** - Color-coded product performance matrix
- **⏰ Sales by Hour of Day** - Bar chart showing hourly distribution
- **👤 Sales by Customer Type** - Member vs Normal customer breakdown
- **🏪 Sales by Branch** - Performance comparison across branches
- **👑 Top 5 Products & Top 5 Rated** - Best performers by revenue and rating
- **📦 Quantity & Price Analysis** - Product line insights

### Data Management
- ✅ Real-time filtering without page reload
- ✅ CSV export of filtered results
- ✅ Expandable data table view
- ✅ Summary statistics (Max, Min, Std Dev)

---

## 🧰 Tech Stack & Tools

### Core Technologies

| Component | Version | Purpose |
|-----------|---------|---------|
| **Python** | 3.13.11 | Runtime environment |
| **Streamlit** | 1.58.0 | Web dashboard framework |
| **Pandas** | 3.0.3 | Data manipulation & analysis |
| **Plotly** | 6.8.0 | Interactive visualizations |
| **Matplotlib** | 3.11.0 | Static visualizations |
| **Seaborn** | 0.13.2 | Statistical plotting |
| **NumPy** | Latest | Numerical computing |

### Tools Added to Dashboard

| Tool | Feature | Use Case |
|------|---------|----------|
| **Streamlit** | Interactive UI & Real-time Updates | Create responsive web dashboard |
| **Plotly Express** | Interactive Charts & Graphs | Line, bar, pie charts with hover info |
| **Pandas DataFrame** | Data Filtering & Processing | Sort, filter, aggregate sales data |
| **Matplotlib & Seaborn** | Heatmaps & Statistical Plots | Product vs Day analysis |
| **CSS/HTML** | Custom Styling | Dark sidebar, colored cards, animations |
| **Python Caching** | @st.cache_data Decorator | Optimize performance, reduce file reads |
| **Emoji Icons** | Visual Indicators | Professional UI with clear labels |

## 🛠️ Tools Added to Dashboard

### **Frontend Framework & UI**
| Tool | Feature | Added Function |
|------|---------|-----------------|
| **Streamlit** | Web Framework | Real-time dashboard, responsive UI |
| **CSS/HTML** | Custom Styling | Dark sidebar, colored cards, animations |
| **Emoji Icons** | Visual Labels | Professional indicators for metrics |

### **Data Visualization Tools**
| Tool | Chart Types | Usage |
|------|------------|-------|
| **Plotly Express** | Line, Bar, Pie, Scatter | Interactive sales charts, trend analysis |
| **Matplotlib** | Heatmap, Statistical plots | Product vs Day analysis |
| **Seaborn** | Statistical visualizations | Enhanced heatmap styling |

### **Data Processing & Analysis**
| Tool | Functionality | Implementation |
|------|---------------|-----------------| 
| **Pandas** | DataFrame operations | Data filtering, aggregation, transformation |
| **NumPy** | Numerical operations | Calculations, statistics |
| **Python @cache** | Performance optimization | Caching data with @st.cache_data decorator |

### **Performance & Styling Features Added**
```python
# 1. Data Caching
@st.cache_data
def load_data(path: str):
    return pd.read_csv(path)  # Cached for 1 hour

# 2. CSS Styling
st.markdown("""
    <style>
        [data-testid="stSidebar"] { background: gradient... }
        [data-testid="stMetric"] { border-left: 5px solid... }
        .stButton > button { background: gradient... }
    </style>
""", unsafe_allow_html=True)

# 3. Dynamic Filtering
mask = (data['Date'] >= start_date) & (data['Date'] <= end_date) & \
       (data['City'].isin(cities)) & (data['Product_line'].isin(products))
filtered_data = data[mask]

# 4. Responsive Columns
col1, col2, col3, col4 = st.columns(4)
```

### **Interactive Features Implemented**
- ✅ Real-time filter updates (date, city, product, payment)
- ✅ Hover animations on metric cards
- ✅ Interactive Plotly charts with zoom/pan
- ✅ CSV export functionality
- ✅ Expandable data table viewer
- ✅ Summary statistics display
- ✅ Responsive column layouts
- ✅ Color-coded metric cards
- ✅ Dark sidebar theme
- ✅ Professional typography with gradients

---

## 📂 Project Structure

```
Supermarket/
├── app.py                        # Main Streamlit application
├── SuperMarket Analysis.csv      # Dataset (1000+ records)
├── requirements.txt              # Python dependencies
├── README.md                     # This file
└── .venv/                        # Virtual environment (auto-created)
```

---

## 🔧 Installation & Setup

### **Step 1: System Prerequisites**

Ensure you have:
- ✅ **Python 3.10+** - [Download](https://www.python.org/downloads/)
- ✅ **Git** (optional) - [Download](https://git-scm.com/)
- ✅ **Code Editor** (VS Code, PyCharm, etc.)

**Verify Python installation:**
```bash
python --version
```

### **Step 2: Project Setup**

#### Option A: Clone Repository (Git)
```bash
git clone https://github.com/Bhaviyashree/Supermarket.git
cd Supermarket
```

#### Option B: Download & Extract
Download the project folder and navigate to it in your terminal.

### **Step 3: Create Virtual Environment**

**Windows:**
```bash
python -m venv .venv
.\.venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

You'll see `(.venv)` prefix in your terminal when activated.

### **Step 4: Upgrade pip**

```bash
python -m pip install --upgrade pip
```

### **Step 5: Install Dependencies**

Using requirements.txt:
```bash
pip install -r requirements.txt
```

Or install individually:
```bash
pip install streamlit==1.58.0 pandas==3.0.3 numpy plotly==6.8.0 matplotlib==3.11.0 seaborn==0.13.2
```

### **Step 6: Verify Dataset**

Ensure `SuperMarket Analysis.csv` exists in the project directory:
```bash
# Windows
dir SuperMarket*.csv

# macOS/Linux
ls SuperMarket*.csv
```

---

## ▶️ Running the Application

### **Start the Dashboard**

```bash
streamlit run app.py
```

**Expected output:**
```
  You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://192.168.x.x:8501
```

### **Access the Dashboard**

- **Local machine**: http://localhost:8501
- **Other computers on network**: http://192.168.x.x:8501
- Automatic browser opens; if not, manually go to the URL

### **Stop the Dashboard**

Press `Ctrl+C` in the terminal.

### **Deactivate Virtual Environment**

When finished:
```bash
deactivate
```

---

## 📊 Enhanced Dashboard Guide

### **Dashboard Architecture Overview**

The Streamlit dashboard includes **6 interactive sections** with real-time data filtering:

```
SIDEBAR FILTERS          MAIN DASHBOARD
┌──────────────┐        ┌─────────────────────────────────┐
│ 📅 Date     │        │ 🛒 Supermarket Sales Dashboard  │
│ 🏙️ City     │        ├─────────────────────────────────┤
│ 🛍️ Product  │        │ 8 KPI METRIC CARDS (Row 1 & 2)  │
│ 💳 Payment  │        │ 💰 📊 ⭐ 📦 | 💵 📈 👥 🛍️    │
│             │        ├─────────────────────────────────┤
│ Dark Theme  │        │ 5 INTERACTIVE VISUALIZATIONS    │
│ Auto-Update │        │ 📈 🏆 💳 🔥 ⏰                 │
└──────────────┘        ├─────────────────────────────────┤
                        │ ADDITIONAL ANALYSIS SECTIONS    │
                        │ Top Products, Ratings, Qty      │
                        ├─────────────────────────────────┤
                        │ EXPORT & SUMMARY STATISTICS     │
                        │ CSV Download, Data Table        │
                        └─────────────────────────────────┘
```

### **Sidebar Filters** (Dark Theme)
- **📅 Date Range**: Custom start/end date selection
- **🏙️ City**: Multi-select (Yangon, Mandalay, Naypyidaw)
- **🛍️ Product Line**: Multi-select categories
- **💳 Payment**: Multi-select payment methods
- **Auto-update**: All charts refresh instantly on filter change
- **Styling**: Gradient dark background (#1a1a2e to #16213e)

### **KPI Metrics** (8 Cards, 2 Rows)
Row 1: 💰 Total Sales | 📊 Transactions | ⭐ Avg Rating | 📦 Total Qty
Row 2: 💵 Gross Profit | 📈 Profit Margin | 👥 Customer Types | 🛍️ Avg Sale Value
- **Features**: Unique left-border colors, hover animations, responsive design

### **Interactive Visualizations** (5 Plotly Charts)
1. 📈 **Sales Over Time** - Line chart with trends
2. 🏆 **Top Products by Revenue** - Horizontal bar chart
3. 💳 **Sales by Payment Method** - Pie/donut chart
4. 🔥 **Product Sales by Day** - Color-coded heatmap
5. ⏰ **Sales by Hour** - Hourly distribution

### **Additional Features**
- 👤 Sales by Customer Type & Branch
- 👑 Top 5 Products & Top 5 Highest Rated
- 📦 Quantity & Price Analysis
- 📥 CSV Export Functionality
- 📋 Expandable Data Table
- 📊 Summary Statistics

### **Using the Dashboard**

#### **1. Sidebar Filters** (Left Panel)
- **⏱️ Date Range**: Select start and end dates
- **🏙️ City**: Multi-select (Yangon, Mandalay, Naypyidaw)
- **🛍️ Product Line**: Filter by category (Fashion, Electronics, etc.)
- **💳 Payment Method**: Filter by Cash, Credit Card, E-wallet

**Example**: Select dates 01/01/2023 - 03/31/2023 → Dashboard updates instantly

#### **2. KPI Section** (Top)
- 8 color-coded metric cards with left borders
- Hover effect lifts cards for interactivity
- Each metric shows current value and comparison delta

#### **3. Visualizations** (Main Area)
- **Interactive charts**: Hover for details, click legend to toggle series
- **Responsive layout**: Adapts to screen size
- **Downloadable**: All Plotly charts have download button

#### **4. Data Export**
- Click **"📥 Download as CSV"** to export filtered data
- Includes all records matching your filter criteria
- Format: Standard CSV, compatible with Excel

#### **5. Data Table**
- Click **"📥 Show filtered data"** expander
- View all records in tabular format
- Sortable and searchable (depends on browser)

### **Example Workflows**

**Workflow 1: Analyze Peak Sales Period**
1. Filter date range to summer months
2. Check "Sales Over Time" chart for trends
3. Review "Sales by Hour" to find peak hours
4. Export for further analysis

**Workflow 2: Identify Top Products**
1. Keep all filters default (all data)
2. View "Top Products by Revenue" chart
3. Check "Top 5 Highest Rated" section
4. Compare quantity vs revenue for insights

**Workflow 3: Customer Analysis**
1. Filter by customer type in sidebar
2. Compare sales metrics between Member and Normal
3. Check "Sales by Customer Type" pie chart
4. Review branch performance for each segment

---

## ✨ What's Included in This Dashboard

### **8 Key Performance Indicators (KPIs)**
- 💰 **Total Sales** - Complete revenue analysis
- 📊 **Transaction Count** - Business volume metrics
- ⭐ **Customer Ratings** - Satisfaction scores  
- 📦 **Quantity Sold** - Product volume
- 💵 **Gross Profit** - Profitability tracking
- 📈 **Profit Margins** - Efficiency metrics
- 👥 **Customer Segments** - Unique segments tracking
- 🛍️ **Average Sale Value** - Transaction analysis

### **5 Interactive Visualizations**
1. 📈 **Sales Trend Analysis** - Daily sales patterns
2. 🏆 **Top Products** - Revenue rankings
3. 💳 **Payment Methods** - Distribution breakdown
4. 🔥 **Heatmap Analysis** - Product-day correlation
5. ⏰ **Hourly Patterns** - Time-based distribution

### **6 Additional Analysis Sections**
- 👤 Sales by Customer Type (Member vs Normal)
- 🏪 Sales by Branch (Location-based)
- 👑 Top 5 Products by Revenue
- ⭐ Top 5 Highest Rated Products
- 📦 Quantity Sold by Product Line
- 💰 Average Price by Product Line

### **Data Management Features**
- 📥 **CSV Export** - Download filtered data
- 📋 **Data Table** - View complete records
- 📊 **Summary Stats** - Max, Min, Std Dev
- 🔍 **Advanced Filtering** - Date, City, Product, Payment
- ✨ **Real-time Updates** - Instant filter application
- 💾 **Data Caching** - Performance optimization

### **UI/UX Enhancements**
- 🎨 **Dark Sidebar Theme** - Professional design
- 🎯 **Color-Coded Cards** - Visual distinction (8 unique colors)
- ✨ **Hover Animations** - Interactive card feedback
- 📱 **Responsive Layout** - Works on all screen sizes
- 🌐 **Gradient Styling** - Modern gradient aesthetics
- ♿ **Accessibility** - Clear typography and labels

---

## 🔄 Data Processing

### **Data Loading Process**

```python
# Step 1: Read CSV
data = pd.read_csv("SuperMarket Analysis.csv")

# Step 2: Parse Dates
data['Date'] = pd.to_datetime(data['Date'])
data['Time'] = pd.to_datetime(data['Time'], format='%H:%M')

# Step 3: Derive Columns
data['Day'] = data['Date'].dt.day_name()      # Monday, Tuesday, etc.
data['Hour'] = data['Time'].dt.hour            # 10, 14, 18, etc.

# Step 4: Cache for Performance
@st.cache_data
def load_data(path):
    # Automatic refresh every 1 hour
    return data
```

### **Filtering Logic**

```
User selects filters → Boolean mask created → Applied to DataFrame
├─ Date Range: date >= start & date <= end
├─ Cities: city in [selected_cities]
├─ Product Lines: product_line in [selected_products]
└─ Payment Methods: payment in [selected_methods]
```

### **Metric Calculations**

| Metric | Formula | Example |
|--------|---------|---------|
| Total Sales | SUM(Sales) | $150,000 |
| Total Transactions | COUNT(Transaction_ID) | 850 |
| Avg Rating | MEAN(Rating) | 7.2 / 10 |
| Gross Profit | SUM(COGS) | $45,000 |
| Profit Margin | (Profit / Sales) × 100 | 23.5% |

---

## 📊 Dataset Description

### **Data Source**
- **File**: SuperMarket Analysis.csv
- **Records**: 1000+ transactions
- **Date Range**: 01/2019 - 03/2019

### **Columns**

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| Branch | String | Store location | A, B, C |
| City | String | City | Yangon |
| Customer_type | String | Member/Normal | Member |
| Gender | String | M/F | M |
| Product_line | String | Category | Electronics |
| Unit_price | Float | Price per unit | $99.99 |
| Quantity | Integer | Units sold | 5 |
| Date | DateTime | Transaction date | 01/05/2019 |
| Time | DateTime | Transaction time | 13:08 |
| Payment | String | Payment method | Cash |
| COGS | Float | Cost of goods | $450 |
| Gross_income | Float | Profit | $50 |
| Rating | Float | Customer rating | 7.5 |
| Sales | Float | Total sale value | $499.95 |

---

## 🐛 Troubleshooting

### **Issue 1: ModuleNotFoundError**
```
Error: ModuleNotFoundError: No module named 'streamlit'
```
**Solution:**
```bash
# Make sure venv is activated
.\.venv\Scripts\activate          # Windows
source .venv/bin/activate         # macOS/Linux

# Reinstall requirements
pip install -r requirements.txt
```

---

### **Issue 2: Dataset File Not Found**
```
Error: FileNotFoundError: SuperMarket Analysis.csv
```
**Solution:**
- Verify file exists in project directory: `ls` or `dir`
- Check exact filename spelling (case-sensitive on macOS/Linux)
- Ensure file is in same folder as `app.py`

---

### **Issue 3: Port Already in Use**
```
Error: Address already in use
```
**Solution:**
```bash
# Run on different port
streamlit run app.py --server.port 8502

# Or kill the process using port 8501
# Windows: netstat -ano | findstr 8501
# macOS/Linux: lsof -i :8501 | kill -9
```

---

### **Issue 4: Virtual Environment Not Activating**
```
Error: .venv\Scripts\activate not found
```
**Solution:**
```bash
# Recreate venv
python -m venv .venv

# Activate (correct syntax for your OS)
# Windows: .\.venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
```

---

### **Issue 5: Python Not Found**
```
Error: 'python' is not recognized as an internal or external command
```
**Solution:**
```bash
# Try python3 instead
python3 --version
python3 -m venv .venv

# Or reinstall Python from python.org with "Add to PATH" checked
```

---

## 📁 File Structure & Contents

### **app.py** - Main Application
```python
# Lines 1-6:     Imports
# Lines 9-120:   CSS Styling & Theme
# Lines 130-145: Data Loading Function
# Lines 150+:    Main Dashboard Logic
#   ├─ Sidebar filters
#   ├─ 8 KPI metrics (2 rows × 4 columns)
#   ├─ 5 main visualizations
#   ├─ Additional analysis sections
#   ├─ Summary statistics
#   ├─ CSV export
#   └─ Data table view
```

### **requirements.txt** - Dependencies
```
streamlit==1.58.0
pandas==3.0.3
numpy
plotly==6.8.0
matplotlib==3.11.0
seaborn==0.13.2
```

### **SuperMarket Analysis.csv** - Dataset
1000+ records with 15 columns of sales transaction data.

---

## 💡 Tips & Best Practices

### **Performance**
- Dashboard data caches for 1 hour (no repeated file reads)
- Clear filters by refreshing browser page if slow
- Large date ranges load faster on subsequent views

### **Data Analysis**
- Compare Member vs Normal customers in sidebar
- Hover charts to see exact values
- Use "Show filtered data" for precise number verification

### **Export Workflow**
1. Apply desired filters
2. Click "Download as CSV"
3. File saves to default Downloads folder
4. Open in Excel for further analysis

### **Customization**
- Edit CSS in `app.py` lines 11-120 for color changes
- Modify metric colors by editing border-left-color values
- Add new visualizations by copying chart code sections

---

## 🔗 Resources

- [Streamlit Docs](https://docs.streamlit.io/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Plotly Examples](https://plotly.com/python/)
- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)

---

## 👨‍💻 Contributing

Found a bug or want to improve the dashboard?

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make changes and test locally
4. Commit changes (`git commit -m 'Add improvement'`)
5. Push to branch (`git push origin feature/improvement`)
6. Open a Pull Request

---

## 📝 License

This project is open source and available under the MIT License.

---

## 📧 Support

For issues, questions, or suggestions:
- 📝 Open an issue on GitHub
- 💬 Check existing issues for solutions
- 🔗 Visit project repository

---

## 🎉 Getting Started Checklist

- [ ] Python 3.10+ installed
- [ ] Project folder downloaded/cloned
- [ ] Virtual environment created and activated
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] Dataset file verified (`SuperMarket Analysis.csv` present)
- [ ] Dashboard started (`streamlit run app.py`)
- [ ] Browser opened to `http://localhost:8501`
- [ ] Filters tested and working
- [ ] Dashboard displayed correctly

---

**Happy analyzing! 📊 Happy analyzing! 🚀**

---

## 🤝 Contributing
Feel free to fork this project and submit pull requests for improvements!

## 📄 License
This project is open source and available under the MIT License.