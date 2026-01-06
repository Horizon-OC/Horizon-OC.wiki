# Mariko OC Guide

*Made with love by Dominatorul. Some parts of this guide belong to ChanseyIsTheBest, Souldbminer and Lightos_*

---

## Table of Contents
- [Safety Disclaimer](#safety-disclaimer)
- [Mariko Limits](#mariko-limits)
- [Monitoring Your Switch](#monitoring-your-switch)
- [Checking Speedo and RAM Type](#checking-speedo-and-ram-type)
- [RAM Tiers](#ram-tiers-higher-is-better)
- [OC Settings for Horizon OC](#oc-settings-for-hoc)
   - [CPU Settings](#cpu-settings)
   - [GPU Settings](#gpu-settings)
   - [RAM Settings](#ram-settings)
- [Clock Settings](#clock-settings)
   - [Mariko Max Safe on Battery](#mariko-max-safe-on-battery-hac-001-01-heg-001)
   - [Switch Lite Max Safe Clocks on Battery](#switch-lite-max-safe-clocks-on-battery-hdh-001)
   - [Mariko Max Clocks Docked and Plugged](#mariko-max-clocks-docked-and-plugged-hac-001-01-heg-001)
   - [Switch Lite Max Clocks Plugged](#switch-lite-max-clocks-plugged-hdh-001)
- [Troubleshooting](#troubleshooting)
- [How to test stability](https://rentry.co/howtoteststability)

---

# Safety Disclaimer
!!! info ** Overclocking is inherently risky as it pushes the system beyond its original design. The risk level depends on how much you overclock and whether you stay within the limits of the chip and hardware.**

!!! danger **Unstable RAM overclocking can cause NAND and/or SD card corruption, particularly if done on sysNAND. Test the overclock settings on your emuNAND and back it up before installing Horizon OC.**

---

# Mariko Limits

### Mariko PMIC Limits
- Mariko uses a **5A CPU / 10A GPU PMIC** for power delivery.  
- Staying within these limits is essential for safe operation.  
  - Exceeding the **PMIC limit** slightly is possible, but not recommended and should be done with caution.

Reducing the voltage (**undervolting, UV**) decreases power draw, current, heat and helps avoid exceeding pmic limit.

### Charger IC Limit:
- 18W limit restricts overclocking for both Erista and Mariko units (12W on Switch Lite). This is the main limiting factor, but the PMIC current limits for CPU and GPU will be reached first. 
- The "Enforce Board Limit" option can be used to avoid exeeding these limits

### GPU Scheduling

This setting adjusts how much of your GPU can be utilized:

- **On:** Limits GPU usage to ~96.7%
- **Off:** Limits GPU usage to ~99.7% (up to ~5% performance boost)
- **Recommended:** GPU scheduling **off**.
!!! danger  ** Warning:** Disabling GPU Scheduling will slightly increase power draw. Use it with caution.

---

# Monitoring Your Switch
- Use Horizon OC Monitor to indicate if you've bypassed the charger IC limit (e.g., -1W displayed while charging).
- To get the best results, be sure your battery is 10-90% to display the real charging

---

# Checking Speedo and RAM Type

1. Boot Hekate.
2. Go to Console Info > HW & Fuses.
3. Note your DRAM ID, CPU Speedo 0, CPU Speedo 2, and SoC Speedo.
   - Speedos typically range from 1450 to 1810. A higher speedo means less voltage is needed for the same clock speed. A speedo of 1650 is generally considered good.

**Speedo Brackets**
>  - Speedos are divided into **brackets**.  
>  - **CPU UV mode** depends on the position within your bracket, but the resulting **voltage** depends on your specific speedo.
>  - It doesn’t matter how high you can set CPU UV mode — what matters is using your **maximum possible** CPU UV mode.

---

#  RAM Tiers (Higher is better)

| Tier        | RAM ID           |
|-------------|------------------|
| GOD-tier    | NEI/NEE, WT:B          |
| S-tier      | AA-MGCR, AA-MGCL |
| A-tier      | WT:F             |
| B-tier      | AM-MGCJ, WT:E    |
| C-tier      | NME     |
| D-tier      | AB-MGCL    |

---

# Horizon OC Settings

## CPU Setting

- **Voltage Limit:**
  - **1120 mV:** Safe — recommended
  - **1160 mV:** Use with caution

- **Boost Clock**
  - Whatever is within **Voltage Limit**.

- **Undervolt Mode:** 1–8
  - Increase gradually if stable and find your highest stable value.
  - If the console fails to boot, lower the value.

- **Low Freq Vmin:** 590/620 mV (Can cause instability if set too low on high RAM frequencies)

- **High Freq Vmin:** 710-770 mV, 850–830 mV required for high undervolt, sometimes up to 870 mV for UV7 on high speedo (like Meha's switch)

> **ℹ️ Note:** Exceeding the PMIC limit during **Boost Mode** is safe, as it only occurs for short bursts (typically under 30 seconds), preventing long-term hardware stress.


## RAM Settings

  - **HP Mode** OFF (ON if your ram can handle it)
  
  - **RAM Frequency:** 1866BL/2133BL for docked use, 1331/1600BL for handheld use


### RAM Configuration Based on Tier for Different Base Latency

#### 1866/2133 Base Latency Tier List (Recommended docked)
| Tier | RAM ID              | Ram Clock (MHz)         | VDD2   | VDDQ  | Common Timings      | Super‑Tight (ST) Timings |
|------|---------------------|-------------------------|--------|-------|---------------------|--------------------------|
| GOD  | WT:B                | 3033–3200               | 1175 mV| 600 mV| (4‑4‑5) 5‑2‑6‑5‑6   | (6‑6‑7) 7‑2‑6‑5‑6        |
| GOD  | NEI/NEE/x267             | 3100–3300               | 1175 mV| 640 mV| (3‑3‑3) 2‑5‑5‑4‑6   | (4‑4‑4) 3‑7‑6‑6‑6        |
| S    | AA‑MGCL/MGCR        | 2766-3100               | 1175 mV| 640 mV| (4‑4‑5) 5‑5‑6‑7‑6   | (4‑4‑8) 6‑5‑7‑8‑6        |
| A    | WT:F                | 2633–2800               | 1175 mV| 600 mV| (4‑4‑2) 5‑4‑6‑3‑6   | (5‑5‑4) 5‑5‑6‑5‑6        |
| B    | MGCJ                | 2633–2833               | 1175 mV| 640 mV| (3‑2‑4) 2‑4‑4‑4‑6   | (4‑3‑8) 3‑5‑4‑4‑6          |
| B    | WT:E                | 2633–2733               | 1175 mV| 640 mV| (2‑2‑2) 2‑4‑4‑4‑6   | (3‑5‑3) 3‑5‑4‑5‑6          |
| C    | NME                 | 2500–2766               | 1175 mV| 640 mV| (2‑2‑1) 0‑1‑4‑3‑6   | (3‑3‑4) 0‑1‑4‑4‑6        |
| D    | AB‑MGCL             | 2500-2600                    | 1175 mV| 640 mV| (4‑4‑4) 4‑4‑5‑6‑6   | (4‑4‑8) 5‑5‑6‑8‑6        |

#### 1600 Base Latency Tier List (Recommended handheld)
| Tier | RAM ID              | Ram Clock (MHz) | VDD2   | VDDQ  | Common Timings        | Super Tight (ST) Timings |
|------|---------------------|-----------------|--------|-------|-----------------------|--------------------------|
| GOD  | NEI/NEE/x267        | 2500–2933       | 1175 mV| 640 mV| (3‑3‑3) 2‑5‑5‑4‑6     | (4‑4‑4) 3‑7‑6‑5‑6        |
| GOD  | WT:B                | 2466–2600       | 1175 mV| 600 mV| (4‑4‑5) 5‑2‑6‑5‑6     | (6‑6‑7) 7‑2‑6‑5‑6        |
| S    | AA‑MGCL/MGCR        | 2300–2600       | 1175 mV| 640 mV| (4‑4‑5) 5‑5‑6‑7‑6     | (4‑4‑8) 6‑5‑7‑8‑6        |
| A    | WT:F                | 2400–2533       | 1175 mV| 600 mV| (4‑4‑2) 5‑4‑6‑3‑6     | (5‑5‑4) 5‑5‑6‑5‑6        |
| B    | AM‑MGCJ             | 2300–2466       | 1175 mV| 640 mV| (3‑2‑4) 2‑4‑4‑4‑6     | (4‑3‑8) 2‑5‑4‑4‑6        |
| B    | WT:E                | 2300–2466       | 1175 mV| 600 mV| (2‑2‑2) 2‑4‑4‑4‑6     | (3‑5‑3) 3‑5‑4‑5‑6        |
| C    | AB‑MGCL             | 2133–2500       | 1175 mV| 640 mV| (4‑4‑4) 4‑4‑5‑6‑6     | (4‑4‑8) 5‑5‑6‑8‑6        |
| D    | NME                 | 2133–2333       | 1175 mV| 640 mV| (2‑2‑1) 0‑1‑4‑3‑6     | (3‑3‑4) 0‑1‑4‑4‑6        |

# RAM Tuning Notes

> ** Extra Headroom:** Try **1212.5 mV AFTER TESTING 1175 mV**, as it can also help with tighter timings.

> ** Testing Method:**
> 1. Start by setting **DVB = 4** using the common preset.
> 2. Test **ST (Super Tight) timings**.
> 3. If ST fails, relax timings one by one in this order: `t8 → t1 → t2 → t3 → t6 → t7 → t4 → t5`.
> 4. For pushing beyond ST, apply the same incremental approach.

> ** Performance:** ST timings provide enhanced performance over common timings.

> ** Stability Notes:**
> - Lower **T5** or **T6** if you encounter issues.
> - RAM contributes the most to overall performance — prioritize finding your maximum frequency first.
> - Rarely, some modules may fail even with common timings. If so, lower timings until stable.

# SOC 

- **SoC Voltage Shift:**

- 1-10 (you can always use 10 because it won't use more power, and helps stabilize higher ram frequencies)


## GPU Settings

- **Undervolt Mode:** 2

- **Vmin:** 480-620mV

- **Vmin RAM OC:** AUTO

- **Vmax:** 800 mV

- **Voltage Offset:** 5–15
  - Test with 5, 10, or 15 when using UV2.
  - Some GPUs may require **0** for stability.

# Clock Settings(Safe)

### Mariko Max Safe on Battery [HAC-001(-01), HEG-001]
*Switch units available from August 2019 and beyond, includes OLED & requires modchip*
- **CPU:** 1963 MHz
- **GPU:** 998 MHz
- **RAM:** 2133 MHz – 2500+ MHz (use whatever is stable; 2400 MHz recommended for best battery life-to-performance ratio)
 !!! warning ** Note:** Drawing over 8.6W on battery will cause battery issues. Please avoid doing that for extended periods!

### Switch Lite Max Safe Clocks on Battery [HDH-001]
- **CPU:** 1785 MHz
- **GPU:** 921 MHz
- **RAM:** 2133 MHz – 2500+ MHz (use whatever is stable; 2400 MHz recommended for best battery life-to-performance ratio)
 !!! warning  ** Note:** Drawing over 6.5W on battery will cause battery issues. Please avoid doing that for extended periods!

!!! note Switch Lite limits are lower due to the 12W board power limit, but counts as Mariko for all other purposes.

### Mariko Max Clocks Docked and Plugged [HAC-001(-01), HEG-001]
*Switch units available from

 August 2019 and beyond, includes OLED & requires modchip*
- **CPU:** 
  - 2397 MHz: Safe to use.
  - 2500 MHz: May exceed **PMIC limit**, use carefully.
  - 2600 MHz: Exceeds pmic limit on most switches unless the voltage is kept low, around **1070 mV**.
  - 2700 MHz: Do not use
> Determining truly safe voltages is difficult; we are only working with estimates.
> However, no damage has been reported from these recommendations.
- **GPU:**
  - Sched **off**: 1228 MHz (safe with 1228 MHz voltage < 800 mV, otherwise use 1152 MHz)
  -  Sched **on**: 1267 MHz (safe with 1228 MHz voltage < 800 mV)
  - 1228 MHz sched **off** outperforms 1267 MHz sched **on**, so it's recommended.
 - **RAM:**
   - 2133 MHz-3000 MHz+ (whatever is stable)

### Switch Lite Max Clocks Plugged [HDH-001]
- **CPU:**
  - 2397 MHz: Safe to use.
  - 2500 MHz: May exceed **PMIC limit**, use carefully.
  - 2600 MHz: Exceeds pmic limit on most switches unless the voltage is kept low, around **1070 mV**.
  - 2700 MHz: Do not use 
    - When running at higher clock speeds, monitor power consumption to ensure it stays below the **12W** limit.
> Determining truly safe voltages is difficult; we are only working with estimates.
> However, no damage has been reported from these recommendations.
- **GPU:**
  - Sched **off**: 1228 MHz (safe with 1228 MHz voltage < 800 mV, otherwise use 1152 MHz)
  -  Sched **on**: 1267 MHz (safe with 1228 MHz voltage < 800 mV)
  - 1228 MHz sched **off** outperforms 1267 MHz sched **on**, so it's recommended.
- **RAM:**
  - 2133 MHz-3000 MHz+ (whatever is stable)

!!! note Switch Lite limits are lower due to the 12W board power limit, but counts as Mariko for all other purposes.

---

# Troubleshooting

**My Switch won't boot into emuNAND after I have installed Horizon OC:**

- Your atmosphere version is likely not up-to-date, update your atmosphere version.
- CPU UV level is too high, lower it or set it to 0.

**My configs are not being applied:**
- Ensure you reboot your console after changing certain settings in Horizon OC.

**I can't set my clocks above 1785/921/1600:**
- Your kip is not being loaded, check if it is located in `/atmosphere/kips`
- Your hekate_ipl.ini file is not set up correctly:
   - Validate that your boot entry contains `kip1=atmosphere/kips/hoc.kip`
   - It has to be below `pkg3=atmosphere/package3` (or fss0)

**Timings via the update timings button displays a error
- Ensure you have not changed latencies or max clocks
- Ensure the secmon patch is applied
  - Validate that your boot entry contains 
     `secmon=exosphere.bin`

# Need Help with Setup?

###Follow this [guide](https://rentry.co/howtoget60fps) for a step-by-step setup.