# 🦈 🦈Shark_Attacks_Mini_Project 🦈🦈
# 🦈 Shark Attack Analysis . 

## Table of Contents
1. [Project Overview](#project-overview)
2. [Dataset](#dataset)
3. [Repository Structure](#repository-structure)
4. [Analysis Steps](#analysis-steps)
5. [Key Libraries](#key-libraries)
6. [How to Run](#how-to-run)
7. [Presentation Link](#Presentation-Link)
---
**Authors:** Hina Haq, Paula Correa, Bryan Calderon  
**Bootcamp:** Ironhack Data Analytics — April 2026  
**Dataset:** Global Shark Attack File (GSAF) | 2000–present | 2821 rows

# Shark Attack Analysis 🦈

## Project Overview
This project analyzes global shark attack data from the Global Shark Attack File (GSAF) 
to develop data-driven insurance packages for individuals participating in water sports 
and ocean activities in shark-prone areas. By identifying key risk factors — such as 
activity type, location, age, sex, and seasonality — we aim to provide a foundation for 
tailored insurance plans that protect people in the event of a shark attack.

## Dataset
- **Source:** [Global Shark Attack File](https://www.sharkattackfile.net/incidentlog.htm)
- **Time period:** 2000 - present
- **Final dataset size:** 2821 rows × 13 columns

## Repository Structure
├── Shark_insurance_HBP.ipynb # Main analysis notebook
├── sharkmasterclean.xlsx # Cleaned dataset (output)
├── GSAF.xlsx # Raw data file
└── README.md # This file

## Analysis Steps
1. **Data Loading** - Raw data loaded directly from source
2. **Data Cleaning** - Year cutoff (2000+), column selection, standardization of 
   Sex, Age, Month, Country, State, Location, Fatal Y/N
3. **Feature Engineering** - Activity grouping, binary encoding of Sex and Fatality
4. **Analysis & Visualizations:**
   - H1: Attacks by Activity Group
   - H2: Top 10 Countries by Attacks
   - H3: Attacks and Fatality Rate by Sex
   - H4: Age Distribution of Victims
   - H5: Attacks by Month
   - H6: Fatality Rate by Activity
   - H7: Top 10 Locations by Attacks
   - H8: Fatality Rate by Country
   - H9: Attacks & Fatality Rate by US State

## Key Libraries
- `pandas` - Data manipulation and cleaning
- `numpy` - Numerical operations
- `matplotlib` - Data visualization
- `re` - Regular expressions for Age cleaning

## How to Run
1. Clone this repository
2. Open `Shark_insurance_HBP.ipynb` in Jupyter Notebook
3. Run all cells top to bottom (Kernel → Restart & Run All)

## Presentation Link
https://docs.google.com/presentation/d/14Uw_w_XmHq_hL8TN73tkGXthJAZl2G3-MVwn2Jp4eJw/edit?usp=sharing




   
