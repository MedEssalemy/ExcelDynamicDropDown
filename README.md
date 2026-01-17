# Dynamic Dropdown Lists in Excel (Quick Demo)

This repository contains a simple Excel demo showing how to move from a **classic unfiltered dropdown list** to a **dynamic, automatically filtered dropdown list** using modern Excel functions.

The goal is to demonstrate how a small change in design can significantly improve **data entry UX**, **maintainability**, and **data quality**.

🎥 **YouTube Demo**  
[![Dynamic Dropdown Lists in Excel – Demo](https://img.youtube.com/vi/BfyC7fPy9LU/maxresdefault.jpg)](https://www.youtube.com/watch?v=BfyC7fPy9LU)

---

## 📌 Problem

Traditional Excel dropdown lists:
- Are based on **static ranges**
- Do **not update automatically** when new values are added
- Often include **duplicates**
- Become hard to maintain in real business files

---

## ✅ Solution Demonstrated

This demo shows how to build a **dynamic filtered dropdown list** that:
- Updates automatically when source data changes
- Removes duplicate values
- Can be sorted for better readability
- Requires **zero manual maintenance**

This is achieved using:
- `UNIQUE()`
- `SORT()` (optional)
- Dynamic array spill ranges (`#`) in Data Validation

---

## 🧠 Key Concepts Used

- Excel Dynamic Array Functions  
- Data Validation with spill ranges  
- Separation between raw data and UX layer  
- Better user experience for data entry scenarios

---

## 📂 File Structure

- **Excel file**
  - Raw data source
  - Helper area with dynamic formulas
  - Dropdown cell using Data Validation

No VBA, no Power Query — 100% native Excel.

---

## 🧪 Use Cases

- Data entry templates
- Reporting tools
- Forms shared with multiple users
- Files that evolve over time (new values added frequently)

---

## 🏁 Outcome

By switching from a static dropdown to a dynamic filtered one:
- Users get faster and cleaner data entry
- File maintenance effort drops significantly
- The solution scales naturally as data grows

---

## 📎 Notes

- Requires Excel with Dynamic Arrays support (Excel 365 / Excel 2021+)
- The demo is intentionally minimal and focused on the concept

---

If you find this useful, feel free to reuse the pattern in your own Excel tools.
