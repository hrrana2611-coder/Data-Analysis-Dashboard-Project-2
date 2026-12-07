# ✈️ Customer Trip Booking Analysis Dashboard (Excel)

An interactive Excel dashboard that analyses 50,000 airline customer trip bookings across sales channels, trip types, booking origins, flight days and add-ons to understand what drives booking confirmation.

---

## 🎯 Objectives

- Clean and prepare raw airline booking data for analysis.
- Measure the overall booking conversion rate (confirmed vs. not confirmed).
- Compare performance across sales channels, trip types and trip durations.
- Identify the top booking origins (countries) and the best flight days.
- Check whether add-ons (extra baggage, preferred seat, in-flight meals) influence booking confirmation.
- Help the business decide where to focus marketing, pricing and sales efforts.

---

## 📁 Dataset Used

- **File:** [[Customer Trip Booking.xlsx](https://github.com/hrrana2611-coder/Data-Analysis-Dashboard-Project-2/blob/main/Customer%20Trip%20Booking.xlsx)]
- **Records:** 50,000 bookings, 18 columns
- **Sheets:** `Customer Trip Booking` (data), `Pivot Tables` (analysis), `Chart` (dashboard)
- **Key columns:** sales channel, trip type, purchase lead, length of stay, flight day, route, booking origin, add-on choices, flight duration, booking completion

---

## ❓ Questions / KPIs Solved

1. What is the total number of bookings? **(50,000)**
2. How many bookings were confirmed, and what is the conversion rate? **(7,478 confirmed, 14.96%)**
3. How many passengers were in confirmed bookings? **(12,338 out of 79,562)**
4. Which sales channel (Internet or Mobile) brings the most confirmed bookings?
5. Which trip type (RoundTrip, OneWay, CircleTrip) generates the most confirmed bookings?
6. Which are the top 5 booking origins by confirmed bookings?
7. Which flight day has the most confirmed bookings?
8. Which trip duration group (Small, Average, Long) performs best?
9. Do customers who add add-ons confirm bookings more often than those who don't?

---

## ⚙️ Process of the Project

1. **Data Collection:** Loaded the raw customer booking dataset (50,000 records) into Excel.
2. **Data Cleaning:** Checked for missing values, inconsistent entries and correct data types.
3. **Data Preparation:** Created helper columns: `Trip Duration`, `Add ons Status`, `Booking Status` and `confirmed_passengers`.
4. **Pivot Tables:** Built pivot tables for booking status, sales channel, trip type, booking origin, flight day, trip duration and add-ons.
5. **KPI Calculation:** Calculated total bookings, confirmed bookings, conversion rate and total passengers.
6. **Dashboard Creation:** Combined the pivot tables and charts into a single dashboard.
7. **Insight Generation:** Interpreted the results to draw business recommendations.

---

## 🖼️ Dashboard Preview

*Dashboard image: [[customer_trip_booking.png](https://github.com/hrrana2611-coder/Data-Analysis-Dashboard-Project-2/blob/main/customer_trip_booking.png)*]

---

## ✅ Conclusion

Only about **15% of bookings (7,478 out of 50,000)** end up confirmed, and conversion varies a lot by segment. Round-trip customers, Internet bookings, short trips (up to 10 days) and customers who choose add-ons convert the most. Markets like Malaysia perform strongly, while high-volume markets like Australia convert poorly and offer the biggest room for improvement.

**Recommendations:**
- Promote add-ons (extra baggage and preferred seats) during booking, since they are linked to higher confirmation rates.
- Improve the Mobile booking experience to close the gap with the Internet channel.
- Run targeted campaigns in high-volume, low-conversion markets such as Australia.
- Focus marketing on short round-trip packages, which convert best.
- Schedule offers around high-performing days such as Wednesday.

---

## 👤 Author

**Harsh Rajeshkumar Rana**: [@hrrana2611-coder](https://github.com/hrrana2611-coder)


⭐ If you found this project useful, consider giving the repository a star!
