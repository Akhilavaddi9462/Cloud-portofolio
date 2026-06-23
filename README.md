# ☁️ Cloud Portfolio — Vaddi Akhila

> A personal portfolio website built and hosted entirely on AWS S3 as a static website — **zero servers, zero cost, loads instantly worldwide.**

![Status](https://img.shields.io/badge/Status-Live-brightgreen)
![Host](https://img.shields.io/badge/Hosted%20on-AWS%20S3-orange)
![Type](https://img.shields.io/badge/Type-Static%20Website-blue)
![Made with](https://img.shields.io/badge/Made%20with-HTML%20%7C%20CSS%20%7C%20JS-cyan)

---

## 🌐 Live Demo

🔗 **[View Portfolio](https://akhilavaddi9462.github.io/Cloud-portofolio)**

---

## 👩‍💻 About Me

I'm a 3rd-year Computer Science undergraduate at Gayatri Vidya Parishad College, Visakhapatnam — aspiring Cloud Engineer with a focus on AWS, Linux, and cloud infrastructure.

---

## 🚀 Project Purpose

This portfolio is part of a **cloud hosting project** where the goal was to:

- Host a static website **without provisioning a single server**
- Use **AWS S3 Static Website Hosting** to serve the site globally
- Configure **bucket policies** for public access
- Get a **live, shareable URL** accessible over the internet

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure & content |
| CSS3 | Styling, animations, 3D effects |
| JavaScript | Scroll effects, tilt animations, interactivity |
| AWS S3 | Static website hosting |
| GitHub | Version control & backup hosting |

---

## ✨ Features

- ⚡ Instant load — no server required
- 🌍 Globally accessible via AWS S3
- 🖥️ Terminal / cloud-engineer aesthetic
- 🎴 3D tilt card animations on hover
- 📜 Scroll-reveal animations per section
- 🔮 Custom glowing cursor with trailing ring
- 📊 Scroll progress bar
- 🌊 Floating ambient terminal glyphs
- 📱 Fully responsive on mobile

---

## 📁 Project Structure

```
Cloud-portofolio/
│
├── index.html        # Complete portfolio (self-contained)
└── README.md         # You are here
```

> Everything — HTML, CSS, and JavaScript — lives in a **single `index.html` file.** No frameworks, no build step, no dependencies.

---

## ☁️ AWS S3 Hosting Setup

### Steps followed:

1. Created a public S3 bucket
2. Uploaded `index.html`
3. Enabled **Static Website Hosting** in bucket properties
4. Turned off **Block all public access**
5. Added the following **bucket policy**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::akhila-cloud-portfolio-2026/*"
    }
  ]
}
```

---

## 📬 Contact

| Platform | Link |
|---|---|
| 📧 Email | akhilavaddi03@gmail.com |
| 💼 LinkedIn | [akhila-vaddi-803085253](https://www.linkedin.com/in/akhila-vaddi-803085253/) |
| 🐙 GitHub | [Akhilavaddi9462](https://github.com/Akhilavaddi9462) |
| 📍 Location | Visakhapatnam, AP |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Built with curiosity & deployed on the cloud ☁️</p>
