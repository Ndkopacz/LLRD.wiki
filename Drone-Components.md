# Objectives and Considerations

## Goals
* 250mm drone frame (5" propellers) (Need to look into feasibility of this will all component sizes)
* Flight time of at least 10 minutes (enough to do a task and return to charge)

## Potential configuration changes
* Move to a 300mm drone with 6" propellers to fit compute board (still may not be big enough for battery size)

## Questions to be answered
* What use case does lower C rated batteries have? Is it simply less expensive or is there a tradeoff that we can achieve by decreasing our C rating?
* Can our payload form factor fit in a 250mm Drone? How about 300mm?
* How light can our drone body be? (After sprint 2 we may need to redesign size)
* What kind of KV should we be aiming for? We aren't racing, we are barely hovering. Camera drones are around 1200KV while Racing drones are 2500KV. Maybe shoot for 1300-1600 to balance extra payload weight?
* Potentially better hover with Bi-Prop - More efficient so longer flight times (however less responsive for maneuvers or windy applications) (probably use 6x3x2)

## General Considerations

**3D printed body:** Carbon fiber bodies are extremely light (somewhere between 150g-250g). Clearly, a 3d printed body will be much heavier than this. To account for the difference, we will assume that the 3d printed drone frame is 600g and do all calculations with that number in mind.

**Additional Components:** There are other components as well that we are not accounting for (things such as wires, connectors, capacitors, etc.). For these we will add an additional 50g to the drone as a safety number.

**All component power draw:** Hover time is calculated with only the motor draw, not the compute board

**Flight Controller** May need to be changed from a Pixhawk to ??? (<-- can't remember what Adam and Dan said)

**Payload:** The payload on this drone only weights 150g, however, due to the body being 3d printed the drone will need to have additional payload weight available for body design. Noting that a 300mm drone usually can carry a payload of 600 grams, it may be best to aim for this form factor.

# Builds
## Build 1 - Learning the Basics
### Table
| Type | Component | Characteristics | Number Needed | Weight | Total Price |
|------------|------|----------------|---------------|----------|-----------|
| [Motor ](https://www.getfpv.com/t-motor-f40-pro-v-motor-1950kv-2150kv.html?vid=17095&utm_source=google&utm_medium=cpc&utm_campaign=DM+-+NB+-+PMax+-+Shop+-+No-index+-+SM+-+ALL+%7C+Full+Funnel&utm_content=pmax_x&utm_keyword=&utm_matchtype=&campaign_id=20799936859&network=x&device=c&gc_id=20799936859&gad_source=1&gclid=Cj0KCQjw0_WyBhDMARIsAL1Vz8uDcsFsOdYCUZE3_dmBCra-Nn05dTaDAfjD9qKDz-wstIhXci_7o5EaAhIlEALw_wcB)| T-motor F40 Pro V | 2150 KV | 4 | 35g x 4 | $108 |
| [Prop ](https://www.racedayquads.com/collections/5-props/products/gemfan-hurricane-51433-durable-tri-blade-5-prop-4-pack-choose-your-color?variant=31387240988785)|   | 5x3.5x3 | 3 (sets of 4) | 0 | $9.48 |
| [ESC ](https://shop.tmotor.com/products/fpv-drones-esc-f55a-proii-6s-4in1)| TMOTOR F55A Pro II | 55A per motor | 1 | 17g | $94 |
| [Battery ](https://www.getfpv.com/tattu-r-line-version-4-0-1300mah-4s-130c-lipo-battery-xt60.html?utm_source=google&utm_medium=cpc&utm_campaign=DM+-+NB+-+PMax+-+Shop+-+No-index+-+SM+-+ALL+%7C+Full+Funnel&utm_content=pmax_x&utm_keyword=&utm_matchtype=&campaign_id=20799936859&network=x&device=c&gc_id=20799936859&gad_source=1&gclid=Cj0KCQjw0_WyBhDMARIsAL1Vz8sdecQG1O_kj1K12PLhWl90eK3XdZepIkWoytlapM3n5neg1yqSKd8aAlk1EALw_wcB)|   | 4s x 1300mah | 4 | 150g | $124 |  
| [Flight controller](https://www.getfpv.com/holybro-pixhawk-6c-mini-fc-module.html?utm_source=google&utm_medium=cpc&utm_campaign=DM+-+NB+-+PMax+-+Shop+-+No-index+-+SM+-+ALL+%7C+Full+Funnel&utm_content=pmax_x&utm_keyword=&utm_matchtype=&campaign_id=20799936859&network=x&device=c&gc_id=20799936859&gad_source=1&gclid=Cj0KCQjw0_WyBhDMARIsAL1Vz8slXMVSDxG_ZEAUCbVA476kilff_sdkQDCXRCbADfdZWXOCqfFm_YIaApYeEALw_wcB) | Pixhawk mini 4 |  | 1  | 15g | $220 |
| [Compute Board ](https://www.amazon.com/seeed-studio-reComputer-J4012-Edge-Pre-Installed/dp/B0C88V4CB7/ref=sr_1_1?crid=16UODBEJBEN82&dib=eyJ2IjoiMSJ9.gKzvJIC7-V-u1guxuRbbk-4y7_QvvK_gkWaSPF6n_EzGjHj071QN20LucGBJIEps.hY3lYQQBDpOsxp1eK-cPqg0M8xZEhu-TJo4Ls1pCgnc&dib_tag=se&keywords=seeed%2Borin%2Bnx%2B16gb&qid=1717459631&s=electronics&sprefix=seeed%2Borin%2Bnx%2B16gb%2Celectronics%2C93&sr=1-1&th=1)| Orin NX  | 16Gb VRAM | 1 | 90g | $970 |
| [Carrier Board](https://www.seeedstudio.com/A603-Carrier-Board-for-Jetson-Orin-NX-Nano-p-5635.html) | [Seeed Studio A603](https://files.seeedstudio.com/products/NVIDIA/A603-Carrier-Board-for-Jetsson-Orin-NX-Nano-Datasheet.pdf)   |  | 1  | 60g | $170 |
| [Memory ](https://www.amazon.com/Silicon-Power-512GB-Gen3x4-SP512GBP34A60M28/dp/B07ZGJYLNL?th=1)|   | M.2 512gb | 1 | 0 | $40 |
| [RX ](https://www.amazon.com/GoolRC-Flysky-Receiver-Compatible-Transmitter/dp/B0972VG87Q/ref=asc_df_B0972VG87Q/?tag=hyprod-20&linkCode=df0&hvadid=693466029080&hvpos=&hvnetw=g&hvrand=8198156538783521241&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9028718&hvtargid=pla-1967438403763&psc=1&mcid=0df0a8383f613147845b04bbef224f50&gad_source=1)| FS-X6b |   | 1 | 5g | $17 |
| [Camera](https://www.amazon.com/Raspberry-Pi-Camera-Module-Megapixel/dp/B01ER2SKFS/ref=asc_df_B01ER2SKFS/?tag=hyprod-20&linkCode=df0&hvadid=693442483832&hvpos=&hvnetw=g&hvrand=7382001245067723746&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9028718&hvtargid=pla-406302832745&mcid=1c0db9ab216a37e28ac534e388ccd216&gad_source=1&th=1)| Pi cam | CSI-2 | 1 | 3g | $15
| [Drone Frame](https://www.amazon.com/Usmile-Carbon-Quadcopter-miniquad-Racing/dp/B00XNKQ8I2/ref=asc_df_B00XNKQ8I2/?tag=hyprod-20&linkCode=df0&hvadid=693442482467&hvpos=&hvnetw=g&hvrand=12736561824844415866&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9028718&hvtargid=pla-666698929634&psc=1&mcid=fd025fb4a48d30aca515ccdbacdd7a37&gad_source=1) |   |   | 1 | 263g | $20 | 

### Metrics
* Estimated Price: $1,788
* Total Weight: 743g (3d printed 1,130g)
* Thrust to Weight Ratio (TWR): 3.1
* Hover Flight time: 3.4 minutes


### Considerations
* The Pi Cam has no protective cover for the lens
* The Pi cam need 3.3V which the A603 will provide through the MIPI-CSI port
* The A603 requires a voltage from 9-20V while a 4S will provide 12.8V-16.8V and a 3S would provide 9.6V-12.6V. So either a 3S or 4S will work.
* Battery power will need to be split between the ECS and the Carrier Board

### Questions
* Can the RX be fed into the Compute board and then forwarded to the pixhawk (that way the compute board can override controls)? Or is there a way to connect the RX to the pixhawk, send that data to the compute board, then send it back to the pixhawk for override?
* The specific thrust is calculated at 3.44 which is relatively low. How can this be improved? (note the hover rpm is 16,000 so maybe a different KV motor?)
* Hover flight time is HORIBLE at 3.4 minutes. We can improve this by decreasing weight (doesn't have much of an effect), increasing battery capacity (only has marginal effect), what else?
* What use does a lower C rating have (better efficiency, cost, etc.)? If We were to use a [3000mah 4s](https://www.amazon.com/HRB-3000Mah-Battery-Airplane-Traxxas/dp/B06XKNM73N/ref=asc_df_B06XKNM73N/?tag=hyprod-20&linkCode=df0&hvadid=693442482467&hvpos=&hvnetw=g&hvrand=18043911305226294180&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9028718&hvtargid=pla-569131669334&psc=1&mcid=ae8082e8869f3e7eae7878459643b8a6&gad_source=1) we would get 6.6 minutes of hover, which is still horrible!
* Does everything connect together with the right protocols?
* Can everything get power from something?


## Build 2
### Considerations
* Move to a 300mm frame to fit all components
* Change props to 6" to fit frame, pitch of 3-4 for higher efficiency (low lift), and bi-prop for higher efficiency
* Motor KV1300-KV1500 should fit the size and use case better
* Use 4S battery with mAh that shoots for 10 minutes, C rating should be safe, but doesn't need to be extremely high
* MAVLink commands will probably be what we use to communicate from the Compute board to the FCU (can send position commands, velocity commands, or motor speed commands which depends on the **abilities of the FCU**). Therefor, the FCU must be capable of MAVLink (Betaflight does not support it).
* Assume 3d printed drone body is 600g (hopefully our design can be much better than this)
* Hover duration is calculated with purely motor draw, not compute board draw
* All components should be getting power from somewhere (camera -> compute board, ESC -> battery, FCU -> ESC, RX -> FCU, ?missing any?)
* Switch to the Jetson Nano for development during first year. When we outgrow our compute we can move to the Orin NX
* Look for a ESC that is smaller (around the 30mmx30mm range). An MRO is 20x30 but is very expensive.


### Questions
* How is positioning and control data sent from the FCU to the compute board?
   * MAVLink commands: position, velocity, or motor speed
* Which remote/receiver should we use? We currently have a flysky remote, but the receiver may not be small enough. Should look into other remotes and [receivers](https://www.google.com/search?q=happymodel+2.4ghz+ep1&rlz=1C1RXQR_enUS975US975&oq=happymodel+2.4ghz+ep1&gs_lcrp=EgZjaHJvbWUyCQgAEEUYORiABDIMCAEQABgUGIcCGIAEMg0IAhAAGIYDGIAEGIoFMg0IAxAAGIYDGIAEGIoFMgoIBBAAGIAEGKIEMgoIBRAAGIAEGKIEMgoIBhAAGIAEGKIEMgoIBxAAGIAEGKIEMgoICBAAGIAEGKIE0gEINDkzNGowajeoAgCwAgA&sourceid=chrome&ie=UTF-8)
* Does the carrier board need a voltage regulator or does it have one on board?


### Table
| Type | Component | Characteristics | Number Needed | Weight | Total Price | Status |
|------------|------|----------------|---------------|----------|-----------|---------|
| [Motor ](https://www.getfpv.com/t-motor-f2203-5-1500kv-2850kv-3550kv-motor.html?vid=12186&utm_source=google&utm_medium=cpc&utm_campaign=DM+-+NB+-+PMax+-+Shop+-+No-index+-+SM+-+ALL+%7C+Full+Funnel&utm_content=pmax_x&utm_keyword=&utm_matchtype=&campaign_id=20799936859&network=x&device=c&gc_id=20799936859&gad_source=1&gclid=Cj0KCQjwpZWzBhC0ARIsACvjWROGrroJH-qtarSyTFUoKFYqF9PuZ-EfjpnqCuDmoos4bZ5s2aXYs0IaAnHpEALw_wcB)| T-motor F2203.5  | 1500 KV | 4 | 18g x 4 | $80 | Yellow |
| [Prop](https://dronesvision.net/product/hqprop-6x3-5-black-direct-drive-propellers-glass-fiber-reinforced-2pcs-cw-ccw/) | HQProp | 6x3.5x2 | 6 (sets of 2) | 0 | $12 | Green |
| [ESC](https://www.speedybee.com/speedybee-f405-v4-bls-55a-30x30-fc-esc-stack/)| SpeedyBee F405 | 55A per motor | 1 | 11g | $94 | Yellow |
| [Battery](https://www.getfpv.com/tattu-r-line-version-4-0-1300mah-4s-130c-lipo-battery-xt60.html?utm_source=google&utm_medium=cpc&utm_campaign=DM+-+NB+-+PMax+-+Shop+-+No-index+-+SM+-+ALL+%7C+Full+Funnel&utm_content=pmax_x&utm_keyword=&utm_matchtype=&campaign_id=20799936859&network=x&device=c&gc_id=20799936859&gad_source=1&gclid=Cj0KCQjw0_WyBhDMARIsAL1Vz8sdecQG1O_kj1K12PLhWl90eK3XdZepIkWoytlapM3n5neg1yqSKd8aAlk1EALw_wcB)| Tattu R-Line  | 4s x 1300mah | 4 | 150g | $124 | Yellow | 
| [Flight controller](https://www.getfpv.com/holybro-pixhawk-6c-mini-fc-module.html?utm_source=google&utm_medium=cpc&utm_campaign=DM+-+NB+-+PMax+-+Shop+-+No-index+-+SM+-+ALL+%7C+Full+Funnel&utm_content=pmax_x&utm_keyword=&utm_matchtype=&campaign_id=20799936859&network=x&device=c&gc_id=20799936859&gad_source=1&gclid=Cj0KCQjw0_WyBhDMARIsAL1Vz8slXMVSDxG_ZEAUCbVA476kilff_sdkQDCXRCbADfdZWXOCqfFm_YIaApYeEALw_wcB) | Pixhawk mini 4 | 54 x 39 x 16mm | 1 | 40g | $220 | Green |
| [Carrier Board](https://www.seeedstudio.com/A603-Carrier-Board-for-Jetson-Orin-NX-Nano-p-5635.html) | [Seeed Studio A603](https://files.seeedstudio.com/products/NVIDIA/A603-Carrier-Board-for-Jetsson-Orin-NX-Nano-Datasheet.pdf)   |  | 1  | 60g | $170 | Green |
| [RX](https://www.amazon.com/GoolRC-Flysky-Receiver-Compatible-Transmitter/dp/B0972VG87Q/ref=asc_df_B0972VG87Q/?tag=hyprod-20&linkCode=df0&hvadid=693466029080&hvpos=&hvnetw=g&hvrand=8198156538783521241&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9028718&hvtargid=pla-1967438403763&psc=1&mcid=0df0a8383f613147845b04bbef224f50&gad_source=1)| FS-X6b |   | 1 | 5g | $17 | Green |
| [Camera](https://www.amazon.com/Raspberry-Pi-Camera-Module-Megapixel/dp/B01ER2SKFS/ref=asc_df_B01ER2SKFS/?tag=hyprod-20&linkCode=df0&hvadid=693442483832&hvpos=&hvnetw=g&hvrand=7382001245067723746&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9028718&hvtargid=pla-406302832745&mcid=1c0db9ab216a37e28ac534e388ccd216&gad_source=1&th=1)| Pi cam | CSI-2 | 1 | 3g | $15 | Green |
| [Drone Frame](https://www.amazon.com/FPVDrone-Racing-Carbon-Quadcopter-Freestyle/dp/B086X2JZD6/ref=sr_1_2?dib=eyJ2IjoiMSJ9.68WDYepI7mBmQO4UU4YjR-4DIEn4WMYWa35xbKN7hJmLwveP0ZEzsmOkEDMSNA6f6tp-5Q_x249gyCDWoMHVtLzJoGfsVCoWe-VTg53_D2OXNq44mNKvlkvWEiGaT8arSCbB-M86xijoxIspFHF1y69r7CYNcJB4l8Kolamj1E9kjHcsP5qNf6N44n_rWcPqaPi9GwKYYlkj6BOJZOcfxHqYS0TAxPYXuuhFHdMZ3JquuV2ENjMGwDW-Tq9HwdOMNHqet4MxSvnWbS13dJYOUJWR1qF8--3mVWpD4jugpvQ.t4ZIDIgQPXnmiyq8w9Z_3IPcKOuIgPJaR8IiU1j6jWs&dib_tag=se&keywords=6%22+drone+frame&qid=1717959657&sr=8-2) | Unknown Brand | 6" arms  | 1 | 200g | $36 | Green |
| [Compute Board](https://www.amazon.com/onboard-Robotics-Machine-Learning-Version/dp/B0B8DMPWJL/ref=sr_1_3?crid=20QVFBVBC3RPQ&dib=eyJ2IjoiMSJ9.2w1QXGUoOg3Pp9uH7gn3aXq6K2EXfXQthQL31bAe9_VsQ_wzXqpp29Jpf10rZZHt8XVjt0QQTbDOQ1MLN8pyKsqQI3zizuMj4_OBulrrigSznQPt_aD3sadO0DgAB0xMHKf7G3h8Xn8pniBlvyfze4cGDxjw-DQD9t9hfCeTXA1OsqL0WoJ7yXMlrCpuEqbEcLvIstZVro7MCGhlCCP24QvC34UVSXX2Kex9_z594qwS4l5BFjliM6NQaNAVCGCjpApKGQPTtS3Q6oI7snWNg4_qyLxqJJO3paHdnVQ2M54.o31uCSKHkwUJFA9Q9kX4AJ0Uw_EMoQzd4AEfX-IgtQs&dib_tag=se&keywords=jetson+nano&qid=1717955001&s=electronics&sprefix=jetson+nano%2Celectronics%2C130&sr=1-3)| Jetson Nano  | 4GB ram | 1 | 90g | $250 | Yellow |

### Stats
<img src="https://github.com/Ndkopacz/LaunchLandRechargeDrone/blob/main/images/droneBuilds/Drone_Build_2_Stats.png"/><br>
* Frame weight 200, Battery 1300mAh - 7.7 minutes of flight time
* Frame weight 500, Battery 1300mAh - 4.1 minutes of flight time
* Frame weight 200, Battery 1800mAh - 10.6 minutes of flight time
* Frame weight 500, Battery 1800mAh - 5.7 minutes of flight time
