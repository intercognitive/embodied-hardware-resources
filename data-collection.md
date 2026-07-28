# Data Collection Equipment

Cameras, sensors, teleoperation rigs, and recording hardware for embodied AI data collection. Focused on equipment you can actually buy — with prices and sourcing for both Western and Chinese markets.

> **Why the dual pricing?** Many products have a domestic Chinese price (CNY) and an export/"Laowai" price (USD). Where we know both, we publish both. If you can source through a Chinese partner, you'll often pay less.

## Depth & Stereo Cameras

| Product | Type | Manufacturer | Buy Link | Price (CNY) | Price (USD) | Ships To | Use Case |
|---|---|---|---|---|---|---|---|
| RealSense D435 | Active IR Stereo | Intel | [amazon.com](https://www.amazon.com) | — | TBD | Global | Standard RGBD; indoor |
| RealSense D455 | Active IR Stereo | Intel | [amazon.com](https://www.amazon.com) | — | TBD | Global | Longer range than D435 |
| ZED 2i | Stereo Camera | Stereolabs | [stereolabs.com](https://www.stereolabs.com) | — | TBD | Global | Outdoor capable; built-in IMU |
| ZED X | Stereo Camera | Stereolabs | [stereolabs.com](https://www.stereolabs.com) | — | TBD | Global | Mini form factor; IMU |
| OAK-D Pro | Stereo + AI | Luxonis | [luxonis.com](https://www.luxonis.com) | — | TBD | Global | On-camera AI; IR laser dot projector |
| OAK-D Lite | Stereo + AI | Luxonis | [luxonis.com](https://www.luxonis.com) | — | TBD | Global | Budget OAK-D |
| Femto Bolt | ToF Depth | Orbbec | [orbbec.com](https://www.orbbec.com) | — | TBD | Global | Azure Kinect compatible |
| Gemini 2 | Structured Light | Orbbec | [orbbec.com](https://www.orbbec.com) | — | TBD | Global | Wide FoV |

## LiDAR

| Product | Type | Manufacturer | Buy Link | Price (CNY) | Price (USD) | Ships To | Use Case |
|---|---|---|---|---|---|---|---|
| Mid-360 | 360° LiDAR | Livox | [livoxtech.com](https://www.livoxtech.com) | ¥3,999 | ~$560 | Global | Popular for mobile robots; non-repetitive scan |
| HAP | Automotive LiDAR | Livox | [livoxtech.com](https://www.livoxtech.com) | — | Contact sales | Global | Long range; automotive grade |
| RSLiDAR-M1 | Solid State | RoboSense | [robosense.ai](https://www.robosense.ai) | — | Contact sales | CN / select | MEMS-based |

## Teleoperation Rigs

| Product | Type | Manufacturer | Buy Link | Price (CNY) | Price (USD) | Ships To | Use Case |
|---|---|---|---|---|---|---|---|
| Auki Teleop Kit | Bilateral teleop | Auki Labs | Contact Auki | — | Contact sales | Select regions | Full teleop for semi-humanoids |
| ALBERT | Bilateral teleop | TBD | TBD | TBD | TBD | TBD | Widely referenced in research |
| Custom rig | DIY | Various | — | Varies | Varies | — | Many labs build their own; see notes below |

## Motion Capture

| Product | Type | Manufacturer | Buy Link | Price (CNY) | Price (USD) | Ships To | Use Case |
|---|---|---|---|---|---|---|---|
| OptiTrack | Optical MoCap | OptiTrack | [optitrack.com](https://www.optitrack.com) | — | $5,000+ | Global | Research standard; expensive |
| Noitom PN | IMU MoCap | Noitom (Nuo Yi Teng) | [noitom.com](https://www.noitom.com) | TBD | TBD | Global | IMU-based; no cameras needed |
| Qualisys | Optical MoCap | Qualisys | [qualisys.com](https://www.qualisys.com) | — | $10,000+ | Global | High-end research |

## Recording & Compute

| Product | Type | Manufacturer | Buy Link | Price (CNY) | Price (USD) | Ships To | Use Case |
|---|---|---|---|---|---|---|---|
| Jetson Orin AGX | Edge Compute | NVIDIA | [nvidia.com](https://www.nvidia.com) | — | ~$2,000 | Global | On-robot compute for data pipelines |
| Jetson Orin NX | Edge Compute | NVIDIA | [nvidia.com](https://www.nvidia.com) | — | ~$500 | Global | Smaller form factor |
| Mac Mini M4 | Desktop Compute | Apple | [apple.com](https://www.apple.com) | — | ~$600 | Global | Popular for offline data processing |
| Custom SSD RAID | Storage | Various | — | Varies | Varies | — | Multi-cam recording needs fast storage |

## Chinese Market — Hard to Find Internationally

Products primarily sold on Taobao, JD, RedNote, or through direct manufacturer contact. English-language info is sparse.

| Product | Type | Manufacturer | Where to Find | Approx Price (CNY) | Notes |
|---|---|---|---|---|---|
| UMI Gripper (3-Finger) | Gripper | UMI | RedNote, Taobao | TBD | Nils found this on RedNote — no English listing exists |
| Various teleop gloves | Haptic Gloves | Multiple Shenzhen vendors | Taobao | ¥500–3,000 | Quality varies widely; test before committing |
| Custom sensor mounts | Mounting Hardware | Multiple vendors | Taobao, JD | ¥50–500 | Much cheaper than Western equivalents |

## Adding to This List

1. Fork this repo
2. Add a row to the relevant table above
3. Include as many fields as you can — `TBD` is fine for unknowns
4. If you know both CNY and USD pricing, include both. If you only know one, that's still useful.
5. Open a PR

**Price notes:** Prices change. Always verify before purchasing. If you spot a stale price, send a PR with the correction.
