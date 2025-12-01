# RealReturn — Smart Investment Calculator

Compare real investment returns across countries, after taxes and inflation.

A lightweight, browser-based tool to calculate and project the real (inflation-adjusted) and nominal returns of an investment portfolio across different countries.

## Overview

RealReturn helps investors understand how their portfolio might grow in different economic environments. It accounts for country-specific factors like inflation, tax rates, and expected asset returns—giving you a realistic picture of your purchasing power after all costs.

Perfect for:
- **Expat Planning**: Decide which country maximizes your real wealth growth
- **FIRE Planning**: Refine your number accounting for tax and inflation nuances
- **Investment Education**: Understand the real vs. nominal return distinction
- **Scenario Modeling**: Compare how different tax regimes affect long-term wealth

## Features

### Core Functionality
- **Side-by-Side Comparison**: Compare the same portfolio across two countries simultaneously
- **Interactive Allocations**: Adjust sliders to split your capital between Equities, Bonds, and Gold
- **Allocation Presets**: Quick buttons for Conservative (20/70/10), Balanced (50/40/10), and Aggressive (80/10/10) allocations
- **Real-Time Visualization**: Chart.js graph showing projected real value growth over time
- **Year-by-Year Projections**: View detailed breakdowns by year and asset class
- **Customizable Parameters**: Edit inflation, tax rates, and expected returns for any country

### User Experience
- **Simple Mode Toggle**: Hide advanced options for a cleaner interface
- **Pre-loaded Countries**: USA and India with ready-to-use data
- **Custom Country Data**: Load your own country parameters via CSV
- **Beautiful Modern Design**: Clean, minimal interface with orange & blue color scheme
- **Privacy Focused**: Runs entirely in your browser; no data sent to any server

## Usage

1. **Open the File**: Simply open `interactive_roi_model.html` in any modern web browser
2. **Choose Your Countries**: Select a country from the dropdown (or two for comparison)
3. **Set Your Allocation**: Use the preset buttons or adjust sliders to customize your portfolio mix
4. **Enter Capital & Timeline**: Input your starting amount and investment horizon in years
5. **Calculate & Explore**: Click "Calculate" to see projections, charts, and detailed breakdowns

### Comparison Mode
Check "Compare with another country" to see how the same portfolio performs in different markets side-by-side. The app prevents selecting the same country twice.

### Advanced Options
Toggle "Show advanced options" to:
- Edit country-specific parameters (inflation, tax rates, asset returns)
- Load custom country data via CSV
- View detailed methodology notes

## Customization

Modify underlying assumptions (inflation, tax rates, expected returns) in the "Edit country parameters" section. Load custom country data by pasting CSV-formatted rows into the text area.

CSV Format:
```
country,real_equity,real_bond,real_gold,inflation,tax_equity,tax_bond,tax_gold
United States,11.43,-1.06,9.00,2.9,23.8,37,23.8
India,5.31,1.29,7.98,5.2,10,20,20
```

## Technical Details

- **Calculation Method**: Converts real returns to nominal using inflation, applies long-term capital gains tax, then converts back to real value
- **Default Asset Classes**: Equities, Bonds, Gold
- **Tax Treatment**: Long-term capital gains rates per country
- **Time Horizon**: Flexible year-by-year projections

## License

MIT License
