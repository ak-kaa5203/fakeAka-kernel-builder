# feka Kernel Builder for POCO F4 (munch)

Automated GitHub Actions builder for **feka Kernel** on the Xiaomi POCO F4 / Redmi K40S (**`munch`**), powered by the Qualcomm Snapdragon 870 (`sm8250`).

## 🚀 Features & Optimizations
* **Target Base:** Official LineageOS 23.2 kernel source (`android_kernel_xiaomi_sm8250`).
* **KernelSU Built-in:** Clean integration with official KernelSU (no manual patching required).
* **Thermal Charging Fix (Anti-Tekor Aman):** Floor pengisian daya seimbang 1.8A (~9W) agar baterai tetap bertambah saat gaming tanpa memicu overheat berlebih.
* **GPU Undervolt (UV):** Varian DTB undervolt untuk menjaga GPU Adreno 650 tetap adem saat gaming.
* **Balanced EAS Scheduler & zRAM LZ4:** Optimasi penempatan task CPU dan dekompresi memori instan untuk menghemat daya.
* **TCP BBR:** Better packet pacing and lower latency for competitive mobile gaming.
* **Lightweight:** Stripped unnecessary debugging symbols (`CONFIG_DEBUG_KERNEL=n`, `CONFIG_SLUB_DEBUG=n`, `CONFIG_SCHED_DEBUG=n`).
* **Packaging:** Automatically outputs an **AnyKernel3 flashable zip** and raw **`Image.gz` / `dtbo.img` / `dtb.img`**.

## 🛠️ How to Trigger the Build
1. Go to the **[Actions](../../actions)** tab in this repository.
2. Select **Build feka Kernel (POCO F4)** on the left sidebar.
3. Click the **Run workflow** dropdown button, then confirm.
4. Wait ~7 to 10 minutes. When finished, download the **`feka-Kernel-munch`** artifact!
