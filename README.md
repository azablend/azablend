from pathlib import Path
import zipfile

root = Path("/mnt/data/azablend_persona5_static")
assets = root / "assets"
assets.mkdir(parents=True, exist_ok=True)

readme = """<div align="center">

<img src="assets/persona-style-banner.svg" alt="AKSHAY — Computer Systems" width="100%">

# AKSHAY SANAL

**ECE student · Computer Systems · Computer Architecture**

[![GitHub](https://img.shields.io/badge/GitHub-azablend-111111?style=for-the-badge&logo=github&logoColor=white)](https://github.com/azablend)
[![Focus](https://img.shields.io/badge/FOCUS-COMPUTER%20SYSTEMS-e60012?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/STATUS-BUILDING-111111?style=for-the-badge)](#)

*Taking the long route. Building things that work.*

</div>

---

## `./whoami`

```json
{
  "name": "Akshay Sanal",
  "field": "Electronics & Communication Engineering",
  "interests": [
    "Computer Architecture",
    "Embedded Systems",
    "Digital Design"
  ],
  "currently": "Learning and building"
}
```

## `./current-mission`

I'm an ECE student interested in how computers work beneath the surface — from digital logic and processor architecture to low-level software and embedded systems.

- Strengthening my foundations in computer architecture and digital systems.
- Exploring ROS 2 simulation for an underwater autonomous vehicle.
- Developing practical skills in C/C++, Python, Verilog and Linux.

## `./toolkit`

**Languages & hardware**

![C](https://img.shields.io/badge/C-111111?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-111111?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-111111?style=flat-square)
![Assembly](https://img.shields.io/badge/Assembly-111111?style=flat-square)

**Tools & platforms**

![Linux](https://img.shields.io/badge/Linux-111111?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-111111?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-111111?style=flat-square&logo=docker&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-111111?style=flat-square&logo=ros&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-111111?style=flat-square&logo=blender&logoColor=white)

## `./projects`

| Project | Description | Status |
|:--|:--|:--|
| **Underwater AUV Simulation** | ROS 2 simulation workflow for an autonomous underwater vehicle. | In progress |
| **THE ROAD — Computer Architecture** | Learning roadmap covering ISA design, RISC-V tooling, cache simulation and processor concepts. | Learning |

## `./contact`

<div align="center">

[![GitHub](https://img.shields.io/badge/GITHUB-azablend-e60012?style=for-the-badge&logo=github&logoColor=white)](https://github.com/azablend)
[![Email](https://img.shields.io/badge/EMAIL-CONTACT-111111?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR_EMAIL@example.com)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-CONNECT-111111?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR_LINKEDIN/)

</div>

---

<div align="center">
<sub>PERSONA-INSPIRED RED / BLACK VISUAL THEME · BUILT BY AKSHAY</sub>
</div>
"""

svg = """<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="360" viewBox="0 0 1200 360" role="img" aria-labelledby="title">
  <title id="title">Akshay — Computer Systems</title>
  <defs>
    <pattern id="halftone" width="12" height="12" patternUnits="userSpaceOnUse">
      <circle cx="2" cy="2" r="1.7" fill="#fff" opacity=".22"/>
    </pattern>
  </defs>
  <rect width="1200" height="360" fill="#080808"/>
  <path d="M0 0H1200L1040 82H0Z" fill="#e60012"/>
  <path d="M0 282L280 208 420 360H0Z" fill="#e60012"/>
  <path d="M0 0H390L250 360H0Z" fill="url(#halftone)"/>
  <path d="M780 0H1200V360H1080L970 245 850 270Z" fill="url(#halftone)"/>
  <path d="M70 78L1130 45 1080 300 35 325Z" fill="#101010" stroke="#fff" stroke-width="8"/>
  <path d="M90 95L1105 66 1060 282 62 305Z" fill="none" stroke="#e60012" stroke-width="5"/>
  <g transform="translate(125 125) rotate(-3)">
    <text x="0" y="0" fill="#fff" font-family="Arial, Helvetica, sans-serif" font-size="24" font-weight="800" letter-spacing="7">AZABLEND / README.md</text>
    <text x="-5" y="105" fill="#e60012" stroke="#fff" stroke-width="2" paint-order="stroke" font-family="Arial Black, Arial, sans-serif" font-size="88" font-weight="900" letter-spacing="-3">AKSHAY</text>
    <text x="3" y="151" fill="#fff" font-family="Arial, Helvetica, sans-serif" font-size="23" font-weight="700" letter-spacing="5">COMPUTER SYSTEMS · ECE · BUILDING</text>
  </g>
  <path d="M910 92L1110 85 1088 132 888 139Z" fill="#e60012"/>
  <text x="1000" y="119" text-anchor="middle" fill="#fff" font-family="Arial, Helvetica, sans-serif" font-size="18" font-weight="900" letter-spacing="3">TAKE YOUR SHOT</text>
  <path d="M0 338L1200 315" stroke="#fff" stroke-width="3" opacity=".8"/>
</svg>
"""

(root / "README.md").write_text(readme, encoding="utf-8")
(assets / "persona-style-banner.svg").write_text(svg, encoding="utf-8")

zip_path = Path("/mnt/data/azablend_persona5_static.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    z.write(root / "README.md", "README.md")
    z.write(assets / "persona-style-banner.svg", "assets/persona-style-banner.svg")

print("Static README package created:")
print(zip_path)
print(root / "README.md")
print(assets / "persona-style-banner.svg")
