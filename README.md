# feka Kernel Builder for POCO F4 (munch)

Automated GitHub Actions builder for **feka Kernel** on the Xiaomi POCO F4 / Redmi K40S (**`munch`**), powered by the Qualcomm Snapdragon 870 (`sm8250`).

## 🚀 Features & Optimizations
* **Target Base:** Official LineageOS 23.2 kernel source (`android_kernel_xiaomi_sm8250`).
* **KernelSU & WireGuard Built-in:** Mendukung pilihan **Midori** (bawaan, default) atau **ZephyrSU** (`afarhandanu/ZephyrSU`, opsional dengan KPM) serta in-kernel WireGuard VPN berkecepatan tinggi.
* **Thermal Charging Fix (Anti-Tekor Aman):** Floor pengisian daya seimbang 1.8A (~9W) agar baterai tetap bertambah saat gaming tanpa memicu overheat berlebih.
* **GPU Undervolt (UV):** Varian DTB undervolt untuk menjaga GPU Adreno 650 tetap adem saat gaming.
* **CPU Schedutil EAS + UCLAMP:** Fix default governor ke `schedutil` berbasis Energy Model serta aktifkan `UCLAMP_TASK` untuk respons cepat UI/gaming tanpa overheat saat idle.
* **UFS 3.1 Storage I/O Optimization:** Mengganti default single-queue CFQ (`ufshcd` non-blk-mq) ke `deadline` (dengan `noop`, `mq-deadline`, & `kyber` tersedia) agar latensi baca/tulis UFS jauh lebih rendah.
* **Wi-Fi & Low-Latency Network Stack:** Nonaktifkan `CONFIG_CFG80211_DEFAULT_PS` agar Wi-Fi tidak masuk power-save agresif secara default, dipadukan dengan **TCP BBR + CAKE + FQ-CoDel** anti-bufferbloat untuk kestabilan ping saat gaming kompetitif.
* **Anti-Bottleneck zRAM:** Default kompresi memori instan LZ4 (throughput ~4.5GB/s tanpa beban CPU saat 120 FPS gaming) dengan backend ZSTD siap pakai.
* **Ultra-Lean Overhead:** Memangkas habis modul debugging dan tracing berat (`CONFIG_DEBUG_KERNEL=n`, `CONFIG_FTRACE=n`, `CONFIG_DYNAMIC_DEBUG=n`, `CONFIG_SLUB_DEBUG=n`, `CONFIG_SCHED_DEBUG=n`, `CONFIG_SCHEDSTATS=n`).
* **Android 16 Ready:** Spoof uname kernel `5.15.190` agar kompatibel penuh dengan `bpfloader`/`netbpfload`.
* **Packaging:** Automatically outputs an **AnyKernel3 flashable zip** and raw **`Image.gz` / `dtbo.img` / `dtb.img`**.

## 🛠️ How to Trigger the Build
1. Go to the **[Actions](../../actions)** tab in this repository.
2. Select **Build feka Kernel (POCO F4)** on the left sidebar.
3. Click the **Run workflow** dropdown button.
4. Choose **KernelSU Variant** (`midori` or `zephyrsu`) and optionally **Enable SukiSU KPM** (ZephyrSU only), then confirm.
5. Wait ~7 to 10 minutes. When finished, download the **`feka-Kernel-munch-<variant>-package`** artifact!
