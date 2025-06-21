# Market Screener Application Architecture

## Overview

This is comprehensive financial analysis application built using pyfinance for market screening and stock analysis. The application follows a modular architecture pattern with clear separation of concerns across different functional domains.

## Project Structure

```
mrkt_screener/
├── app.py                     # Main application entry point
├── analysis/                  # Market analysis modules
├── data/                      # Data fetching and processing
├── presentation/              # UI components and visualization
├── reporting/                 # Report generation functionality
├── utils/                     # Utility functions and helpers
└── wiki/                      # Documentation
```

## Core Architecture

The application follows an **MVC-inspired** architecture with clear separation between:

- **Data Layer**: Handles external API interactions and data processing
- **Business Logic**: Performs market analysis and calculations
- **Presentation Layer**: Manages UI components and user interactions
- **Reporting Layer**: Generates downloadable analysis reports

---

## Module Documentation

### 🎯 **app.py** - Main Application

**Purpose**: Central orchestrator and entry point for the entire application.

**Key Responsibilities**:

- Application initialization and configuration
- Session state management
- Coordination between different modules
- Main workflow orchestration (data fetching → analysis → visualization)
- Error handling and logging

**Key Components**:

- `main()`: Primary application logic coordinator
- Session state management for analysis triggers
- Progress tracking and user feedback
- Tab-based UI organization (Metrics Overview, Detailed Analysis)

**Key Dependencies**:

```python
from data.tickers_yf_fetcher import DataFetcher
from analysis.market_profile import MarketProfileAnalyzer
from data.news_research import SentimentAnalyzer
from reporting import ReportGenerator
from presentation.sidebar import SidebarManager
from presentation.dashboard import DashboardManager
```

---

### 📊 **analysis/** - Market Analysis Module

**Purpose**: Provides sophisticated market analysis capabilities focusing on technical analysis.

#### **market_profile.py**

- **Class**: `MarketProfileAnalyzer`
- **Core Function**: `calculate_market_profile()`
  - Calculates Value Area (VA) High/Low (70% volume concentration)
  - Determines Point of Control (POC) - highest volume price level
  - Generates volume distribution profiles
- **Key Methods**:
  - `compare_price_to_value_area()`: Price position analysis relative to VA
  - `_calculate_price_bins()`: Creates price bins for volume distribution
  - `_distribute_volume_by_price()`: Separates buy/sell volume by price levels

**Technical Concepts**:

- **Value Area**: Price range containing 70% of trading volume
- **Point of Control**: Price level with maximum volume
- **Market Profile**: Volume-at-price analysis for market structure understanding

---

### 🔄 **data/** - Data Management Module

**Purpose**: Handles all external data fetching, processing, and caching operations.

#### **tickers_yf_fetcher.py**

- **Class**: `DataFetcher`
- **Primary Purpose**: Yahoo Finance API integration with robust error handling
- **Key Features**:
  - Concurrent data fetching with thread pooling
  - Comprehensive metrics extraction (90+ financial metrics)
  - Rate limiting and retry mechanisms
  - Streamlit caching for performance optimization
- **Core Methods**:
  - `fetch_ticker_info()`: Batch ticker data retrieval
  - `fetch_historical_data()`: OHLCV data fetching
  - `get_cash_flows()`: Cash flow statement data

#### **news_research.py**

- **Class**: `SentimentAnalyzer`
- **Purpose**: News sentiment analysis and content aggregation
- **Features**:
  - Yahoo Finance news API integration
  - News article processing and formatting
  - Sentiment classification preparation
  - Streamlined news display interface

#### **fear_greed_indicator.py**

- **Purpose**: Market sentiment indicator integration
- **Features**: Fear & Greed Index data fetching and processing

---

### 🎨 **presentation/** - User Interface Module

**Purpose**: Manages all user interface components, styling, and data visualization.

#### **dashboard.py**

- **Class**: `DashboardManager`
- **Core Functions**:
  - `display_metrics_dashboard()`: Main metrics table rendering
  - `create_companies_table()`: DataFrame creation with filtering
  - `filter_by_price_area()`: Price-based filtering logic
  - `_apply_filters()`: Financial metrics filtering (P/E, P/B, ROE, etc.)

#### **sidebar.py**

- **Class**: `SidebarManager`
- **Responsibilities**:
  - User configuration interface
  - Market sentiment indicators display
  - Filter configuration management
  - Session state change detection
- **Key Features**:
  - Dynamic filter system with multiple categories
  - Market sentiment charts (Fear/Greed, VIX, P/E ratios)
  - Configuration change tracking for analysis triggers

#### **candle_charts.py**

- **Class**: `CandlestickCharts`
- **Purpose**: Advanced financial charting with market profile integration
- **Features**:
  - Candlestick chart generation
  - Volume profile visualization
  - Market profile overlay (VA, POC indicators)
  - Technical analysis integration

#### **styles.py**

- **Purpose**: Centralized styling and theming system
- **Features**:
  - Custom CSS styling for Streamlit components
  - Chart styling and aesthetic enhancements
  - Responsive design elements
  - Color schemes and visual consistency

#### **Additional Visualization Modules**:

- **metrics_display.py**: Financial metrics formatting and display
- **fear_greed_chart.py**: Fear & Greed Index visualization
- **pe_chart.py**: P/E ratio trend analysis
- **vix_chart.py**: VIX volatility indicator charts

---

### 📄 **reporting/** - Report Generation Module

**Purpose**: Generates comprehensive, downloadable HTML reports of analysis results.

#### **reporting.py**

- **Class**: `ReportGenerator`
- **Core Functionality**:
  - HTML report generation with embedded charts
  - Data capture through monkey patching
  - Chart image encoding (base64)
  - News and sentiment data aggregation
- **Key Methods**:
  - `generate_report()`: Main report generation orchestrator
  - `capture_chart()`: Chart image capture for embedding
  - `capture_news()`: News data aggregation
  - `capture_sentiment()`: Sentiment analysis data capture
- **Report Sections**:
  - Executive summary with key metrics
  - Individual stock analysis with charts
  - News sentiment analysis
  - Cash flow analysis
  - Market profile insights

---

### 🛠️ **utils/** - Utility Module

**Purpose**: Provides shared utility functions and helper services.

#### **helpers.py**

- **Key Functions**:
  - `get_date_range()`: Date range calculations for historical data
  - `format_market_cap()`: Financial number formatting
  - `parse_ticker_symbols()`: Ticker symbol parsing and validation
  - `calculate_price_bins()`: Price bin calculations for volume analysis
  - `check_price_in_value_area()`: Price position validation
  - `safe_divide()`, `safe_get()`: Error-safe utility functions

#### **logger.py**

- **Purpose**: Centralized logging system
- **Features**: Structured logging with different severity levels (info, debug, warning, error, critical)

---

## Data Flow Architecture

```mermaid
graph TD
    A[User Interface] --> B[SidebarManager]
    B --> C[Configuration]
    C --> D[DataFetcher]
    D --> E[Yahoo Finance API]
    E --> F[Raw Financial Data]
    F --> G[MarketProfileAnalyzer]
    G --> H[Market Analysis Results]
    H --> I[DashboardManager]
    I --> J[Filtered Results]
    J --> K[CandlestickCharts]
    K --> L[Visualizations]
    L --> M[ReportGenerator]
    M --> N[HTML Report]

    F --> O[SentimentAnalyzer]
    O --> P[News Data]
    P --> M
```

## Key Design Patterns

### 1. **Dependency Injection**

Classes receive their dependencies through constructors, enabling better testability and modularity.

### 2. **Caching Strategy**

Extensive use of Streamlit's `@st.cache_data` decorator for performance optimization:

- API calls cached with TTL
- Expensive computations cached
- User session persistence

### 3. **Error Handling**

Comprehensive error handling with graceful degradation:

- API failure fallbacks
- Data validation
- User-friendly error messages

### 4. **Modular Architecture**

Clear separation of concerns with dedicated modules for specific functionality.

## Configuration Management

### **Filter System**

The application supports multiple filter categories:

- **Financial Ratios**: P/E, P/B, PEG ratios
- **Profitability**: Gross margins, ROE
- **Market Analysis**: Price area filtering (VA, POC)
- **Dividend Analysis**: Dividend yield filtering

### **Session State Management**

- Analysis trigger mechanism based on configuration changes
- Progress tracking for long-running operations
- Data persistence across user interactions

## Performance Optimizations

1. **Concurrent Data Fetching**: Thread pool execution for API calls
2. **Batch Processing**: Ticker data fetched in configurable batches
3. **Smart Caching**: Multi-level caching strategy with TTL
4. **Rate Limiting**: Built-in delays to prevent API rate limiting
5. **Memory Management**: Efficient DataFrame operations and garbage collection

## Extensibility Points

The architecture is designed for easy extension:

- **New Analysis Modules**: Add to `analysis/` directory
- **Additional Data Sources**: Implement new fetchers in `data/`
- **Custom Visualizations**: Add chart types to `presentation/`
- **Enhanced Reporting**: Extend report sections in `reporting/`

## Technology Stack

- **Frontend**: Streamlit (Python web framework)
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Plotly, mplfinance
- **Data Sources**: Yahoo Finance API (yfinance)
- **Concurrent Processing**: ThreadPoolExecutor
- **Web Scraping**: BeautifulSoup, Requests

---

_This documentation reflects the current architecture as of the latest update. For specific implementation details, refer to the individual module source code._
