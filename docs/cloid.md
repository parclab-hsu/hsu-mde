# CLOiD 로봇 팔과 손

<span class="mde-badge">2026-12-15 갱신</span>

지금까지 이 사이트의 실험은 팔 없이 떠 있는 Allegro Hand로 했습니다. 2026-12-14부터 모든 실험·학습·영상은
**휴머노이드 로봇 LG CLOiD의 팔과 손(W-1A)** 으로 다시 합니다. 손은 팔 끝(손목)에 붙어 있고, 손목 위치는 팔 관절을
움직여 맞춥니다. 로봇 손은 앞으로 여러 제조사의 손으로 바꿔 끼워 같은 시험을 할 계획입니다.

이 페이지는 학습 없이 **정해 둔 동작**으로 먼저 확인한 결과입니다. 같은 과제를 1,024개 환경에서 강화학습(PPO)으로
다시 학습하고 있으며, 끝나는 대로 학습된 동작의 영상과 결과로 바꿉니다. 모든 결과는 시뮬레이션입니다
(Isaac Sim 5.0.0 · Isaac Lab 2.2.1).

## 컵 다섯 가지 쥐고 들기

탁자 위 컵을 CLOiD 오른손이 옆에서 감싸 쥐고 100 mm 들어 올립니다. 컵의 모양·무게·벽 성질은 소재 Profile에서 읽고,
동작은 컵마다 같습니다. 손가락은 실제 손의 속도로 천천히 닫힙니다. 영상은 손가락이 닫히는 구간을 **4배속**,
들어 올리는 구간을 실제 속도로 보여 줍니다.

<div class="mde-grid">
<figure><video src="../media/cloid/cup-paper16.mp4" poster="../media/cloid/cup-paper16.jpg" controls muted loop playsinline preload="none"></video><figcaption>종이컵 16 oz</figcaption></figure>
<figure><video src="../media/cloid/cup-pet9.mp4" poster="../media/cloid/cup-pet9.jpg" controls muted loop playsinline preload="none"></video><figcaption>PET 컵 9 oz</figcaption></figure>
<figure><video src="../media/cloid/cup-pet16.mp4" poster="../media/cloid/cup-pet16.jpg" controls muted loop playsinline preload="none"></video><figcaption>PET 컵 16 oz</figcaption></figure>
<figure><video src="../media/cloid/cup-pet20.mp4" poster="../media/cloid/cup-pet20.jpg" controls muted loop playsinline preload="none"></video><figcaption>PET 컵 20 oz</figcaption></figure>
<figure><video src="../media/cloid/cup-pet24.mp4" poster="../media/cloid/cup-pet24.jpg" controls muted loop playsinline preload="none"></video><figcaption>PET 컵 24 oz</figcaption></figure>
</div>

컵마다 64번 실행한 결과입니다.

| 컵 | 들기 성공 | MDE 기준 성공 |
|---|---:|---:|
| 종이컵 16 oz | 64 / 64 | 36 / 64 |
| PET 컵 9 oz | 57 / 64 | 0 / 64 |
| PET 컵 16 oz | 56 / 64 | 11 / 64 |
| PET 컵 20 oz | 64 / 64 | 30 / 64 |
| PET 컵 24 oz | 64 / 64 | 38 / 64 |

- **들기 성공**: 컵을 떨어뜨리지 않고 끝까지 들고 있음. **MDE 기준 성공**: 들기 성공에 더해, 쥐는 동안 컵 벽이 소재 한계를 넘어 눌리지 않음.
- 다섯 컵 모두 CLOiD 손에 들어가고 들어 올려집니다. 정해 둔 동작은 컵에 맞춰 쥐는 힘을 바꾸지 않으므로, 벽이 무른 컵(PET 9 oz)은 쥐는 동안 벽이 한계를 넘습니다. 컵마다 쥐는 힘을 배우도록 학습하는 이유입니다.
- 한 컵(실험용 종이컵)에서 학습한 동작을 다른 컵에 그대로 쓰면 들기 성공부터 크게 떨어졌습니다(PET 컵 16 oz 128번 중 10번). 그래서 컵마다 따로 학습합니다.

### 컵별 학습 첫 결과 (2026-12-14)

다섯 컵(종이컵 16 oz, PET 컵 9·16·20·24 oz)의 첫 학습이 끝났습니다. 정해 둔 동작과 같은 조건(128개 환경 × 3회 = 384번)으로 비교했습니다.

<div class="mde-grid">
<figure><video src="../media/cloid/cup-paper16-trained.mp4" poster="../media/cloid/cup-paper16-trained.jpg" controls muted loop playsinline preload="none"></video><figcaption>종이컵 16 oz, 학습된 동작</figcaption></figure>
<figure><video src="../media/cloid/cup-pet20-trained.mp4" poster="../media/cloid/cup-pet20-trained.jpg" controls muted loop playsinline preload="none"></video><figcaption>PET 컵 20 oz, 학습된 동작</figcaption></figure>
</div>

| 컵 | 동작 | 들기 성공 | MDE 기준 성공 |
|---|---|---:|---:|
| 종이컵 16 oz | 정해 둔 동작 | 381 / 384 | 113 / 384 |
| 종이컵 16 oz | 학습된 동작 | 381 / 384 | 73 / 384 |
| PET 컵 9 oz | 정해 둔 동작 | 209 / 384 | 0 / 384 |
| PET 컵 9 oz | 학습된 동작 | 95 / 384 | 1 / 384 |
| PET 컵 16 oz | 정해 둔 동작 | 352 / 384 | 14 / 384 |
| PET 컵 16 oz | 학습된 동작 | 327 / 384 | 8 / 384 |
| PET 컵 20 oz | 정해 둔 동작 | 384 / 384 | 102 / 384 |
| PET 컵 20 oz | 학습된 동작 | 384 / 384 | **143 / 384** |
| PET 컵 24 oz | 정해 둔 동작 | 372 / 384 | **128 / 384** |
| PET 컵 24 oz | 학습된 동작 | 336 / 384 | 104 / 384 |

- 종이컵 16 oz는 학습된 동작도 거의 모두 들어 올립니다. 하지만 쥐는 동안 벽을 한계 안으로 누르는 쥐기는 아직 찾지 못해, MDE 기준 성공은 정해 둔 동작보다 낫지 않습니다.
- PET 컵 20 oz는 학습된 동작이 처음으로 정해 둔 동작보다 MDE 기준 성공이 많습니다(143 대 102). 384번 모두 들어 올렸습니다.
- PET 컵 16 oz는 학습해도 MDE 기준 성공이 거의 없습니다. 두 동작 모두 벽을 한계 넘게 누릅니다.
- PET 컵 24 oz는 첫 학습이 정해 둔 동작보다 들기와 MDE 기준 성공 모두 조금 낮습니다.
- PET 컵 9 oz의 첫 학습은 도중에 무너져 정해 둔 동작보다 나쁩니다. 실패한 학습으로 보고, 같은 학습을 두 번 더 돌려 확인합니다.
- 학습 한 번의 결과로 판단하지 않습니다. 다섯 컵 모두 세 번씩 학습한 뒤 이 표를 다시 정리합니다.

## PET 물병 쥐고 들기

같은 과제에 PET 물병 500 mL(빈 병) 소재 Profile을 넣었습니다. 영상은 정해 둔 동작입니다.

<video class="mde-video" src="../media/cloid/bottle-pet500.mp4" poster="../media/cloid/bottle-pet500.jpg" controls muted loop playsinline preload="none"></video>

| 동작 | 들기 | 떨어뜨림 | MDE 기준 성공 |
|---|---:|---:|---:|
| 정해 둔 동작 | 298 / 384 | 82 | 0 / 384 |
| 학습된 동작 | **365 / 384** | **9** | 2 / 384 |

- 128개 환경 × 3회 = 384번입니다. 학습된 동작은 병을 더 자주 들고 덜 떨어뜨립니다.
- 하지만 둘 다 빈 병의 얇은 벽을 거의 매번 한계 넘게 누릅니다. 병은 아직 MDE 기준으로 풀리지 않았습니다. 벽을 덜 누르는 쥐는 방식이 필요합니다.

## 가전 문 열기

CLOiD가 오른손으로 손잡이를 잡고 문을 엽니다. 냉장고는 사람에 가까운 팔 자세로, 식기세척기는 손가락으로 걸쇠를 푼 뒤
문을 손바닥에 얹어 내립니다. 영상은 실제 속도입니다.

<div class="mde-grid">
<figure><video src="../media/cloid/door-fridge.mp4" poster="../media/cloid/door-fridge.jpg" controls muted loop playsinline preload="none"></video><figcaption>냉장고 문 (90°)</figcaption></figure>
<figure><video src="../media/cloid/door-washer.mp4" poster="../media/cloid/door-washer.jpg" controls muted loop playsinline preload="none"></video><figcaption>드럼세탁기 문 (90°)</figcaption></figure>
<figure><video src="../media/cloid/door-dishwasher.mp4" poster="../media/cloid/door-dishwasher.jpg" controls muted loop playsinline preload="none"></video><figcaption>식기세척기 문 (80°)</figcaption></figure>
</div>

<div class="mde-grid">
<figure><video src="../media/cloid/door-fridge-trained.mp4" poster="../media/cloid/door-fridge-trained.jpg" controls muted loop playsinline preload="none"></video><figcaption>냉장고 문, 다시 학습한 동작</figcaption></figure>
<figure><video src="../media/cloid/door-washer-trained.mp4" poster="../media/cloid/door-washer-trained.jpg" controls muted loop playsinline preload="none"></video><figcaption>드럼세탁기 문, 학습된 동작</figcaption></figure>
</div>

문마다 첫 학습을 마치고, 정해 둔 동작과 같은 조건(128개 환경 × 3회 = 384번)으로 비교했습니다.

| 문 | 동작 | 목표 각도까지 열기 | MDE 기준 성공 |
|---|---|---:|---:|
| 냉장고 | 정해 둔 동작 | 384 / 384 | **243 / 384** |
| 냉장고 | 학습된 동작 (첫 학습) | 384 / 384 | 0 / 384 |
| 냉장고 | 학습된 동작 (다시 학습) | 384 / 384 | **328 / 384** |
| 드럼세탁기 | 정해 둔 동작 | 384 / 384 | 61 / 384 |
| 드럼세탁기 | 학습된 동작 | 384 / 384 | **81 / 384** |
| 식기세척기 | 정해 둔 동작 | 384 / 384 | **383 / 384** |
| 식기세척기 | 학습된 동작 | 384 / 384 | 191 / 384 |

- **MDE 기준 성공**: 문을 연 것에 더해, 손끝 패드가 소재 한계를 넘지 않고 손을 뗀 뒤 자국이 남지 않음.
- 세 문 모두 학습된 동작도 매번 엽니다. 하지만 첫 학습은 손잡이를 더 세게 쥐는 쪽으로 가서, 냉장고와 식기세척기는 MDE 기준 성공이 정해 둔 동작보다 크게 줄었습니다. 세탁기만 조금 나아졌습니다.
- 그래서 손끝 패드를 덜 누르도록 학습을 고쳤습니다. 냉장고를 다시 학습하니 MDE 기준 성공이 328 / 384로, 정해 둔 동작(243)보다 높아졌습니다. 앞쪽 288개 환경만 세어도 234 대 167입니다. 식기세척기는 다시 학습하는 중입니다.

## 달걀 집어 들기

CLOiD 오른손이 탁자 위 날달걀을 쥐고 7 cm 넘게 들어 올립니다. 달걀 껍질 소재 Profile의 깨짐 한계로 판정합니다.
영상은 학습된 동작, 실제 속도입니다. 위 글자는 손에서 가장 큰 접촉력과, 껍질 하중이 깨짐 한계의 몇 배인지입니다.

<video class="mde-video" src="../media/cloid/egg-trained.mp4" poster="../media/cloid/egg-trained.jpg" controls muted loop playsinline preload="none"></video>

| 동작 | 들기 | MDE 기준 성공 | 앞쪽 288개 환경 MDE 기준 성공 |
|---|---:|---:|---:|
| 정해 둔 동작 | 341 / 384 | 142 / 384 | 46 / 288 |
| 학습된 동작 | **384 / 384** | **375 / 384** | **279 / 288** |

- 128개 환경 × 3회 = 384번입니다. **MDE 기준 성공**은 들어 올리고, 껍질 하중이 깨짐 한계를 넘지 않은 것입니다.
- 정해 둔 동작은 깨짐 한계 바로 근처로 쥐어서, 같은 조건으로 다시 돌려도 성공 수가 크게 달라집니다(같은 환경 128개에서 44–108번).
- 학습된 동작은 한계의 약 0.9배로 여유를 두고 쥐어 세 번 모두 124번 이상 성공했습니다.

## 젤리 집어 들기

CLOiD 오른손이 탁자 위 젤리(한 변 40 mm)를 쥐고 들어 올립니다. 젤리 소재 Profile의 찢김 한계로 판정합니다.
영상은 학습된 동작, 실제 속도입니다. 위 글자는 손에서 가장 큰 접촉력과, 젤리 하중이 찢김 한계의 몇 배인지입니다.

<video class="mde-video" src="../media/cloid/jelly-trained.mp4" poster="../media/cloid/jelly-trained.jpg" controls muted loop playsinline preload="none"></video>

| 동작 | 들기 | MDE 기준 성공 | 앞쪽 288개 환경 MDE 기준 성공 |
|---|---:|---:|---:|
| 정해 둔 동작 | 337 / 384 | 285 / 384 | 236 / 288 |
| 학습된 동작 | **384 / 384** | **357 / 384** | **261 / 288** |

- 128개 환경 × 3회 = 384번입니다. **MDE 기준 성공**은 들어 올리고, 젤리에 걸린 하중이 찢김 한계를 넘지 않은 것입니다.
- 학습된 동작은 매번 들고, 정해 둔 동작보다 조금 덜 눌러 쥡니다(찢김 한계의 약 0.84배, 정해 둔 동작은 약 0.89배).
- 앞쪽 288개 환경으로 보면 세 번 중 두 번은 학습된 동작이 낫고, 한 번은 비슷합니다.

## 펜 쥐고 종이에 대기

CLOiD 오른손이 펜을 세 손가락으로 쥐고, 글씨 쓰는 각도로 기울여 펜 끝을 종이에 대고 버팁니다(글씨 쓰기 1단계).
영상은 학습된 동작, 실제 속도입니다.

<video class="mde-video" src="../media/cloid/pen-grasp-trained.mp4" poster="../media/cloid/pen-grasp-trained.jpg" controls muted loop playsinline preload="none"></video>

| 동작 | 세 손가락으로 쥐고 버티기 | MDE 기준 성공 |
|---|---:|---:|
| 정해 둔 동작 | 384 / 384 | 384 / 384 |
| 학습된 동작 | 384 / 384 | 384 / 384 |

- 128개 환경 × 3회 = 384번입니다. 정해 둔 동작이 이미 모두 성공해, 학습된 동작도 같은 결과입니다. 다음 단계는 펜으로 획을 긋는 것입니다.

## 소재별 손끝 가압

CLOiD 오른손 검지 손끝(반경 7 mm)으로 소재 시편을 0.25 · 0.5 · 1.0 N 세 단계로 눌렀다 뗍니다. 동작은 그대로 두고 소재 Profile만 바꿨습니다.
영상 오른쪽 그래프는 팔 관절 토크와 손가락별 접촉력입니다.

<div class="mde-grid">
<figure><video src="../media/cloid/press-silicone.mp4" poster="../media/cloid/press-silicone.jpg" controls muted loop playsinline preload="none"></video><figcaption>실리콘 고무(연질)</figcaption></figure>
<figure><video src="../media/cloid/press-elastomer.mp4" poster="../media/cloid/press-elastomer.jpg" controls muted loop playsinline preload="none"></video><figcaption>엘라스토머 패드</figcaption></figure>
<figure><video src="../media/cloid/press-soft-foam.mp4" poster="../media/cloid/press-soft-foam.jpg" controls muted loop playsinline preload="none"></video><figcaption>연질 폼</figcaption></figure>
<figure><video src="../media/cloid/press-dense-foam.mp4" poster="../media/cloid/press-dense-foam.jpg" controls muted loop playsinline preload="none"></video><figcaption>고밀도 폼</figcaption></figure>
<figure><video src="../media/cloid/press-clay.mp4" poster="../media/cloid/press-clay.jpg" controls muted loop playsinline preload="none"></video><figcaption>점토</figcaption></figure>
</div>

| 소재 | 1.0 N에서 최대 눌림 깊이 | 뗀 뒤 남은 자국 |
|---|---:|---:|
| 실리콘 고무(연질) | 1.34 mm | 0.00 mm |
| 엘라스토머 패드 | 0.31 mm | 0.00 mm |
| 연질 폼 | 1.12 mm | 0.16 mm |
| 고밀도 폼 | 0.55 mm | 0.07 mm |
| 점토 | 1.27 mm | 1.18 mm |

- 탄성체(실리콘·엘라스토머)는 완전히 돌아오고, 폼은 일부, 점토는 거의 전부 자국으로 남습니다. Allegro Hand 세 손가락 가압(이전, [소재별 손가락 가압](materials.md))과 같은 순서입니다.

## 다음

- 컵 다섯 가지는 학습을 두 번 더 돌려 세 번의 결과로 다시 정리합니다. 식기세척기 문은 고친 학습으로 다시 돌리는 중입니다. PET 물병은 벽을 덜 누르는 쥐는 방식을 찾습니다.
- 구슬, 수건, 노브, 오븐 문, 펜 돌리기는 CLOiD 과제를 새로 만든 뒤 학습합니다. 그때까지 해당 페이지의 Allegro Hand 결과는 이전 결과로 둡니다.
