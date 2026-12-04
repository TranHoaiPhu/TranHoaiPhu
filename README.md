<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Trần Hoài Phú - UIT (VNU-HCM), Bosch" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://linkedin.com/in/tranhoaiphu"><img src="https://img.shields.io/badge/LinkedIn-tranhoaiphu-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://orcid.org/0009-0002-9869-935X"><img src="https://img.shields.io/badge/ORCID-0009--0002--9869--935X-a6ce39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://www.npmjs.com/package/hardenship"><img src="https://img.shields.io/npm/v/hardenship?style=flat-square&label=hardenship&color=ea580c&logo=npm" alt="hardenship on npm" /></a>
  <a href="https://www.npmjs.com/package/cachescope"><img src="https://img.shields.io/npm/v/cachescope?style=flat-square&label=cachescope&color=2563eb&logo=npm" alt="cachescope on npm" /></a>
  <a href="https://github.com/sponsors/TranHoaiPhu"><img src="https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?style=flat-square&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" /></a>
  <a href="mailto:piotran06@gmail.com"><img src="https://img.shields.io/badge/Email-piotran06%40gmail.com-334155?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### About Me

I'm a student at the **University of Information Technology (UIT, VNU-HCM)** in Vietnam, currently working at **Bosch**.

Most of my time goes into systems software, embedded robotics (ROS 2 / Nav2), on-device speech pipelines (Vietnamese TTS, text normalization FSTs, ONNX export), and lightweight security/diagnostics CLIs published on npm.

---

### Publications

- **Phu Tran-Hoai**, Dai Tran-Phuoc, Chuong Dang-Le-Bao, Quan Le-Trung. *Lightweight Autonomous Exploration on Embedded Robots: A Benchmark with Nav2 and Explore-Lite.* **2025 RIVF International Conference on Computing and Communication Technologies (RIVF)**, pp. 1309-1314, IEEE, 2025. [[IEEE Xplore](https://ieeexplore.ieee.org/document/11365146)] [[DOI: 10.1109/RIVF68649.2025.11365146](https://doi.org/10.1109/RIVF68649.2025.11365146)]

---

### Public Projects & Plugins

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/TranHoaiPhu/hardenship">HardenShip</a></h4>
      <p>
        <a href="https://www.npmjs.com/package/hardenship"><img src="https://img.shields.io/npm/v/hardenship?style=flat-square&color=ea580c" alt="npm version" /></a>
        <a href="https://www.npmjs.com/package/hardenship"><img src="https://img.shields.io/npm/dm/hardenship?style=flat-square&color=ea580c" alt="downloads" /></a>
        <a href="https://github.com/TranHoaiPhu/hardenship/actions/workflows/ci.yml"><img src="https://github.com/TranHoaiPhu/hardenship/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
      </p>
      <p>Zero-dependency static security scanner, secret detector, release-artifact gate, and STRIDE threat modeling CLI/plugin with SARIF 2.1.0 output.</p>
      <pre><code>npx hardenship scan .</code></pre>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/TranHoaiPhu/cachescope">cachescope</a></h4>
      <p>
        <a href="https://www.npmjs.com/package/cachescope"><img src="https://img.shields.io/npm/v/cachescope?style=flat-square&color=2563eb" alt="npm version" /></a>
        <a href="https://www.npmjs.com/package/cachescope"><img src="https://img.shields.io/npm/dm/cachescope?style=flat-square&color=2563eb" alt="downloads" /></a>
        <a href="https://github.com/TranHoaiPhu/cachescope/actions/workflows/ci.yml"><img src="https://github.com/TranHoaiPhu/cachescope/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
      </p>
      <p>Offline prompt-cache forensic analyzer, token-waste debugger, and 5m vs 1h TTL break-even simulator with CLI and stdio MCP server interfaces.</p>
      <pre><code>npx cachescope</code></pre>
    </td>
  </tr>
</table>

Other public repos:
- **[devsecops-prime-video](https://github.com/TranHoaiPhu/devsecops-prime-video)**: Containerized DevSecOps CI/CD pipeline with Kubernetes, Jenkins, Docker, and AWS.
- **[RadarCar_Using-ESP32-ESP32-CAM](https://github.com/TranHoaiPhu/RadarCar_Using-ESP32-ESP32-CAM)**: Embedded C++ firmware for an ESP32 / ESP32-CAM radar vehicle.

---

### Open-Source Contributions

| Repository | Merged Work |
| --- | --- |
| **[k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)** | Vietnamese Piper TTS lexicon generator ([#4373](https://github.com/k2-fsa/sherpa-onnx/pull/4373)), pure-Pynini Vietnamese text normalization FST ([#4387](https://github.com/k2-fsa/sherpa-onnx/pull/4387)), Python / C++ / C API examples and CI ([#4388](https://github.com/k2-fsa/sherpa-onnx/pull/4388), [#4392](https://github.com/k2-fsa/sherpa-onnx/pull/4392), [#4393](https://github.com/k2-fsa/sherpa-onnx/pull/4393)), Rumble-2-Flash ONNX export and Qwen3-ASR special-token fix ([#4390](https://github.com/k2-fsa/sherpa-onnx/pull/4390), [#4395](https://github.com/k2-fsa/sherpa-onnx/pull/4395)), `clang-tidy 23` C++ fixes ([#4397](https://github.com/k2-fsa/sherpa-onnx/pull/4397)) |
| **[k2-fsa/sherpa](https://github.com/k2-fsa/sherpa)** | Pre-trained model documentation for Rumble-2-Flash ([#860](https://github.com/k2-fsa/sherpa/pull/860)) |
| **[NVIDIA/NeMo-text-processing](https://github.com/NVIDIA/NeMo-text-processing)** | Vietnamese text normalization for capitalized sentence-start date keywords ([#551](https://github.com/NVIDIA/NeMo-text-processing/pull/551)) |

All merged upstream pull requests: [GitHub search](https://github.com/search?q=is%3Apr+author%3ATranHoaiPhu+is%3Amerged+-user%3ATranHoaiPhu&type=pullrequests).

---

### Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,cpp,ts,js,nodejs,pytorch,docker,kubernetes,aws,cloudflare,linux,git&perline=12&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=python,cpp,ts,js,nodejs,pytorch,docker,kubernetes,aws,cloudflare,linux,git&perline=12&theme=light" />
    <img src="https://skillicons.dev/icons?i=python,cpp,ts,js,nodejs,pytorch,docker,kubernetes,aws,cloudflare,linux,git&perline=12&theme=dark" alt="Python, C++, TypeScript, JavaScript, Node.js, PyTorch, Docker, Kubernetes, AWS, Cloudflare, Linux, Git" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=TranHoaiPhu&theme=transparent&hide_border=true&ring=38bdf8&fire=f97316&currStreakLabel=38bdf8&sideLabels=94a3b8&dates=64748b&currStreakNum=f8fafc&sideNums=f8fafc" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=TranHoaiPhu&theme=transparent&hide_border=true&ring=0284c7&fire=ea580c&currStreakLabel=0284c7&sideLabels=475569&dates=64748b&currStreakNum=0f172a&sideNums=0f172a" />
    <img src="https://streak-stats.demolab.com/?user=TranHoaiPhu&theme=transparent&hide_border=true&ring=38bdf8&fire=f97316&currStreakLabel=38bdf8&sideLabels=94a3b8&dates=64748b&currStreakNum=f8fafc&sideNums=f8fafc" alt="GitHub Streak" />
  </picture>
</p>

---

## 💖 Sponsor / Donate

If you find my work helpful, you can support me via **[GitHub Sponsors](https://github.com/sponsors/TranHoaiPhu)** or Crypto:

- **USDT (Tron / TRC20):** `TPZ4zb8iPQDCFbVDT4beqSPf8KQDNoD2DA`
- **USDT / BNB (BNB Smart Chain / BEP20):** `0xc5fc6998b4a9936b4d48c656244a3303f65dd803`
- **USDC (Base):** `0xc5fc6998b4a9936b4d48c656244a3303f65dd803`
- **SOL (Solana):** `BDmNifFUrVrhdbZhryi7TNNKHiCnEX161KnWT6tNiTAb`
- **BTC (Bitcoin):** `16Nyd4goqgrCzZt6SQcmgJv3JNRPv3it25`
