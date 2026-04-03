# 🏨 Hotel Bookings Data Analysis

An end-to-end Exploratory Data Analysis (EDA) project on hotel booking data, covering cancellation behavior, revenue patterns, customer segmentation, and business KPIs.

---

## 📁 Project Structure
---

## 📊 Dataset Overview

The dataset contains hotel booking records with the following key features:

| Column | Description |
|---|---|
| `customer_id`, `property_id` | Unique identifiers |
| `city`, `star_rating` | Hotel location and category |
| `booking_date`, `check_in_date`, `check_out_date` | Date information |
| `room_type`, `num_rooms_booked`, `stay_type` | Booking details |
| `booking_channel` | Channel used (OTA, Direct, etc.) |
| `selling_price`, `costprice`, `markup` | Pricing & profit data |
| `booking_status`, `refund_amount` | Cancellation & refund info |
| `cashback`, `Coupon USed?` | Promotions usage |

---

## 🔍 Analysis Sections

### 1. Data Cleaning
- Removed duplicates
- Parsed date columns to datetime
- Engineered features: `stay_length`, `profit`, `is_cancelled`, `is_repeat_customer`

### 2. Key Observations
- Bookings by channel, star rating, and room type
- Cancellation rates across channels, star ratings, and room types
- Refund amounts vs. cancellation status

### 3. Root Cause Analysis
- Profit contribution by booking channel
- Average selling price by star rating
- Stay length distribution
- Monthly booking trends

### 4. Business Metrics
- Coupon usage impact on revenue
- Cashback vs. selling price relationship
- Repeat vs. new customer cancellation behavior

---

## 🛠️ Tech Stack

- **Python 3**
- **Pandas** — data manipulation
- **NumPy** — numerical operations
- **Matplotlib** — visualizations
- **Seaborn** — statistical plots

---

## 🚀 Getting Started
```bash
# Clone the repository
git clone https://github.com/your-username/hotel-bookings-analysis.git
cd hotel-bookings-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch the notebook
jupyter notebook Hotel_bookings_analysis_shivamsharma.ipynb
```

---

## 📌 Key Insights

- Identified which booking channels have the highest cancellation rates
- Revealed profit distribution across hotel star ratings
- Analyzed the effect of coupons and cashback on average selling price
- Segmented repeat vs. new customers by cancellation likelihood

---

## 👤 Author

**Shivam Sharma**  
