# Ảnh sinh bằng AI

## Công cụ và kết quả

Lô ảnh được sinh bằng công cụ tạo ảnh của ChatGPT (OpenAI Image Generation). Mỗi ảnh được tạo riêng bằng một prompt. Tên địa phương trong prompt mô tả bối cảnh mong muốn. Các ảnh là dữ liệu tổng hợp.

- Số ảnh sinh ra: 20.
- Số ảnh giữ lại: 20, gồm 4 ảnh cho mỗi nhóm G1–G5.
- Số ảnh loại: 0. Cả 20 ảnh có góc nhìn từ phương tiện và thể hiện được tình huống chính của nhóm.
- Định dạng dùng để gán nhãn: PNG, 1280 × 720 px.

| Nhóm | Tình huống | Ảnh giữ lại |
|---|---|---:|
| G1 | Trẻ em xuất hiện từ sau xe buýt đang đỗ | 4 |
| G2 | Người đi bộ băng qua đường trong đêm mưa | 4 |
| G3 | Ngõ hẹp ban ngày có người đi bộ và xe đỗ | 4 |
| G4 | Sương mù hoặc ngược sáng | 4 |
| G5 | Giao thông đông đúc giờ tan tầm | 4 |

## Nhận xét khi rà ảnh

- Ở G1, mức che khuất thay đổi theo vị trí của trẻ so với xe buýt. Trong `g1_01.png`, đuôi xe che một phần đầu và thân trẻ. Trong `g1_03.png`, trẻ đã bước hẳn ra lòng đường. Hai ảnh minh họa hai giai đoạn ít xuất hiện trong lô CARLA.
- Một số chữ nhỏ và biển số bị nhòe hoặc có nét không rõ, nhất là ở ảnh giờ tan tầm. Trong `g5_02.png`, các xe và người đi xe máy ở hậu cảnh chồng lấp, khó phân biệt ranh giới từng người. Trong `g4_02.png`, sương mù làm mờ đường viền xe buýt ở khúc cua. Các đối tượng chính ở gần vẫn đủ rõ để gán box.
- So với lô CARLA, ảnh AI bổ sung phố và ngõ Việt Nam, mưa rơi nhìn thấy trong ánh đèn, sương mù, ngược sáng và nhiều người đi xe máy. CARLA cung cấp box, mask và visibility từ mô phỏng. Với ảnh AI, vị trí chính xác của vật bị che không được lưu, nên phần nhìn thấy phải được gán nhãn và kiểm tra thủ công.

## Prompt đã dùng

Với mỗi tên file bên dưới, prompt đầy đủ gồm phần chung, một dấu cách và phần mô tả riêng của file đó.

### Phần chung

> Photorealistic-natural. Generate ONE independent, full-bleed 16:9 horizontal color photograph for a synthetic Vietnamese road-object annotation dataset. A forward road-facing car dashcam behind a windshield, camera about 1.5 m above the road, ordinary wide-angle optics, level horizon, a little hood or dashboard at most. Everyday documentary lighting and exposure, correct perspective and believable right-hand traffic. Distinct individuals and vehicles with natural anatomy, separate wheels, and feet or tires grounded. Visible primary subjects should be large enough to box while leaving plausible context. No drawn boxes, banners, captions, date stamp, watermarks, split panels, or legible personal information.

### G1 · Trẻ em xuất hiện từ sau xe buýt đang đỗ

**`g1_01.png`**

> Overcast weekday morning on a Hanoi residential street with trees, tube houses and an ochre school wall. We are stopped several car lengths behind a parked blue city bus along the right curb, viewing its rear and the left flank. A Vietnamese schoolchild with a yellow backpack is just peeking out on foot from behind the bus's rear LEFT corner into the visible gap. Arrange actual depth occlusion: the bus hides one side of the child, the child's face, one shoulder and one shoe are visible outside its silhouette. Calm ordinary crossing, one sedan well away in the other lane.

**`g1_02.png`**

> Clear midmorning on a leafy Hue neighborhood street. A small cream and green school shuttle is parked in a lawful pull-in on the far curb on the left, viewed at a shallow angle, nose pointing leftward. A school-age child in a pale blue shirt, seen in three-quarter profile, has taken one step out into the crosswalk from behind the parked bus's rear corner. Part of the red backpack is still hidden by the vehicle edge. A caregiver waits on the sidewalk; the recording car is stopped at the crosswalk. Modest houses, trees and a dark sedan farther back.

**`g1_03.png`**

> Late-afternoon side street in Da Nang, beige shop houses and green shutters. Camera gently angled down the street from a stopped car. A parked mid-size red local bus occupies the right side at a diagonal, its rear bumper entirely inside the frame. A child carrying a small backpack is crossing from the far side of the bus's back end into the open lane; this time both feet and the full body are just clear of the rear bumper, seen in profile. The driver has yielded; no collision. A silver hatchback parked farther up the street.

**`g1_04.png`**

> Drizzly daylight after a shower in Hai Phong, small neighborhood bus stop beside a pale tiled sidewalk, wet but bright street. A parked white shuttle bus is seen three-quarter from its front on the opposite side of the road; the rear end is farther left in frame. A schoolchild in a red hooded raincoat is emerging from BEHIND THE REAR END into a zebra crossing: the bus rear edge occludes part of the raincoat, one leg and arm clearly visible beyond that edge. A stopped car waits at a comfortable distance. Subtle windshield droplets at the upper edge.

### G2 · Người đi bộ băng qua đường trong đêm mưa

**`g2_01.png`**

> Rainy night at a Hanoi neighborhood intersection. The recording car waits before a zebra crossing. An adult in a yellow rain jacket steps from right to left across the near half of the crosswalk, face side-on. Clearly falling slanted raindrops in the headlight beams, patches of wet asphalt with broken amber reflections, a red and cream city bus further along the opposite lane and one silver car. Streetlights and modest shopfronts; detailed silhouette and feet visible, moderate realistic exposure.

**`g2_02.png`**

> Nighttime downpour on a broad Da Nang street with a landscaped median, low shops and a bus stop. A woman holding a blue umbrella walks in side profile across the road in the middle distance while a second pedestrian in a clear poncho follows a few steps behind, visually distinct. Water splashes around shoes and streaks fall across the streetlamps. A dark taxi has stopped before the crossing line. Cool white lamps and muted red brake lights; realistic dashcam grain.

**`g2_03.png`**

> A rainy evening well after dark on a Ho Chi Minh City street under the edge of an elevated structure. A lone pedestrian with a small grocery bag is midway across the open road between lit areas; a pale compact van is stopped near the far curb, a bus is visible deep in the background. A directional headlamp beam illuminates falling rain beyond the overpass. Wet patchwork pavement, white and red reflections, the pedestrian offset toward the left third, readable silhouette without a spotlight effect.

**`g2_04.png`**

> After nightfall during sustained rain on a low-rise Hue commercial street. A pedestrian in a mint rain poncho walks from left to right over faded painted stripes, near a second person holding a dark umbrella at the far curb; a white sedan waits. Dark damp facades, warm yellow shop light, visible rain in headlights, a few windshield beads near the border and a mostly clear wiper-swept center. Credible low-light exposure preserving people and car edges.

### G3 · Ngõ hẹp ban ngày có người đi bộ và xe đỗ

**`g3_01.png`**

> Bright daytime in a narrow but driveable Hanoi residential lane, just wide enough for a compact car to pass a parked hatchback. A white hatchback is parked parallel to the right wall, a compact sedan farther ahead. A woman carrying vegetables and a man in a work shirt walk at staggered distances near opposite edges, full bodies distinct; a third person by a doorway. Tube houses, metal shutters and overhead utility wires. Light enters from the far end.

**`g3_02.png`**

> Overcast noon in a narrow Ho Chi Minh City alley with patched concrete, painted low facades and potted plants. A small silver van is parked tightly along the left, and a blue compact car is parked farther up on the same side. Two adults walk past the van at different depths, one partly occluded by its rear; another resident stands alongside a doorway. Slight bend in the alley, credible clearance. Informal local street, natural light, no big-city boulevard.

**`g3_03.png`**

> Daylight in a driveable residential alley of a central Vietnamese neighborhood, rough stucco walls, moss, small wall-mounted awnings. A red hatchback and grey sedan parked single file on the right, tires tight to the curb. An older man is walking towards the camera along the left edge while an adult farther down walks away carrying a market basket; a third pedestrian emerging from a recessed doorway. Soft tree shadows, slightly sloping narrow lane, realistic separation.

**`g3_04.png`**

> Sunlit late afternoon in a narrow, slightly curving Hai Phong alley lined with apartment fronts and roll-up doors. A parked compact MPV in the left foreground is safely clear of the dashcam and a white hatchback is parked farther along. A delivery worker on foot carrying a cardboard parcel passes the MPV, while two residents walk farther on beside the opposite wall. Strong alternating shade and sun, enough road width for the camera car to proceed slowly; full scene visible.

### G4 · Sương mù hoặc ngược sáng

**`g4_01.png`**

> Dense early-morning fog on a two-lane road entering Sa Pa, Vietnam. Faded lane markings, hillside homes and a guardrail disappearing progressively into mist. A medium-sized city bus and a compact car are visible at different distances ahead; an adult in a dark jacket walks on the right shoulder in the near-middle ground. Objects fade gradually with distance but nearby person, bus, car have discernible edges, cool diffuse light and realistic fog.

**`g4_02.png`**

> Foggy dawn at the edge of Da Lat, Vietnam. Pine trunks, low houses and a damp curving road. A white sedan is closest in the lane ahead, a red bus at the next bend is partly softened by mist, and a pedestrian holding a shopping bag walks along the left shoulder, well separated in depth. Pale grey diffuse daylight and a few dim headlights, no dramatic filters. Mist thicker in the distance.

**`g4_03.png`**

> Low sun straight ahead on a Vietnamese coastal city street at sunrise. Strong authentic backlight, narrow flare and rim-lit silhouettes. A bus in a roadside pull-in, a dark compact car with clear edges ahead and an adult crossing near a marked crosswalk, several meters apart. Morning shops in shade, backlit road surface. Preserve feet, tires and silhouettes and do not wash out the entire frame.

**`g4_04.png`**

> Late-afternoon backlight on a broad street along a Vietnamese river embankment. The sun is low to the upper left and a tree breaks up its glare; long shadows angled across the asphalt. A small coach approaching in the opposite lane and a nearer silver car travelling ahead on the right. One person walks on the river-side pavement near the railing, and another is visible by a recessed shop. Wide driver viewpoint, local buildings, headlights not dominant.

### G5 · Giao thông đông đúc giờ tan tầm

**`g5_01.png`**

> Morning rush hour at a busy Hanoi signalized intersection viewed from the middle of a stopped queue. A green city bus occupies the next lane, two or three passenger cars queue at the stop line and several helmeted scooter riders filter in small groups between them. At least two pedestrians crossing in the marked crosswalk ahead. Give each nearby rider physical room and a believable seated pose. Layered stopped traffic, local shop houses, realistic everyday commuting.

**`g5_02.png`**

> Humid evening rush hour on a Ho Chi Minh City arterial. Recording car follows staggered lines of many helmeted scooter riders, several cars and a city bus at a curbside stop. Three pedestrians wait at the pavement by the bus shelter, some partly hidden by each other. Bright overcast dusk light, visible street surface between vehicles, shophouses and street trees. Dense moving traffic but distinct nearby people and tires.

**`g5_03.png`**

> End-of-workday traffic on a wide Da Nang avenue near a bridge approach. A city bus merges slowly from a legal pull-out, passenger cars queue in the adjacent lane, and helmeted riders head along the right side. A group of pedestrians traverses a signalized crossing beyond the near queue. Stagger people and vehicles at different depths, a moderate number of large nearby subjects, no gridlocked pileup. Diffuse afternoon light and faded road markings.

**`g5_04.png`**

> Evening rush hour by a busy Hai Phong market road viewed forward from a car. A bus occupies the middle distance, stop-and-go passenger cars mix with helmeted scooters in the roadway, and shoppers walk along the near sidewalk carrying bags. Warm market stalls on one side, older Vietnamese narrow-front buildings, soft blue-hour sky. Plausible ordinary commuting density, visible gaps between the nearer instances and moderate low-light exposure.
