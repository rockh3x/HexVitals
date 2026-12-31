# Hex Vitals

A small Windows app that shows how hot and how busy each part of your laptop is, which part is the hotspot right now, and which apps are behind it.

## Download

**[Get the latest version](../../releases/latest)**

- `HexVitals.exe` is the app, a single file of less than 100 KB. Open it; there is nothing to install.
- `setup.cmd` is optional. It lets the app open without the [administrator prompt](#the-administrator-prompt).

Windows may warn you the first time, because the app isn't code-signed. Choose **More info**, then **Run anyway**.

The app saves nothing and sends nothing. To remove it, delete the file.

## What it shows

- **Hotspot:** the hottest reading and where it is. Its cell has a white outline and a glow. The marker moves when another part is at least 2 degrees hotter.
- **Cells:** each cell shows its part's hottest sensor, from dark purple (30 °C) to yellow (100 °C). Gray cells have no temperature sensor to show.
- **Usage:** CPU, NVIDIA GPU, GPU memory, Intel GPU, memory, SSD activity, SSD space, fans and battery.
- **Temperature:** every sensor now, over the last 5 minutes, and the highest since you opened the app.
- **Apps:** which apps use the PC, why, and for how long. More about this below.
- **Taskbar icon:** the hotspot's temperature in its color, updated every few seconds, also while the window is minimized.
- **Mini view:** only the cells, in a small window that stays above other windows. **Full view** brings the rest back.

The loads and the CPU and NVIDIA GPU temperatures are read ten times a second. A jump in load and any rise in temperature show at once. Smaller changes in load are averaged over half a second, and a falling temperature takes up to two seconds, so that you can read the numbers. The other sensors are read every second and the SSD temperature every two. While minimized, the app reads once a second.

## Which app is using the PC, and why

The right part of the window lists the apps that use the most, the biggest first, with their share of the CPU, the GPU (the busier of the two), the memory and the SSD activity. The numbers are averages over the last two seconds. "Python (18)" means that Python runs as 18 processes. Apps that use less than 1% of everything are added up in "Everything else".

The second line of each app says:

- **What it is doing:** the title of its window, the script it runs ("runs train.py, started by a script runner"), or its job in Windows ("checks files for viruses").
- **Open or background:** "open" means it has a window on your screen. "Background" means it works without one. The time says how long it has been running.
- **Time left:** only a program itself knows when it will be finished. When its window title shows a percentage, as Windows does while copying files, the app works out the rest from the speed so far and shows "about 4 min left".

**Hide apps** closes this part of the window, and then nothing is read for it. On a small screen it starts closed, and **Show apps** opens it.

## The administrator prompt

Windows shares the CPU, chipset, board and fan sensors only with administrators, so the app asks for permission when it starts. If you choose No, it still opens and shows everything else.

To open it without this question, put `setup.cmd` in the same folder as `HexVitals.exe` and run it once. It puts a copy in `C:\Program Files\Hex Vitals`, where only administrators can change it, adds it to the Start menu, and lets Windows Task Scheduler open it as administrator. After downloading a new version, run `setup.cmd` again.

To undo all of it, run `setup.cmd remove` in a terminal.

## Which PCs it works on

It is made for 64-bit Windows 11. So far it has only been tested on one PC, a Lenovo laptop with an Intel processor and an NVIDIA RTX 50 graphics chip. It may also run on Windows 10, but that is untested.

- The fan speeds and the temperatures of the CPU, chipset and board come from Lenovo and Intel firmware. On another brand of PC they may be missing.
- Graphics readings work for NVIDIA and Intel, not for AMD. The temperature of the GPU memory needs an RTX 50 card.
- On the Lenovo, the app also says how far the CPU or GPU is below the temperature at which the laptop slows it down: 103 °C and 87 °C there.

## Good to know

- A short animation plays when the app opens. A click or a key skips it, and it does not play when Windows' animation effects are off (Settings > Accessibility > Visual effects).
- When the NVIDIA GPU is asleep to save power, the app says so and does not wake it.
- Windows hides how much GPU its own Desktop Window Manager uses. With administrator rights, the app gives it what no other app accounts for. Without them, that share is in "Everything else".
- Windows does not say where the board sensors sit, so they are only numbered. A board sensor appears once the app is sure that it is not a copy of another reading, which can take a few minutes. The numbers can change each time you open the app.
- Not available without installing a hardware driver: the GPU's own hotspot (NVIDIA hides it on RTX 50 cards) and memory module temperatures.

Made by [rockh3x](https://github.com/rockh3x). Not affiliated with Lenovo, Intel or NVIDIA.
