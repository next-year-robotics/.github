<p align="center">
  <img src="https://raw.githubusercontent.com/next-year-robotics/.github/main/profile/assets/nyr-header.svg" width="100%" alt="Next Year Robotics. 내년엔 진짜 됩니다. Still one year away.">
</p>

**Will robotics be solved next year?**

**Yeah, next year.** We’ve heard that every year since 2016. Ask us again in a year.

| Year | What happened | Robotics solved? |
| --- | --- | --- |
| 2016 | AlphaGo beats Lee Sedol | Next year |
| 2017 | The Transformer paper, "Attention Is All You Need" | Next year |
| 2018 | OpenAI's Dactyl hand learns dexterity entirely in simulation | Next year |
| 2019 | Dactyl solves a Rubik's Cube with one hand | Next year |
| 2020 | GPT-3 | Next year |
| 2021 | Boston Dynamics' Atlas runs a parkour course | Next year |
| 2022 | ChatGPT. SayCan and RT-1 bring language and transformers to robots | Next year |
| 2023 | ALOHA and ACT, Diffusion Policy, and RT-2, the first VLA | Next year |
| 2024 | Mobile ALOHA, OpenVLA, π0 | Next year |
| 2025 | Gemini Robotics, GR00T N1, Helix, π0.5 | Next year |
| 2026 | VLA, VLM, WLA. Our pick for 2026 was GPT-6 Astra, a general-purpose LLM. It was already issuing motion commands to a mobile robot. Looks like LLMs are eating robotics, too.<br>And we started building Maknae. | **Next year. For real this time.** |

This organization is named after that year. We build open robots end to end: frame CAD, boards and firmware, ROS 2, and the apps people use around the robot.

## Now building

<a href="https://github.com/next-year-robotics/mobile-robot">
  <img src="https://raw.githubusercontent.com/next-year-robotics/.github/main/profile/assets/maknae-card.svg" width="100%" alt="Maknae, a small mobile robot for errands, walks and SOS">
</a>

**Maknae** (Mobile Assistant for Kin's Needs And Errands) is a small mobile robot for older adults who have trouble getting around. It brings things like a water bottle or glasses at home, walks along with the person outside, and lets family know when something goes wrong.

[Build story (English)](https://next-year-robotics.github.io/maknae/en/) · [막내 제작기](https://next-year-robotics.github.io/maknae/) · [슬라이드](https://next-year-robotics.github.io/maknae/slides/)

| Repository | What it is |
| --- | --- |
| [mobile-robot](https://github.com/next-year-robotics/mobile-robot) | The robot: frame CAD, base interface board, STM32 firmware, and ROS 2 packages on the Raspberry Pi 5 |
| [senior-care-android](https://github.com/next-year-robotics/senior-care-android) | Android app that talks to the robot: pick a destination, start and stop a trip, answer SOS with the phone's location |
| [senior-care-dashboard](https://github.com/next-year-robotics/senior-care-dashboard) | Caregiver web dashboard for robot status, care events and SOS, with push notifications ([open](https://senior-care-dashboard.vercel.app)) |
| [mobile-robot-booth](https://github.com/next-year-robotics/mobile-robot-booth) | Exhibition booth dashboard: live camera, ArUco markers, digital twin, system status and a talking avatar |
