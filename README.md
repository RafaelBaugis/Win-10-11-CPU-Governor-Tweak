# Windows 10/11 CPU Governor & Core Parking Responsiveness Tweak

This registry tweak unlocks advanced power management settings within the Windows Power Options to optimize CPU Core Parking responsiveness. Instead of blindly disabling parking, this tweak fine-tunes thresholds and time triggers to make core state transitions instantaneous, ensuring peak hardware responsiveness for gaming and high-performance workloads.

## How It Works

Windows default power plans can be slow to transition CPU cores between active and parked states, causing micro-delays (latency spikes) when games suddenly demand heavy multi-threaded processing.

This tweak alters registry attributes (`"Attributes"=dword:00000000`) to expose hidden CPU parameters and optimizes them for real-time responsiveness:

* **Unlocks Advanced CPU Settings:** Reveals hidden options under the "Processor power management" tree in the classic Windows Power Options panel.
* **Instantaneous Core Transitions:** Modifies time triggers and busy thresholds (`ACSettingIndex` and `DCSettingIndex` parameters) to drastically reduce the latency required for a core to respond to changing system workloads.
* **Optimized SMT/Logical Thread Distribution:** Adjusts unpark policies to ensure logical threads and physical cores cooperate dynamically with minimal scheduling latency.

## Benefits for Gaming

* **Reduced Core Wake-up Latency:** Cores adapt to sudden in-game physics calculations or asset streaming immediately, minimizing micro-stuttering.
* **Balanced Efficiency and Performance:** Keeps Core Parking functional for energy management while eliminating the performance penalties associated with sluggish OS-level scheduling.
* **Improved Frame-Time Consistency:** Stabilizes the 1% Low FPS metric by removing software-induced thread bottlenecks.

## How to Apply

1. Download the `cpucoreparking.reg` file.
2. Double-click the file to merge it into your Windows Registry (Administrator rights required).
3. Restart your computer to initialize the new hardware policies.
4. Go to `Control Panel` -> `Power Options` -> `Change advanced power settings` -> `Processor power management` to visually inspect the unlocked parameters.
