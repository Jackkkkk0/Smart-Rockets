![Smart Rockets 0.80 Public Beta cover art](Cover.png)

# Smart Rockets

**0.80.0 · Public Beta · Windows PC**　[简体中文](README.zh-CN.md) · [Flight tests](#flight-tests) · [Report a problem](Bug-report.md)

Fly a multistage rocket into orbit, meet a station, or land beside a lunar beacon in **Spaceflight Simulator**. Choose automatic docking or take control for the last 200 metres.

> [**Download 0.80 Public Beta**](https://github.com/Jackkkkk0/Smart-Rockets/releases/tag/v0.80.0) · Choose one player ZIP under Assets. The cover is an illustration. The flight images below are in-game captures.

**60 seconds of gameplay** · 0:00 Launch and staging · 0:18 Docking · 0:36 Targeted lunar landing

https://github.com/user-attachments/assets/a48fdc6f-9d4e-44b9-b4e6-031ac94741ca

**Two editions** · Choose DLL-only for stock legs or the full ZIP for Smart Landing Legs. Both use the same autopilot. Keep the pack for saves that depend on it. The second path below applies only to the full edition.

[Support development on Ko-fi](https://ko-fi.com/jack708084) · Smart Rockets is free. Contributions are optional.

## First flight

1. Back up your saves and blueprints. Use a test world. The declared minimum SFS version is **1.6.00.16**. Install [UITools 1.1.6](https://github.com/cucumber-sp/UITools/releases) separately.
2. With SFS closed, merge the player ZIP’s **Mods** folder into the game directory. Keep the original paths below for compatibility. Replace any previous copies in place.
3. Put an **Auto Probe** or **Auto Capsule** on the stage you intend to keep. Press **F8** in flight. Check the staging preview, enable **Record Log**, then press **START**.
4. **STOP** cancels guidance. **F8** only hides or shows the panel. A burning solid motor cannot be shut down.

```text
Mods/AutoDock/AutoDock.dll
Mods/Custom_Assets/Parts/AutoDockLegs.pack
```

| Flight mode | What to check |
|---|---|
| AutoLaunch | Choose direction and altitude. Launch TWR must exceed 1.10. Check that both boosters burn out together. |
| Orbit change | Enter the final altitude in km. Check both apsides after insertion. |
| AutoDock | Select the target and check RCS and available ports. Enable manual takeover for a handoff near 200 m. |
| AutoLanding | Airless worlds only. Select a stationary landed craft or clear the site for free descent. Max error is a distance limit. |

**Check the retained stage.** Automatic separation can discard a stage with fuel remaining. Keep control, engines, fuel and legs together. Avoid steep terrain and occupied pads.

## Flight tests

| 50 km rendezvous | Manual takeover |
|---|---|
| ![Two craft joined in Earth orbit](Long-037.png) | ![Control returned near 200 metres](Manual2-019.png) |
| Two 21-part craft joined into one 42-part vehicle. | Guidance handed back control at 198.6 m and 0.71 m/s. |

These were separate Hard-mode runs. A 0.76 test world also retained all 42 parts after saving and reloading. Other builds and saves may behave differently.

## Known limits and feedback

Realistic braking can trigger turn warnings and repeated burns. Some tests logged a particle-system exception during scene teardown. Sustained manual steering after handoff still needs verification.

Use [Issues](https://github.com/Jackkkkk0/Smart-Rockets/issues) with the [report template](Bug-report.md). **Ctrl+Shift+C** copies the diagnostics folder path. Review the matching TXT and CSV for personal details before sharing.

---

Developed by **Jack** with assistance from **ChatGPT**. Independent community mod.
