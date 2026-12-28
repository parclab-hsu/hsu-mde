# CLOiD 로봇 팔과 손

<span class="mde-badge">2026-12-29 갱신</span>

지금까지 이 사이트의 실험은 팔 없이 떠 있는 Allegro Hand로 했습니다. 2026-12-14부터 모든 실험·학습·영상은
**휴머노이드 로봇 LG CLOiD의 팔과 손(W-1A)** 으로 다시 합니다. 손은 팔 끝(손목)에 붙어 있고, 손목 위치는 팔 관절을
움직여 맞춥니다. 로봇 손은 앞으로 여러 제조사의 손으로 바꿔 끼워 같은 시험을 할 계획입니다.

이 페이지는 학습 없이 **정해 둔 동작**의 결과와, 같은 과제를 1,024개 환경에서 강화학습(PPO)한 **학습된 동작**의 결과를 함께 싣습니다.
컵 다섯 가지는 컵마다 여섯 번, 물병·냉장고 문·드럼세탁기 문·식기세척기 문·달걀·젤리·펜은 세 번 학습한 결과입니다.
모든 결과는 시뮬레이션입니다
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

### 컵별 학습 결과 (2026-12-17)

다섯 컵(종이컵 16 oz, PET 컵 9·16·20·24 oz)을 컵마다 여섯 번씩 학습했습니다(학습 방식 두 가지 × 세 번). 학습할 때마다 결과가 달라지므로, 정해 둔 동작과 같은 조건(128개 환경 × 3회 = 384번)으로 여섯 번을 모두 평가했습니다.

<div class="mde-grid">
<figure><video src="../media/cloid/cup-paper16-trained.mp4" poster="../media/cloid/cup-paper16-trained.jpg" controls muted loop playsinline preload="none"></video><figcaption>종이컵 16 oz, 학습된 동작</figcaption></figure>
<figure><video src="../media/cloid/cup-pet20-trained.mp4" poster="../media/cloid/cup-pet20-trained.jpg" controls muted loop playsinline preload="none"></video><figcaption>PET 컵 20 oz, 학습된 동작</figcaption></figure>
</div>

| 컵 | 정해 둔 동작 MDE 기준 성공 | 학습된 동작 MDE 기준 성공(여섯 번의 범위) | 정해 둔 동작보다 많았던 학습 |
|---|---:|---:|---:|
| 종이컵 16 oz | 113 / 384 | 36 – 86 / 384 | 0 / 6 |
| PET 컵 9 oz | 0 / 384 | 0 – 12 / 384 | 2 / 6 |
| PET 컵 16 oz | 14 / 384 | 0 – 80 / 384 | 1 / 6 |
| PET 컵 20 oz | 102 / 384 | 0 – **179** / 384 | 3 / 6 |
| PET 컵 24 oz | 128 / 384 | 92 – 133 / 384 | 1 / 6 |

- 학습 30번 중 정해 둔 동작보다 MDE 기준 성공이 많았던 것은 7번입니다. 같은 컵·같은 방식이라도 학습할 때마다 결과가 크게 달라집니다.
- 가장 좋은 학습은 PET 컵 20 oz의 179 / 384(정해 둔 동작 102)입니다. 하지만 같은 컵에서 거의 0인 학습도 있습니다.
- 종이컵 16 oz는 여섯 번 모두 정해 둔 동작보다 적습니다. PET 컵 9 oz는 어느 동작으로도 거의 성공하지 못합니다.
- 그래서 지금은 「컵 쥐기에서 학습된 동작이 정해 둔 동작보다 낫다」고 말하지 않습니다. 학습할 때마다 달라지는 폭을 줄이는 것이 다음 과제입니다.
- 위 영상 두 개는 첫 학습의 학습된 동작입니다.

## PET 물병 쥐고 들기

같은 과제에 PET 물병 500 mL(빈 병) 소재 Profile을 넣었습니다. 영상은 정해 둔 동작입니다.

<video class="mde-video" src="../media/cloid/bottle-pet500.mp4" poster="../media/cloid/bottle-pet500.jpg" controls muted loop playsinline preload="none"></video>

| 동작 | 들기 | 떨어뜨림 | MDE 기준 성공 |
|---|---:|---:|---:|
| 정해 둔 동작 | 298 / 384 | 82 | 0 / 384 |
| 학습된 동작 (첫 학습) | 365 / 384 | 9 | 2 / 384 |
| 학습된 동작 (두 번째 학습) | 384 / 384 | 0 | 86 / 384 |
| 학습된 동작 (세 번째 학습) | 382 / 384 | 2 | 167 / 384 |

- 128개 환경 × 3회 = 384번입니다. 학습된 동작은 세 번 모두 병을 더 자주 들고 덜 떨어뜨립니다.
- MDE 기준 성공은 학습마다 크게 다릅니다(2 · 86 · 167). 가장 나은 학습도 빈 병의 얇은 벽을 384번 중 절반 넘게 한계 넘게 누릅니다. 병은 아직 MDE 기준으로 풀리지 않았습니다.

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

정해 둔 동작과 같은 조건(128개 환경 × 3회 = 384번)으로 비교했습니다. 냉장고와 식기세척기의 다시 학습한 동작, 드럼세탁기의 학습된 동작은 세 번 학습했습니다.

| 문 | 동작 | 목표 각도까지 열기 | MDE 기준 성공 |
|---|---|---:|---:|
| 냉장고 | 정해 둔 동작 | 384 / 384 | **243 / 384** |
| 냉장고 | 학습된 동작 (첫 학습) | 384 / 384 | 0 / 384 |
| 냉장고 | 학습된 동작 (다시 학습, 세 번) | 384 / 384 | **328 · 370 · 320 / 384** |
| 드럼세탁기 | 정해 둔 동작 | 384 / 384 | 61 / 384 |
| 드럼세탁기 | 학습된 동작 (세 번) | 384 / 384 | **81** · 54 · **134 / 384** |
| 식기세척기 | 정해 둔 동작 | 384 / 384 | **383 / 384** |
| 식기세척기 | 학습된 동작 (첫 학습) | 384 / 384 | 191 / 384 |
| 식기세척기 | 학습된 동작 (다시 학습, 세 번) | 384 / 384 | 91 · 63 · 59 / 384 |

- **MDE 기준 성공**: 문을 연 것에 더해, 손끝 패드가 소재 한계를 넘지 않고 손을 뗀 뒤 자국이 남지 않음.
- 세 문 모두 학습된 동작도 매번 엽니다. 하지만 첫 학습은 손잡이를 더 세게 쥐는 쪽으로 가서, 냉장고와 식기세척기는 MDE 기준 성공이 정해 둔 동작보다 크게 줄었습니다. 세탁기만 조금 나아졌습니다.
- 그래서 손끝 패드를 덜 누르도록 학습을 고쳤습니다. 냉장고는 다시 학습한 세 번 모두 MDE 기준 성공이 정해 둔 동작(243)보다 높습니다(328 · 370 · 320). 앞쪽 288개 환경만 세어도 234 · 276 · 240 대 167입니다.
- 드럼세탁기는 정해 둔 동작도 학습된 동작도 MDE 기준으로는 대부분 실패합니다. 세 번 학습한 결과가 81 · 54 · 134 / 384로 크게 다르고, 손끝을 가장 약하게 누른 세 번째 학습만 정해 둔 동작(61)보다 뚜렷이 높습니다. 학습이 낫다고 말할 수는 없습니다.
- 식기세척기는 같은 방식으로 세 번 다시 학습해도 MDE 기준 성공이 91 · 63 · 59 / 384로 오히려 줄었습니다. 손끝 패드를 정해 둔 동작보다 세게 누릅니다. 식기세척기는 정해 둔 동작(383 / 384)이 가장 낫습니다.

## 달걀 집어 들기

CLOiD 오른손이 탁자 위 날달걀을 쥐고 7 cm 넘게 들어 올립니다. 달걀 껍질 소재 Profile의 깨짐 한계로 판정합니다.
영상은 학습된 동작, 실제 속도입니다. 위 글자는 손에서 가장 큰 접촉력과, 껍질 하중이 깨짐 한계의 몇 배인지입니다.

<video class="mde-video" src="../media/cloid/egg-trained.mp4" poster="../media/cloid/egg-trained.jpg" controls muted loop playsinline preload="none"></video>

| 동작 | 들기 | MDE 기준 성공 | 앞쪽 288개 환경 MDE 기준 성공 |
|---|---:|---:|---:|
| 정해 둔 동작 | 341 / 384 | 142 / 384 | 46 / 288 |
| 학습된 동작 (첫 학습) | **384 / 384** | **375 / 384** | **279 / 288** |
| 학습된 동작 (두 번째 학습) | **384 / 384** | **224 / 384** | **128 / 288** |
| 학습된 동작 (세 번째 학습) | **384 / 384** | **375 / 384** | **279 / 288** |

- 128개 환경 × 3회 = 384번입니다. **MDE 기준 성공**은 들어 올리고, 껍질 하중이 깨짐 한계를 넘지 않은 것입니다.
- 세 번 학습한 동작 모두 정해 둔 동작보다 높습니다. 두 번째 학습은 깨짐 한계에 더 가깝게 쥐어 성공이 적습니다. 첫 학습과 세 번째 학습의 합계가 같은 것은 우연입니다(평가별 성공 수와 쥐는 힘이 다릅니다).
- 정해 둔 동작은 깨짐 한계 바로 근처로 쥐어서, 같은 조건으로 다시 돌려도 성공 수가 크게 달라집니다(같은 환경 128개에서 44–108번).
- 첫 학습의 동작(영상)은 한계의 약 0.9배로 여유를 두고 쥐어 평가 세 번 모두 124번 이상 성공했습니다.

## 젤리 집어 들기

CLOiD 오른손이 탁자 위 젤리(한 변 40 mm)를 쥐고 들어 올립니다. 젤리 소재 Profile의 찢김 한계로 판정합니다.
영상은 학습된 동작, 실제 속도입니다. 위 글자는 손에서 가장 큰 접촉력과, 젤리 하중이 찢김 한계의 몇 배인지입니다.

<video class="mde-video" src="../media/cloid/jelly-trained.mp4" poster="../media/cloid/jelly-trained.jpg" controls muted loop playsinline preload="none"></video>

| 동작 | 들기 | MDE 기준 성공 | 앞쪽 288개 환경 MDE 기준 성공 |
|---|---:|---:|---:|
| 정해 둔 동작 | 337 / 384 | 285 / 384 | 236 / 288 |
| 학습된 동작 (첫 학습) | **384 / 384** | **357 / 384** | **261 / 288** |
| 학습된 동작 (두 번째 학습) | **384 / 384** | **384 / 384** | **288 / 288** |
| 학습된 동작 (세 번째 학습) | **384 / 384** | **384 / 384** | **288 / 288** |

- 128개 환경 × 3회 = 384번입니다. **MDE 기준 성공**은 들어 올리고, 젤리에 걸린 하중이 찢김 한계를 넘지 않은 것입니다.
- 학습된 동작은 매번 들고, 정해 둔 동작보다 덜 눌러 쥡니다(찢김 한계의 약 0.73–0.86배, 정해 둔 동작은 약 0.89배).
- 첫 학습은 앞쪽 288개 환경으로 보면 평가 세 번 중 두 번은 낫고, 한 번은 비슷합니다. 두 번째와 세 번째 학습은 384번 모두 성공했습니다.

## 펜 쥐고 종이에 대기

CLOiD 오른손이 펜을 세 손가락으로 쥐고, 글씨 쓰는 각도로 기울여 펜 끝을 종이에 대고 버팁니다(글씨 쓰기 1단계).
영상은 학습된 동작, 실제 속도입니다.

<video class="mde-video" src="../media/cloid/pen-grasp-trained.mp4" poster="../media/cloid/pen-grasp-trained.jpg" controls muted loop playsinline preload="none"></video>

| 동작 | 세 손가락으로 쥐고 버티기 | MDE 기준 성공 |
|---|---:|---:|
| 정해 둔 동작 | 384 / 384 | 384 / 384 |
| 학습된 동작 (첫 학습) | 384 / 384 | 384 / 384 |
| 학습된 동작 (두 번째 학습) | 384 / 384 | 384 / 384 |
| 학습된 동작 (세 번째 학습) | 0 / 384 | 0 / 384 |

- 128개 환경 × 3회 = 384번입니다. 정해 둔 동작이 이미 모두 성공하고, 첫 학습과 두 번째 학습도 같은 결과입니다.
- 세 번째 학습은 펜을 떨어뜨리지 않고 쥐지만, 글씨 쓰는 각도보다 펜을 더 세워 쥐는 쪽으로 학습되어 한 번도 성공으로 세지 않았습니다. 같은 과제도 학습할 때마다 결과가 다를 수 있습니다.
- 다음 단계는 펜으로 획을 긋는 것입니다.

## 수건 접기

CLOiD 오른손이 탁자 위 20 cm 수건의 한쪽 모서리를 엄지와 검지로 집어, 맞은편 모서리 위로 옮겨 놓고 손을 뗍니다(대각선으로 한 번 접기).
팔은 손목이 접는 경로를 따라가도록 관절을 움직입니다. 수건은 MDE 천 모델로 계산하고, 집었는지·접힘 오차·찢김 여부를 MDE가 판정합니다.
영상은 정해 둔 동작, 절반 속도입니다(2026-12-27 녹화).

<video class="mde-video" src="../media/cloid/cloid-towel-fold.mp4" poster="../media/cloid/cloid-towel-fold.jpg" controls muted loop playsinline preload="none"></video>

같은 조건 60번(수건 방향 0°, ±15°)에서 정해 둔 동작과 학습한 동작을 견주었습니다.

| 동작 | 모서리를 집고 접음 | 접힘 오차 (성공한 접기의 중앙값) | 찢김 | 접기를 마친 시각 |
|---|---:|---:|---:|---:|
| 정해 둔 동작 | 60 / 60 | 7.3 mm | 0 / 60 | 4.2 s |
| 학습한 동작 1 | 8 / 60 | 9.0 mm | 28 / 60 | 1.8 s |
| 학습한 동작 2 | 38 / 60 | 9.2 mm | 16 / 60 | 1.8 s |
| 학습한 동작 3 | 17 / 60 | 9.4 mm | 17 / 60 | 1.7 s |

찢으면 그 자리에서 실패로 끝나게 바꾸어 다시 세 번 학습했습니다(같은 60번).

| 동작 | 모서리를 집고 접음 | 접힘 오차 (성공한 접기의 중앙값) | 찢김 | 접기를 마친 시각 |
|---|---:|---:|---:|---:|
| 다시 학습한 동작 1 | 36 / 60 | 11.2 mm | 3 / 60 | 1.8 s |
| 다시 학습한 동작 2 | 0 / 60 | – | 0 / 60 | – |
| 다시 학습한 동작 3 | 24 / 60 | 8.5 mm | 0 / 60 | 1.8 s |

접는 빠르기의 상한을 낮추어(정해 둔 동작의 1.5배까지) 다시 세 번 학습했습니다(같은 60번).

| 동작 | 모서리를 집고 접음 | 접힘 오차 (성공한 접기의 중앙값) | 찢김 | 접기를 마친 시각 |
|---|---:|---:|---:|---:|
| 빠르기 상한 학습 1 | 51 / 60 | 10.1 mm | 9 / 60 | 2.9 s |
| 빠르기 상한 학습 2 | 51 / 60 | 7.0 mm | 0 / 60 | 2.9 s |
| 빠르기 상한 학습 3 | 57 / 60 | 13.2 mm | 0 / 60 | 2.9 s |

같은 설정으로 학습을 두 배 길게 다시 세 번 했습니다(같은 60번). 학습 중간(위 표와 같은 길이)에 저장한 동작도 함께 평가했습니다.

| 동작 | 학습 중간: 성공 | 끝까지 학습: 성공 | 끝까지 학습: 찢김 | 끝까지 학습: 마친 시각 |
|---|---:|---:|---:|---:|
| 길게 학습 1 | 17 / 60 | 18 / 60 | 3 / 60 | 3.4 s |
| 길게 학습 2 | 49 / 60 | 58 / 60 | 1 / 60 | 2.8 s |
| 길게 학습 3 | 29 / 60 | 12 / 60 | 13 / 60 | 2.8 s |

같은 학습이 왜 갈리는지 찾아보니, 수건 계산에서 더하는 순서가 실행마다 조금씩 달라지고 있었습니다(로봇 쪽 계산은 실행마다 같았습니다). 이 작은 차이가 학습 중에 커져 다른 동작이 됩니다. 더하는 순서를 고정하면 같은 학습은 똑같이 되풀이됩니다. 순서를 고정하고 서로 다른 여섯 번을 학습했습니다(빠르기 상한 1.5배, 같은 60번).

| 동작 | 모서리를 집고 접음 | 찢김 | 접기를 마친 시각 |
|---|---:|---:|---:|
| 학습 A | 39 / 60 | 0 / 60 | 2.9 s |
| 학습 B | 40 / 60 | 0 / 60 | 2.9 s |
| 학습 C | 10 / 60 | 1 / 60 | 2.9 s |
| 학습 D | 35 / 60 | 2 / 60 | 2.9 s |
| 학습 E | 13 / 60 | 0 / 60 | 2.8 s |
| 학습 F | 30 / 60 | 3 / 60 | 2.9 s |

위의 학습은 모두 수건을 0° 방향에만 놓고 학습했고, 평가는 0°와 ±15°에서 했습니다. 방향별로 나누어 보니 학습 A–F 가운데 넷(A, B, D, E)은 학습하지 않은 한 방향에서 20번 모두 실패했습니다. 그래서 세 방향을 모두 넣어 서로 다른 여섯 번을 다시 학습했습니다(나머지는 학습 A–F와 같음, 같은 60번).

| 동작 | 0° | +15° | −15° | 모서리를 집고 접음 | 찢김 | 접기를 마친 시각 |
|---|---:|---:|---:|---:|---:|---:|
| 정해 둔 동작 | 20 / 20 | 20 / 20 | 20 / 20 | 60 / 60 | 0 / 60 | 4.2 s |
| 학습 G | 18 / 20 | 0 / 20 | 20 / 20 | 38 / 60 | 2 / 60 | 2.8 s |
| 학습 H | 20 / 20 | 20 / 20 | 20 / 20 | 60 / 60 | 0 / 60 | 2.9 s |
| 학습 I | 5 / 20 | 19 / 20 | 0 / 20 | 24 / 60 | 33 / 60 | 2.9 s |
| 학습 J | 13 / 20 | 20 / 20 | 20 / 20 | 53 / 60 | 3 / 60 | 2.9 s |
| 학습 K | 13 / 20 | 17 / 20 | 15 / 20 | 45 / 60 | 15 / 60 | 2.8 s |
| 학습 L | 7 / 20 | 12 / 20 | 20 / 20 | 39 / 60 | 1 / 60 | 2.9 s |

아래 영상은 빠르기 상한 학습 3의 한 번입니다(절반 속도, 2026-12-28 녹화, 접힘 오차 13 mm).

<video class="mde-video" src="../media/cloid/cloid-towel-fold-learned.mp4" poster="../media/cloid/cloid-towel-fold-learned.jpg" controls muted loop playsinline preload="none"></video>

- 접힘 오차는 접은 모서리가 맞은편 모서리에서 얼마나 떨어졌는지이며, 15 mm 안이면 성공으로 셉니다. 영상의 한 번은 11 mm입니다.
- 같은 접기를 다른 시뮬레이터(Genie Sim)와 같은 로봇·같은 관절 움직임으로 견준 결과는 [벤치마크](benchmark.md) 페이지에 있습니다.
- 학습한 동작은 정해 둔 동작 위에 손목 위치·방향을 조금 고치고 접는 빠르기를 정하는 것만 배웁니다. 손가락을 닫는 방식은 같습니다. 학습한 동작 1–3은 따로 학습한 세 번입니다.
- 학습한 동작은 세 번 모두 약 2.4배 빨리 접지만 수건을 자주 찢어, 성공은 정해 둔 동작보다 적습니다.
- 다시 학습하니 찢김은 거의 없어졌지만, 여전히 빨리 움직이면서 모서리를 제대로 집지 못하는 경우가 많아졌습니다(동작 2는 한 번도 모서리를 집지 못함).
- 빠르기 상한을 낮추니 세 번 모두 60번 중 51–57번 성공하고, 정해 둔 동작보다 약 1.5배 빨리 접습니다. 다만 정해 둔 동작은 60번 모두 성공하고 찢지 않아서, 성공률로는 아직 정해 둔 동작이 낫습니다. 학습 1은 아직 9번 찢었습니다.
- 같은 설정·같은 길이로 다시 학습하면 17–49번으로 크게 달라졌습니다. 51–57번은 이 설정으로 늘 나오는 결과가 아닙니다. 두 배 길게 학습하면 한 번은 58번까지 올랐지만 다른 두 번은 오히려 줄었습니다. 학습마다 결과가 크게 갈리는 것이 지금의 가장 큰 문제입니다.
- 순서를 고정한 여섯 번은 10–40번 성공했습니다. 이 설정의 학습은 대체로 60번 중 10–40번 성공하며, 51–57번은 운이 좋았던 경우입니다. 실패는 대부분 모서리를 제대로 집지 못한 경우입니다. 지금은 정해 둔 동작이 분명히 낫습니다.
- 세 방향을 모두 넣어 학습하자 여섯 번의 성공이 24–60번(평균 43번)이 되었습니다. 0°에서만 학습한 A–F는 평균 28번이었습니다. 학습 H는 60번 모두 성공하고 정해 둔 동작보다 약 1.5배 빨리 접었습니다(접힘 오차 중앙값 7.7 mm). 그러나 G는 학습한 방향(+15°)에서도 20번 모두 실패했고, I와 K는 수건을 33번·15번 찢었습니다. 학습마다 결과가 크게 갈리는 문제는 남아 있어, 여섯 번 전체로 보면 아직 정해 둔 동작이 낫습니다.
- 옷(티셔츠)처럼 두 팔이 필요한 접기는 팔이 닿는 자세를 계산하는 단계입니다.
- 영상 끝에서 접힌 두 겹이 맞닿은 곳에 아래 겹의 무늬가 조금 비쳐 보이는 자리가 있습니다.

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

- 컵 다섯 가지는 학습할 때마다 결과가 크게 달라지는 문제를 줄입니다. PET 물병은 벽을 덜 누르는 쥐는 방식을 찾습니다.
- 수건 접기는 세 방향을 학습하고도 한 방향을 놓치거나 수건을 찢는 학습이 왜 생기는지 찾고, 두 팔로 옷 접기를 합니다. 구슬, 노브, 오븐 문, 펜 돌리기는 CLOiD 과제를 새로 만든 뒤 학습합니다. 그때까지 해당 페이지의 Allegro Hand 결과는 이전 결과로 둡니다.
