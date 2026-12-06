# Sydney Hotel Reservation & Billing System

A C# console application that automates guest reservation tracking, calculates accommodation charges using tiered nightly rates, applies optional room service fees, and generates a summary report highlighting the highest and lowest spenders.

## Features

- **Guest Booking Entry:** Records up to 20 customer reservations, capturing guest name, length of stay (1–20 nights), and room service preference.
- **Input Validation:** Ensures the number of nights entered falls strictly between 1 and 20 before proceeding.
- **Tiered Pricing Calculation:** Automatically computes accommodation costs based on the duration of stay:
  - **1–3 nights:** $100.00 per night
  - **4–10 nights:** $80.50 per night
  - **11–20 nights:** $75.30 per night
- **Room Service Surcharge:** Adds a **10%** service fee to the base cost if `"yes"` is selected.
- **Reservation Summary & Analytics:** Displays a formatted table of all bookings and identifies the customers with the highest and lowest total spending.

## Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download) or .NET Framework (C# console environment)
- Visual Studio, Visual Studio Code, or the `dotnet` CLI

## How to Run

1. Save the code in a C# console project (e.g., `Program2.cs`).
2. Open a terminal in the project directory and run:
   ```bash
   dotnet run


## Week 6 Activity: Version Control with GitHub

This repository demonstrates basic Git and GitHub workflows using **GitHub Desktop** with the Sydney Hotel Reservation & Billing C# program (`Program2.cs`).

### Tasks Completed
- **Task 1 & 2 – Setup:** Created a GitHub account (`rosanyadav085-bot`) and installed GitHub Desktop to manage repositories locally.
- **Task 3 – Initial Upload:** Published the previous lab's C# hotel reservation program (`Program2.cs`) to the `Week-6` repository using GitHub Desktop.
- **Task 4 & 5 – Code Changes & Status Tracking:** Made two improvements to `Program2.cs`, verified the modified file statuses in GitHub Desktop, and committed/pushed the updated files to GitHub:
  1. **Summary Table Formatting:** Fixed spelling and column headers in the reservation summary table (`Summary of Reservations`, `Nights`, `Room Service`, `Charge`).
  2. **Input & Output Improvements:** Made the room service `"yes"` check case-insensitive and formatted currency values to two decimal places (`F2`).
- **Task 6 – What I Learned:**
  - How version control tracks file additions, modifications, and commit history over time.
  - How to inspect local file statuses and diffs in **GitHub Desktop** before committing changes.
  - How to synchronize local code edits with a remote GitHub repository using commits and pushes, which is essential for collaborative software development.
