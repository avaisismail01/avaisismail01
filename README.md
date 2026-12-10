<p align="center">
  <img src="./banner.svg" alt="Avais Ismail — Cloud & Data Engineer" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=640&lines=Building+ETL+pipelines+on+AWS;Turning+raw+data+into+reliable+insights;Python+%C2%B7+SQL+%C2%B7+Terraform+%C2%B7+CI%2FCD;Open+to+Cloud+%26+Data+Engineering+roles+in+Germany" alt="Typing intro">
</p>

I build cloud infrastructure and ETL pipelines on AWS that turn raw data into something reliable, queryable and useful.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-avaisismail46-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/avaisismail46)
[![Email](https://img.shields.io/badge/Email-avaisismail01%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:avaisismail01@gmail.com)
![Open to work](https://img.shields.io/badge/Open%20to%20work-Cloud%20%2F%20Data%20Engineering%20%C2%B7%20Germany-2EA44F?style=for-the-badge)

---

## 🔎 About Me

- 🎓 **M.Sc. Computer Science** - IU International University of Applied Sciences, Berlin (2023 – 2025)
  - Thesis: *Automating ETL Pipelines in Cloud Environments for Real-Time Data Processing*
- 🎓 **B.E. Information Science & Engineering** - Maharaja Institute of Technology Mysore (2018 – 2022)
- ☁️ Currently going deeper into **lakehouse architecture** with Apache Iceberg on AWS
- 🗣️ English (IELTS 6.0) · German (B1, conversational)

---

## 🚀 Featured Projects

### 📊 [AWS Cloud Server Dashboard](https://github.com/avaisismail01/aws-cloud-server-dashboard)
Flask dashboard deployed on an **Ubuntu EC2** server that monitors live server health (CPU, memory, disk, uptime, hostname and OS), served publicly behind **Nginx** as a reverse proxy and locked down with AWS security groups.
`Python` `Flask` `psutil` `Jinja2` `Nginx` `AWS EC2` `Ubuntu`

### ☁️ [WeatherFlow Cloud](https://github.com/avaisismail01/weatherflow-cloud)
**Serverless data lake on AWS** that collects weather data every hour, cleans it daily with PySpark and makes it queryable with SQL. The whole stack is defined in **Terraform**, tested in **GitHub Actions** and monitored with email alerts, and runs for **under $1 a month**.
- Hourly **Lambda** extraction → raw JSON in **S3** → daily **Glue (PySpark)** job → partitioned Parquet → **Athena** SQL
- Least-privilege IAM, encrypted private S3, budget alerts and query limits by design
- 0 duplicate rows and 0 missing hours on every complete day; the city summary query in Athena scans only 28 KB

`AWS Lambda` `S3` `Glue` `PySpark` `Athena` `EventBridge` `CloudWatch` `SNS` `Terraform` `GitHub Actions`

### 🌦️ [WeatherFlow ETL](https://github.com/avaisismail01/weatherflow-etl)
End-to-end **Python ETL pipeline** that collects live weather data for German cities every hour, validates it and loads it into SQLite for analysis and charts. Runs are **idempotent**, so re-running never creates duplicates, and one failing city never stops the run. This is the local version that WeatherFlow Cloud rebuilds on AWS.
`Python` `REST APIs` `SQLite` `matplotlib` `Windows Task Scheduler`

---

## 🛠️ Tech Stack

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**AWS Services:** EC2 · S3 · Lambda · Glue · Athena · EventBridge · CloudWatch · SNS · IAM (least privilege) · VPC & Security Groups

**Data Engineering**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Apache Iceberg](https://img.shields.io/badge/Apache%20Iceberg-learning-4E8EE9?style=for-the-badge&logo=apache&logoColor=white)

ETL / ELT pipelines · Serverless data lakes · Parquet & partitioning · Data quality checks

**Programming & Web**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Jinja](https://img.shields.io/badge/Jinja2-B41717?style=for-the-badge&logo=jinja&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)

**Ways of Working:** Agile (Scrum / Kanban) · CI/CD · Infrastructure as Code

---

## 📜 Certifications

- **Python 101 for Data Science** (PY0101EN) - IBM / Cognitive Class, 2026

---

## 📫 Let's Connect

I'm actively looking for **full-time Cloud Engineering and Data Engineering roles in Germany**. If you're hiring or want to talk pipelines, AWS or data platforms, reach out:

- 💼 LinkedIn: [linkedin.com/in/avaisismail46](https://www.linkedin.com/in/avaisismail46)
- 📧 Email: [avaisismail01@gmail.com](mailto:avaisismail01@gmail.com)

> *"Good data engineering is invisible - until it isn't."*
