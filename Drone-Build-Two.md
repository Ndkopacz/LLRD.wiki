### Considerations
* Move to a 300mm frame to fit all components
* Change props to 6" to fit frame, pitch of 3-4 for higher efficiency (low lift), and bi-prop for higher efficiency
* Motor KV1300-KV1500 should fit the size and use case better
* Use 4S battery with mAh that shoots for 10 minutes, C rating should be safe, but doesn't need to be extremely high
* MAVLink commands will probably be what we use to communicate from the Compute board to the FCU (can send position commands, velocity commands, or motor speed commands which depends on the **abilities of the FCU**). Therefor, the FCU must be capable of MAVLink (Betaflight does not support it).
* Assume 3d printed drone body is 500g (hopefully our design can be much better than this)
* Hover duration is calculated with purely motor draw, not compute board draw
* All components should be getting power from somewhere (camera -> compute board, ESC -> battery, FCU -> ESC, RX -> FCU, ?missing any?)
* Switch to the Jetson Nano for development during first year. When we outgrow our compute we can move to the Orin NX. Current play of April Tags will run on CPU so GPU powered compute board is not necessary.
* Look for a ESC that is smaller (around the 30mmx30mm range). An MRO is 20x30 but is very expensive.


### Questions
* How is positioning and control data sent from the FCU to the compute board?
   * MAVLink commands: position, velocity, or motor speed
* Which remote/receiver should we use? We currently have a flysky remote, but the receiver may not be small enough. Should look into other remotes and [receivers](https://www.google.com/search?q=happymodel+2.4ghz+ep1&rlz=1C1RXQR_enUS975US975&oq=happymodel+2.4ghz+ep1&gs_lcrp=EgZjaHJvbWUyCQgAEEUYORiABDIMCAEQABgUGIcCGIAEMg0IAhAAGIYDGIAEGIoFMg0IAxAAGIYDGIAEGIoFMgoIBBAAGIAEGKIEMgoIBRAAGIAEGKIEMgoIBhAAGIAEGKIEMgoIBxAAGIAEGKIEMgoICBAAGIAEGKIE0gEINDkzNGowajeoAgCwAgA&sourceid=chrome&ie=UTF-8)
   * In light of keeping costs low, we will begin with Flysky's remote and smallest receiver 
* Does the carrier board need a voltage regulator or does it have one on board?
   * It accepts a large range of power inputs (9-20V DC) so maybe?


### Table
| Type | Component | Characteristics | Number Needed | Weight | Total Price | Status |
|------------|------|----------------|---------------|----------|-----------|---------|
| [Motor ](https://www.getfpv.com/t-motor-f2203-5-1500kv-2850kv-3550kv-motor.html?vid=12186&utm_source=google&utm_medium=cpc&utm_campaign=DM+-+NB+-+PMax+-+Shop+-+No-index+-+SM+-+ALL+%7C+Full+Funnel&utm_content=pmax_x&utm_keyword=&utm_matchtype=&campaign_id=20799936859&network=x&device=c&gc_id=20799936859&gad_source=1&gclid=Cj0KCQjwpZWzBhC0ARIsACvjWROGrroJH-qtarSyTFUoKFYqF9PuZ-EfjpnqCuDmoos4bZ5s2aXYs0IaAnHpEALw_wcB)| T-motor F2203.5  | 1500 KV | 4 | 18g x 4 | $80 | Yellow |
| [Prop](https://dronesvision.net/product/hqprop-6x3-5-black-direct-drive-propellers-glass-fiber-reinforced-2pcs-cw-ccw/) | HQProp | 6x3.5x2 | 6 (sets of 2) | 0 | $12 | Green |
| [ESC](https://www.speedybee.com/speedybee-f405-v4-bls-55a-30x30-fc-esc-stack/)| SpeedyBee F405 | 55A per motor | 1 | 11g | $94 | Yellow |
| [Battery](https://www.getfpv.com/tattu-r-line-version-4-0-1300mah-4s-130c-lipo-battery-xt60.html?utm_source=google&utm_medium=cpc&utm_campaign=DM+-+NB+-+PMax+-+Shop+-+No-index+-+SM+-+ALL+%7C+Full+Funnel&utm_content=pmax_x&utm_keyword=&utm_matchtype=&campaign_id=20799936859&network=x&device=c&gc_id=20799936859&gad_source=1&gclid=Cj0KCQjw0_WyBhDMARIsAL1Vz8sdecQG1O_kj1K12PLhWl90eK3XdZepIkWoytlapM3n5neg1yqSKd8aAlk1EALw_wcB)| Tattu R-Line  | 4s x 1300mah | 4 | 150g | $124 | Yellow | 
| [Flight controller](https://www.getfpv.com/holybro-pixhawk-6c-mini-fc-module.html?utm_source=google&utm_medium=cpc&utm_campaign=DM+-+NB+-+PMax+-+Shop+-+No-index+-+SM+-+ALL+%7C+Full+Funnel&utm_content=pmax_x&utm_keyword=&utm_matchtype=&campaign_id=20799936859&network=x&device=c&gc_id=20799936859&gad_source=1&gclid=Cj0KCQjw0_WyBhDMARIsAL1Vz8slXMVSDxG_ZEAUCbVA476kilff_sdkQDCXRCbADfdZWXOCqfFm_YIaApYeEALw_wcB) | Pixhawk mini 4 | 54 x 39 x 16mm | 1 | 40g | $220 | Green |
| [Carrier Board](https://www.seeedstudio.com/A603-Carrier-Board-for-Jetson-Orin-NX-Nano-p-5635.html) | [Seeed Studio A603](https://files.seeedstudio.com/products/NVIDIA/A603-Carrier-Board-for-Jetsson-Orin-NX-Nano-Datasheet.pdf)   | Compatible with NX and Jetson Nano? | 1  | 60g | $170 | Green |
| [RX](https://www.amazon.com/GoolRC-Flysky-Receiver-Compatible-Transmitter/dp/B0972VG87Q/ref=asc_df_B0972VG87Q/?tag=hyprod-20&linkCode=df0&hvadid=693466029080&hvpos=&hvnetw=g&hvrand=8198156538783521241&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9028718&hvtargid=pla-1967438403763&psc=1&mcid=0df0a8383f613147845b04bbef224f50&gad_source=1)| FS-X6b |   | 1 | 5g | $17 | Green |
| [Camera](https://www.amazon.com/Raspberry-Pi-Camera-Module-Megapixel/dp/B01ER2SKFS/ref=asc_df_B01ER2SKFS/?tag=hyprod-20&linkCode=df0&hvadid=693442483832&hvpos=&hvnetw=g&hvrand=7382001245067723746&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9028718&hvtargid=pla-406302832745&mcid=1c0db9ab216a37e28ac534e388ccd216&gad_source=1&th=1)| Pi cam | CSI-2 | 1 | 3g | $15 | Green |
| [Drone Frame](https://www.amazon.com/FPVDrone-Racing-Carbon-Quadcopter-Freestyle/dp/B086X2JZD6/ref=sr_1_2?dib=eyJ2IjoiMSJ9.68WDYepI7mBmQO4UU4YjR-4DIEn4WMYWa35xbKN7hJmLwveP0ZEzsmOkEDMSNA6f6tp-5Q_x249gyCDWoMHVtLzJoGfsVCoWe-VTg53_D2OXNq44mNKvlkvWEiGaT8arSCbB-M86xijoxIspFHF1y69r7CYNcJB4l8Kolamj1E9kjHcsP5qNf6N44n_rWcPqaPi9GwKYYlkj6BOJZOcfxHqYS0TAxPYXuuhFHdMZ3JquuV2ENjMGwDW-Tq9HwdOMNHqet4MxSvnWbS13dJYOUJWR1qF8--3mVWpD4jugpvQ.t4ZIDIgQPXnmiyq8w9Z_3IPcKOuIgPJaR8IiU1j6jWs&dib_tag=se&keywords=6%22+drone+frame&qid=1717959657&sr=8-2) | Unknown Brand | 6" arms  | 1 | 200g | $36 | Green |
| [Compute Board](https://www.amazon.com/onboard-Robotics-Machine-Learning-Version/dp/B0B8DMPWJL/ref=sr_1_3?crid=20QVFBVBC3RPQ&dib=eyJ2IjoiMSJ9.2w1QXGUoOg3Pp9uH7gn3aXq6K2EXfXQthQL31bAe9_VsQ_wzXqpp29Jpf10rZZHt8XVjt0QQTbDOQ1MLN8pyKsqQI3zizuMj4_OBulrrigSznQPt_aD3sadO0DgAB0xMHKf7G3h8Xn8pniBlvyfze4cGDxjw-DQD9t9hfCeTXA1OsqL0WoJ7yXMlrCpuEqbEcLvIstZVro7MCGhlCCP24QvC34UVSXX2Kex9_z594qwS4l5BFjliM6NQaNAVCGCjpApKGQPTtS3Q6oI7snWNg4_qyLxqJJO3paHdnVQ2M54.o31uCSKHkwUJFA9Q9kX4AJ0Uw_EMoQzd4AEfX-IgtQs&dib_tag=se&keywords=jetson+nano&qid=1717955001&s=electronics&sprefix=jetson+nano%2Celectronics%2C130&sr=1-3)| Jetson Nano  | 4GB ram | 1 | 90g | $250 | Yellow |

### Stats
Image made with the components listed above (frame weight of 200g and 1300mAh)
<img src="https://github.com/Ndkopacz/LaunchLandRechargeDrone/blob/main/images/droneBuilds/Drone_Build_2_Stats.png"/><br>
* Frame weight 200, Battery 1300mAh - 7.7 minutes of flight time
* Frame weight 500, Battery 1300mAh - 4.1 minutes of flight time
* Frame weight 200, Battery 1800mAh - 10.6 minutes of flight time
* Frame weight 500, Battery 1800mAh - 5.7 minutes of flight time

### Metrics
* Estimate Price: $1,018
* Total Weight: 631g (931g 3d printed)
* Hover Flight Time: 7.7 minutes

### Potential Changes
* Ensure that the Jetson Nano will work with this carrier board
* The [FS-mini](https://shop.flysky-cn.com/products/fs-minizrf3) is a smaller RX that we can use to save space ($30 price increase)
* Move to [1550mAh](https://www.getfpv.com/tattu-r-line-version-4-0-1550mah-4s-130c-lipo-battery-xt60.html) or [1800mAh](https://www.getfpv.com/tattu-r-line-version-3-0-1800mah-4s-120c-lipo-battery.html) battery for increase hover time (at the cost of size/weight)
   * Note: lower C rating has negligible effect on size.
   * Slimness of battery significantly decreases with increased mAh (if battery hidden in frame this may not be acceptable
* Change the ESC to something smaller? Need to ensure compatibility with PixHawk
* [Propeller](https://www.amazon.com/dp/B0CX1PH2X3/ref=sspa_dk_detail_6?pd_rd_i=B0CX1PH2X3&pd_rd_w=JgO6w&content-id=amzn1.sym.f734d1a2-0bf9-4a26-ad34-2e1b969a5a75&pf_rd_p=f734d1a2-0bf9-4a26-ad34-2e1b969a5a75&pf_rd_r=429CXJDCMEVYQB2CY0JH&pd_rd_wg=btfOR&pd_rd_r=5937d8f0-edb9-4524-8aa4-28f5da5f8d20&s=toys-and-games&sp_csd=d2lkZ2V0TmFtZT1zcF9kZXRhaWw&th=1) change for ease of shipping