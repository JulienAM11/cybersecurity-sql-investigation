🔐 Cybersecurity SQL Investigation Project

## 📌 Project Overview

In this project, I used SQL to investigate potential security incidents involving login activity and employee systems within an organization. By applying filtering techniques such as `AND`, `OR`, `NOT`, and `LIKE`, I analyzed login attempts, identified suspicious behavior, and retrieved targeted employee data for system updates.

This project demonstrates hands-on experience with SQL in a cybersecurity context, similar to tasks performed by Security Operations Center (SOC) analysts.

---

## 🛠️ Tools & Skills Used

* SQL (Filtering, Pattern Matching)
* Log Analysis
* Security Investigation Techniques
* Data Analysis

---

## 🔍 Key Investigations

### 1. After-Hours Failed Login Attempts

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00:00'
AND success = 0;
```

**Insight:** Identifies failed login attempts outside business hours, which may indicate unauthorized access attempts.

---

### 2. Login Activity on Suspicious Dates

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09'
OR login_date = '2022-05-08';
```

**Insight:** Helps investigate activity surrounding a known security event.

---

### 3. Login Attempts Outside Mexico

```sql
SELECT *
FROM log_in_attempts
WHERE country NOT LIKE 'MEX%';
```

**Insight:** Detects login attempts from foreign locations.

---

### 4. Marketing Employees in East Building

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
AND office LIKE 'East%';
```

**Insight:** Targets specific systems for updates or audits.

---

### 5. Employees in Finance or Sales

```sql
SELECT *
FROM employees
WHERE department IN ('Finance', 'Sales');
```

**Insight:** Retrieves employees for department-wide updates.

---

### 6. Employees Not in IT

```sql
SELECT *
FROM employees
WHERE department <> 'Information Technology';
```

**Insight:** Identifies employees who still require system updates.

---

## 🧠 Key Concepts Demonstrated

* SQL filtering with `AND`, `OR`, `NOT`
* Pattern matching with `LIKE` and `%`
* Date and time-based filtering
* Investigating login anomalies
* Security-focused data analysis

---

## 💼 Why This Project Matters

This project simulates real-world cybersecurity tasks such as:

* Monitoring login activity
* Detecting suspicious behavior
* Supporting incident investigations
* Assisting with system security updates

---

## 📈 Next Steps

* Expand queries to include failed login thresholds
* Visualize login patterns
* Integrate with SIEM tools

---

## 👤 Author

Julien Marshall
Aspiring Cybersecurity Analyst | SOC Analyst Track
