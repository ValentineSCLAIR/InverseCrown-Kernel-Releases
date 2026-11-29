<div align="center">

# InverseCrown GKI

> *"Turn upside down the crown."*

**A custom GKI kernel based on `5.10-android12-9`, crafted for reliability, responsiveness, and clean OPlus driver integration.**

[![Kernel Base](https://shields.io)](https://github.com/MillenniumOSS/android_kernel_common_millennium_android12-5.10/tree/chihiro-main)
[![Compiler](https://shields.io)](https://googlesource.com)
[![Variant](https://shields.io)]()

</div>

---

## Features & Specifications

- **Base Kernel:** `5.10-android12-9` (MillenniumOSS *KagamiChihiro*)
- **Toolchain:** Built with **AOSP Clang 12.0.5** & **Thin LTO** enabled for optimal KMI stability and performance
- **Root Status:** Pure **Vanilla** (Ready for AnyKernel3, APatch, KernelSU LKM, or Magisk)

### 🧩 Backported OPlus Drivers
- **OPlus Nandswap** — Enhanced storage-backed swap memory management
- **OPlus Hybridswap** — Intelligent memory compression and swap balancing
- **OPlus Sched Assist** — Priority-aware task scheduling for smoother UI and responsiveness
- **OPlus Health Proc** — System health and thermal/resource monitoring hooks
- **OPlus Charging Bypass** — Direct power supply support to reduce battery heat and wear during heavy usage

---

## 💬 Small Q&A

<details open>
<summary><b>Q: Is there a standalone source repo for this?</b></summary>
<br>
No, as I didn't fork a new tree. Both base kernel sources—along with the exact branches used—are publicly linked below. Only the Releases repository is hosted here.
</details>

<details open>
<summary><b>Q: Is this a personal project?</b></summary>
<br>
Kind of. I'm not trying to be "different" or "impressive"—I'm just building what I need.
</details>

<details open>
<summary><b>Q: Will this be shared widely outside of this channel?</b></summary>
<br>
Likely not. I'm being upfront about relying on other developers' sources. I might share it more broadly once I maintain a kernel source built entirely from my own perspective and approach.
</details>

<details open>
<summary><b>Q: Why build this?</b></summary>
<br>
Having no proper, reliable OPlus-variant kernel for my project was frustrating, so I made my own version. I fully respect and credit the upstream work, doing this strictly to benefit my project and anyone else who finds it useful.
</details>

---

## Sources & Credits

Full credit and appreciation go strictly to the upstream maintainers whose work made this build possible:

- **Base Kernel:** [MillenniumOSS — KagamiChihiro Kernel Source](https://github.com/MillenniumOSS/android_kernel_common_millennium_android12-5.10/tree/chihiro-main) (`chihiro-main` branch)
- **OPlus Drivers:** [RapliVx — ZeroTwo-OPlus](https://github.com/RapliVx/kernel-5.10/tree/ZeroTwo-Oplus) (`ZeroTwo-Oplus` branch)

---

<div align="center">

Built with dedication by **[@TheGrayInMyFeathers](https://t.me)**

</div>
