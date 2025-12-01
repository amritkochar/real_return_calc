# Product Roadmap & Vision

## Project Overview
**RealReturn** is a smart investment calculator that compares real (inflation-adjusted) investment returns across countries, accounting for taxes and inflation. The goal is to help expats, FIRE planners, and investors make data-driven decisions about where to invest their capital.

## Use Cases
*   **Expat Planning**: Determine which country maximizes real wealth growth for relocating professionals
*   **FIRE (Financial Independence, Retire Early)**: Refine retirement number calculations with country-specific tax/inflation impacts
*   **Investment Education**: Teach the critical difference between nominal and real returns, and how taxes erode wealth
*   **Policy Analysis**: Compare how different tax regimes affect long-term wealth accumulation

## Completed Features ✅

### High Priority (All Completed)
- ✅ **Comparison Mode**: Side-by-side comparison of two countries with automatic prevention of same-country selection
- ✅ **Chart Visualization**: Chart.js line chart showing real value projections over time with baseline comparison
- ✅ **Allocation Presets**: Quick buttons for Conservative (20/70/10), Balanced (50/40/10), and Aggressive (80/10/10)

### Simplification Strategies (All Completed)
- ✅ **Simple Mode Toggle**: Shows/hides advanced parameters, CSV import, and methodology notes
- ✅ **Allocation Presets**: Three preset allocation profiles
- ✅ **Smart UI**: Modern minimal design with orange & blue color scheme

### Design & Branding (All Completed)
- ✅ **Modern UI/UX**: Clean minimal interface with generous spacing and typography
- ✅ **Branding**: "Made by Amrit Kochar" watermark linking to portfolio site
- ✅ **Color Scheme**: Primary orange (#FF7F30) + secondary blue (#2563EB)
- ✅ **Responsive Design**: Works on desktop and mobile

## Future Enhancements (Proposed)

### Advanced Features
*   **Monte Carlo Simulations**: Show probability distribution (10th, 50th, 90th percentiles) instead of fixed returns
*   **More Asset Classes**: Add Real Estate (with maintenance costs) and Crypto (high volatility/tax treatment)
*   **Currency Fluctuation**: Model exchange rate risks for international investors
*   **Inflation Scenarios**: Stress test with high inflation scenarios (stagflation modeling)

### Platform Expansion
*   **Web App Version**: Hosted version with database to save user scenarios
*   **API Integration**: Connect to real-time inflation and tax data feeds
*   **Mobile Native App**: iOS/Android version with offline capability
*   **More Countries**: Expand beyond USA and India with additional pre-loaded data

### UX Improvements
*   **Scenario Saving**: Save and compare multiple investment scenarios
*   **Export Options**: Generate reports in multiple formats (PDF, Excel, JSON)
*   **Historical Backtesting**: Test allocation strategies against historical data
*   **Sensitivity Analysis**: Charts showing how results change with different assumptions

## Technical Architecture
- **Platform**: Single-file HTML/CSS/JavaScript web app
- **Calculation Engine**: Year-by-year compound growth with real/nominal conversions
- **Visualization**: Chart.js for line charts
- **Data Format**: CSV for country parameters (extensible)
- **Privacy**: All computation client-side, no server communication

## Current Version Status
- **Version**: 1.0 (MVP Complete)
- **Last Updated**: December 2025
- **Status**: Production-ready, feature-complete for core use cases
