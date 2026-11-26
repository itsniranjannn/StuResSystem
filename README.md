<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=120&color=0:0d1117,50:991b1b,100:ef4444&section=header&text=Anka%20%E2%80%94%20StuResSystem&fontSize=40&fontColor=ffffff&fontAlignY=50&animation=fadeIn" width="100%" alt="Anka Header"/>

<a href="https://github.com/itsniranjannn/StuResSystem">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=600&size=21&duration=2600&pause=800&color=F87171&center=true&vCenter=true&width=680&lines=Student+Result+Analysis+%26+Ranking+System.;QR-verified+marksheets+%26+TU+grading+engine.;Early-warning+risk+score+%26+GPA+forecasting.;Built+for+schools%2C+colleges+%26+universities." alt="Typing animation"/>
</a>

<br/>

![React 18](https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MySQL 8.4](https://img.shields.io/badge/MySQL-8.4-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-Framer_Motion-000000?style=for-the-badge&logo=three.js&logoColor=white)

<br/>

**[Overview](#overview) · [Features](#features) · [Quick Start](#quick-start) · [Connect](#connect)**

</div>

---

## Overview

**Anka (StuResSystem)** is a role-based student result analysis, ranking, and daily-class management platform (BCA 8th Semester Project III, TU CACS452). It ships unbranded so any school, college, or university can configure its own programs, subjects, terms, and grading rules.

---

## Features

<table>
<tr>
<td width="50%" valign="top">

### Results & Verification
- **TU & NEB Grading Engine**: credit-weighted SGPA/CGPA and back-paper recalculation
- **QR-Verified Marksheets**: 10-letter verification code checked at `/verify`
- **Public `/gpa` Calculator**: instant SGPA/CGPA check with back-paper support
- **Automated Email**: notifies students and guardians on result publish

</td>
<td width="50%" valign="top">

### Analytics & Daily Classes
- **Early-Warning Risk Score**: combines attendance, GPA trend, and internal marks
- **Custom Algorithms**: Merge-sort ranking, linear regression forecast, k-means clustering
- **Daily Classes**: timetable clash detection, class diary, and assignments
- **4 Roles**: Public, Student, Teacher, and Admin + `Ctrl/Cmd + K` palette

</td>
</tr>
</table>

---

<details>
<summary><b>Quick Start & Demo Logins (click to expand)</b></summary>

### Setup (Windows)
```bash
setup-mysql.cmd                          # once
start-mysql.cmd                          # keep open
cd backend && npm install && copy .env.example .env
npm run db:setup
npm start                                # API on http://localhost:5000
cd ../frontend && npm install && npm run dev   # UI on http://localhost:5191
```

### Demo Logins
| Role | Email | Password |
| :--- | :--- | :--- |
| Admin | `admin@anka.test` | `Admin@123` |
| Teacher | `teacher1@anka.test` | `Teacher@123` |
| Student | `student@anka.test` | `Student@123` |

</details>

---

## Connect

<div align="center">

<a href="mailto:katwalniranjan7@gmail.com"><img src="https://img.shields.io/badge/katwalniranjan7%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://github.com/itsniranjannn"><img src="https://img.shields.io/badge/itsniranjannn-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=80&color=0:0d1117,50:991b1b,100:ef4444&section=footer" width="100%" alt=""/>

</div>
