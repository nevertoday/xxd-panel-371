<div align="center">

# XXD Panel 371｜컷아웃 단선 작은 사람

**사진 속 주인공을 차가운 흰 바탕에 오려 두고, 손끝만 한 검은 단선 사람들과 어우러지게 합니다.**

<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 371 · 01 · 딸기 크림 케이크"><br><sub>01 · 딸기 크림 케이크</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 371 · 02 · 갓 구운 크루아상"><br><sub>02 · 갓 구운 크루아상</sub></td>
  </tr>
</table>

<p align="center"><sub>위는 원본 사진, 아래는 이 스타일로 다시 그린 모습입니다.</sub></p>

## 무엇인가요

Claude Code, Codex 같은 AI 에이전트용 Skill입니다. 사진 한 장을 주면 Panel 371의 원본 프롬프트대로 완성된 PNG를 그립니다.

- **어떤 그림이 되나요:** 위쪽은 원래 사진의 자연스러운 모습을 그대로 두고, 아래쪽은 사진에서 핵심 주체만 골라 실사 질감을 살린 채 깨끗하고 차가운 흰 바탕 위로 정교하게 오려 냅니다. 색을 채우지 않은 검은 단선으로 그린 손끝만 한 작은 사람들이 크기 차이를 살려 거대한 주체의 가장자리에 바로 매달려 오르거나 나르고 돌보며, 색상은 밝고 선명한 주체에서만 끌어와 무채색 바탕과 선 사이에서 산뜻하고 경쾌한 대비를 이룹니다. 화면은 중앙축 대칭으로 균형을 맞추어 주체와 무게중심을 아래 삼분선에 두고, 작은 사람들과 드문드문한 간단한 기호는 주체 둘레에만 바짝 붙여 위쪽에 넓은 여백을 통째로 비워 둡니다. 위쪽 가운데에는 작은 사람을 그린 같은 펜으로 적은 작은 손글씨 두 줄이 사진 속 구체적인 사물이나 동작, 장소에 맞춘 속마음처럼 가볍게 놓이며(감상문은 쓰지 않고 중국어를 쓸 때는 간체자만 사용), 글씨에서 주체를 향해 손으로 그린 화살표 하나가 이어집니다.
- **키워드:** 실사 질감을 살린 차가운 흰 바탕 컷아웃 · 색 채움 없는 검은 단선의 손끝만 한 사람들 · 거대한 주체와 작은 사람들의 크기 대비 상호작용 · 선명한 주체 색과 무채색 바탕·선의 대비 · 같은 펜의 손글씨 두 줄과 손그림 화살표 하나
- **만들 수 있는 것:** 위아래 비교(위 사진, 아래 디자인), 좌우 비교, 디자인만, 또는 휴대폰·태블릿·PC·워치 배경화면 세트. 여러 개를 함께 고를 수 있고 비율과 픽셀도 자유입니다.
- **이런 것은 아닙니다:** 필터도 템플릿도 아닙니다. 매번 사진에서 새로 그리며, 사진 한 장이 하나의 독립된 작업입니다.

## 세 단계로 시작하기

**1. 설치.** Claude Code, Codex 등 Skills를 지원하는 에이전트에서 쓸 수 있습니다:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-371 --skill xxd-panel-371
```

설치 후 에이전트 세션을 다시 시작하세요. 이 저장소를 `git clone`한 뒤 `~/.claude/skills/xxd-panel-371` 또는 `~/.codex/skills/xxd-panel-371`에 링크해도 됩니다.

**2. 에이전트가 이미지를 생성할 수 있는지 확인.** 이 Skill에는 자체 이미지 모델이 없고, 에이전트의 이미지 생성(GPT Image 2 권장)을 사용합니다.

- Codex는 내장 이미지 생성이 켜져 있으면 바로 쓸 수 있습니다.
- Claude Code처럼 내장 이미지 생성이 없는 에이전트는 OpenAI 호환 이미지 API가 필요합니다. 5분 정도면 됩니다: [이미지 생성 설정](#이미지-생성-설정).

잘 모르겠다면 그냥 써 보세요. 생성할 수 없으면 작업을 시작하기 전에 Skill이 멈추고 알려 줍니다.

**3. 사진을 보내고 한 문장으로 말하기:**

> xxd-panel-371으로 이 사진을 3:4 위아래 비교 포스터로 만들고 한국어 제목을 붙여 줘.

요청이 충분하면 바로 생성하고, 빠진 것(레이아웃, 비율, 글자)은 보통 한두 가지만 묻습니다. 결과 PNG는 `~/Desktop/xxd/xxd-panel-371/` 아래 새 폴더에 저장됩니다.

## 잘 맞는 사진

**잘 맞아요**

- 윤곽이 또렷하고 색이 밝은 사물이나 작은 묶음: 케이크, 아이스 음료 두 잔, 화장대 소품, 산뜻한 장화
- 자세와 표정이 분명해 깔끔하게 오려 낼 수 있는 반려동물이나 인물: 혀를 내민 강아지, 잠든 아기 고양이, 커피 컵을 든 사람
- 배경이나 식탁 위가 어수선해 주변을 비우고 주체만 차가운 흰 바탕에 올리면 깔끔해지는 일상 사진

**잘 맞지 않아요**

- 넓은 풍경, 거리 전체, 많은 인파처럼 하나의 거대한 주체로 떼어 내기 어려운 사진
- 어둡고 탁하거나 윤곽이 흐려 깔끔히 오려 내기 어려운 사진, 또는 원래 배경과 공간을 살려야 하는 경우
- 작은 사람에게 색을 칠하거나, 위쪽 여백까지 낙서로 채우거나, 인쇄체 큰 제목과 긴 감상문을 넣고 싶은 경우

## 샘플

아래 이미지는 모두 이 Skill이 사진 한 장으로 만든 완성작입니다. 위아래 비교와 좌우 비교는 서로 다른 사진을 썼습니다.

### 위아래 비교: 위 사진, 아래 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 371 · 01 · 딸기 크림 케이크"><br><sub>01 · 딸기 크림 케이크</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 371 · 02 · 갓 구운 크루아상"><br><sub>02 · 갓 구운 크루아상</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 371 · 03 · 줄지은 마카롱"><br><sub>03 · 줄지은 마카롱</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 371 · 04 · 낮잠 자는 치즈 고양이"><br><sub>04 · 낮잠 자는 치즈 고양이</sub></td>
  </tr>
</table>

<details>
<summary>16장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 371 · 05 · 잔디 위의 웰시코기"><br><sub>05 · 잔디 위의 웰시코기</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 371 · 06 · 나뭇가지에 앉은 물총새"><br><sub>06 · 나뭇가지에 앉은 물총새</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 371 · 07 · 노란 고무 오리"><br><sub>07 · 노란 고무 오리</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 371 · 08 · 갈색 빈티지 가죽 트렁크"><br><sub>08 · 갈색 빈티지 가죽 트렁크</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 371 · 09 · 빈티지 법랑 다기 세트"><br><sub>09 · 빈티지 법랑 다기 세트</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 371 · 10 · 민트색 자전거"><br><sub>10 · 민트색 자전거</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 371 · 11 · 빨간 나무 보트"><br><sub>11 · 빨간 나무 보트</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 371 · 12 · 분홍 튤립 한 다발"><br><sub>12 · 분홍 튤립 한 다발</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 371 · 13 · 작은 다육식물 화분"><br><sub>13 · 작은 다육식물 화분</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 371 · 14 · 몬스테라 잎"><br><sub>14 · 몬스테라 잎</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 371 · 15 · 잔디밭의 주황색 텐트"><br><sub>15 · 잔디밭의 주황색 텐트</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 371 · 16 · 해변의 알록달록한 오두막"><br><sub>16 · 해변의 알록달록한 오두막</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 371 · 17 · 밀짚모자 쓰고 쉬는 여성"><br><sub>17 · 밀짚모자 쓰고 쉬는 여성</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 371 · 18 · 수박을 먹는 여성"><br><sub>18 · 수박을 먹는 여성</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 371 · 19 · 모래 위의 주황색 불가사리"><br><sub>19 · 모래 위의 주황색 불가사리</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 371 · 20 · 빨간 점박이 버섯"><br><sub>20 · 빨간 점박이 버섯</sub></td>
  </tr>
</table>

</details>

### 좌우 비교: 왼쪽 사진, 오른쪽 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 371 · 21 · 아이스 말차 라떼"><br><sub>21 · 아이스 말차 라떼</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 371 · 22 · 아이스크림 콘"><br><sub>22 · 아이스크림 콘</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 371 · 23 · 신선한 파인애플"><br><sub>23 · 신선한 파인애플</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 371 · 24 · 서 있는 홍학"><br><sub>24 · 서 있는 홍학</sub></td>
  </tr>
</table>

<details>
<summary>15장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 371 · 25 · 귀를 세운 흰 토끼"><br><sub>25 · 귀를 세운 흰 토끼</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 371 · 26 · 나무 위의 레서판다"><br><sub>26 · 나무 위의 레서판다</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 371 · 27 · 유리 꽃병 속 분홍 꽃"><br><sub>27 · 유리 꽃병 속 분홍 꽃</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 371 · 28 · 빨간 소화전"><br><sub>28 · 빨간 소화전</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 371 · 29 · 떠오르는 열기구"><br><sub>29 · 떠오르는 열기구</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 371 · 30 · 바다 위의 요트"><br><sub>30 · 바다 위의 요트</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 371 · 31 · 키 큰 해바라기"><br><sub>31 · 키 큰 해바라기</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 371 · 32 · 기둥 선인장"><br><sub>32 · 기둥 선인장</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 371 · 33 · 파란 수국 꽃"><br><sub>33 · 파란 수국 꽃</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 371 · 34 · 빨간색과 흰색 등대"><br><sub>34 · 빨간색과 흰색 등대</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 371 · 35 · 뾰족 지붕 오두막"><br><sub>35 · 뾰족 지붕 오두막</sub></td>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 371 · 36 · 노란 우산을 쓴 여성"><br><sub>36 · 노란 우산을 쓴 여성</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 371 · 37 · 꽃다발을 든 여성"><br><sub>37 · 꽃다발을 든 여성</sub></td>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 371 · 38 · 모래사장의 조개껍질"><br><sub>38 · 모래사장의 조개껍질</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-39.png" alt="XXD Panel 371 · 39 · 붉은 단풍나뭇가지"><br><sub>39 · 붉은 단풍나뭇가지</sub></td>
  </tr>
</table>

</details>

## 이렇게 말하면 됩니다

파라미터를 외울 필요 없이 그대로 말하세요:

| 원하는 것 | 이렇게 말하기 |
|---|---|
| 위아래 비교 | 3:4 위아래 비교로 만들어 줘 |
| 좌우 비교 | 16:9 좌우 비교, 왼쪽에 사진 |
| 디자인만 | 사진 없이 디자인만, 9:16 세로 |
| 배경화면 세트 | 휴대폰, 태블릿, PC, 워치 배경화면을 통일된 세트로 |
| 여러 비율 | 같은 사진으로 1:1, 3:4, 16:9 한 장씩 |
| 내 글자 그대로 | 제목은 「바람이 지나가는 곳」, 한 글자도 바꾸지 마 |
| 글자 없음 | 글자는 하나도 넣지 마 |
| 글자 언어 | 글자는 일본어로 |
| 폴더 전체 | 이 폴더의 사진을 전부 위아래 비교로 |
| 지난번과 같이 | 지난번 설정 그대로 |

명령줄이 편하다면 파라미터가 위와 일대일로 대응합니다:

```text
/xxd-panel-371 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale ko-KR
/xxd-panel-371 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-371 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
```

전체 파라미터는 [파라미터 목록](#파라미터-목록)에 있습니다.

## 자주 묻는 질문

**원본 사진이 꼭 들어가나요?** 아니요. "디자인만"이나 배경화면을 고르면 화면 전체가 디자인입니다.

**글자는 누가 쓰나요?** 기본적으로 이미지 모델이 사진을 보고 쓰고, 여러분은 언어만 고릅니다. 직접 쓴 글자를 주면 한 글자도 바꾸지 않고, 글자 없이도 만들 수 있습니다. 사실처럼 보이는 정보(지명, 날짜, 숫자)는 여러분이 준 것이나 사진에 보이는 것만 쓰고 지어내지 않습니다.

**마음에 들지 않으면요?** "한 장 더"라고 하세요. 이전 결과를 고치는 대신 원본 사진에서 다시 그리므로 매번 결과가 다릅니다.

**여러 장을 한꺼번에 하면 섞이지 않나요?** 섞이지 않습니다. 사진마다 따로 생성하고 다른 사진의 색, 글자, 구도를 빌리지 않습니다. 설정은 한 번만 묻습니다.

**제 사진은 어디로 가나요?** 에이전트가 쓰는 이미지 모델로만 갑니다. Skill은 다른 곳에 올리지 않고 접속 주소나 키도 표시하지 않습니다.

**다른 Panel과는 어떤 관계인가요?** XXD Panel은 번호마다 스타일이 하나씩인 독립된 모음입니다. 마음에 드는 것만 설치해도 됩니다. 사진에 맞는 스타일을 AI가 추천하게 하거나 여러 개를 비교하려면 카탈로그 [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all)을 쓰세요.

## 원본 프롬프트

이 스타일은 샤오샤오둥이 쓴 [원본 프롬프트](references/original-prompt/zh-CN.md)(중국어)만으로 정해집니다. Skill은 여러분이 고른 레이아웃, 크기, 글자 설정을 뒤에 덧붙일 뿐, 요약하거나 번역하거나 고쳐 쓰지 않습니다.

참고 번역(읽기용이며 이미지 생성에는 쓰지 않음): [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## 이미지 생성 설정

`gpt-image-2`(또는 호환 모델)를 제공하는 OpenAI 호환 API와 그 API 키가 필요합니다. 아래 방법은 별도 설정을 만들어 Codex 자체 설정에는 영향을 주지 않습니다:

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # 또는 호환 엔드포인트
env_key = "XXD_IMAGE_API_KEY"
EOF

# ~/.zshrc 또는 ~/.bashrc에 넣어 에이전트도 읽을 수 있게
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=내-키' >> ~/.zshrc
```

터미널과 에이전트를 다시 연 뒤, 이 Skill 폴더에서 한 번 확인하세요:

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true`가 나오면 성공입니다. 사용 가능 여부만 보여 주고 주소나 키는 출력하지 않습니다. Codex가 이미 호환 API로 이미지를 만들고 있다면 이 단계는 필요 없습니다.

## 파라미터 목록

| 파라미터 | 값 |
|---|---|
| `--mode` | `top-bottom` 위아래 비교 · `left-right` 좌우 비교 · `design-only` 디자인만 · `wallpaper-pack` 4종 배경화면; 여러 개 선택 가능 |
| `--size` | `auto` 추천 · `source` 사진 비율 · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · 정확한 픽셀(예 `2160x3840`); 여러 개 선택 가능 |
| `--text` | `prompt` 사진을 보고 작성 · `exact` 내 글자 그대로(`--copy "…"`와 함께) · `none` 글자 없음 |
| `--locale` | 글자 언어. 예: `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` 통일된 세트 · `independent` 네 장 각각 독립 |
| `--wallpaper-size` | 기기별 픽셀. 예: `phone=1440x3200,desktop=3840x2160` |
| `--out` | 출력 루트 변경(기본 `~/Desktop/xxd/xxd-panel-371/`) |
| `--prefs` | `last` 지난번 그대로 · `edit` 지난번에서 수정 · `new` 새로 고르기 · `off` 이번엔 기억 안 함 · `clear` 기록 삭제 |

- 값이 모두 있으면 묻지 않고, 빠진 것만 묻습니다. `photo.jpg` 대신 폴더를 주면 일괄 처리합니다.
- 조합은 한 장씩 생성합니다. 모드 2개 × 크기 3개 = 6장이며, 잘라 낸 것이 아니라 캔버스마다 구도를 새로 잡습니다.
- 비교 이미지는 정확히 50:50입니다. 보통 모델은 디자인 쪽만 그리고 스크립트가 원본 사진을 그대로 옆에 붙이므로, 경계는 가운데이고 사진은 바뀌지 않습니다.
- 파일 이름은 `source-001-street-top-bottom-3x4-1152x1536.png` 형식이며 모두 작업 폴더 하나에 평평하게 저장됩니다.
- 레이아웃, 크기, 글자 방식과 언어만 기억하고 사진, 문구, 키는 저장하지 않습니다.

<!-- xxd-readme-ads:start -->
## XXD 소개

XXD는 Xiaoxiaodong 브랜드 이름의 약자입니다. 이 프로젝트는 [@xiaoxiaodong01](https://x.com/xiaoxiaodong01)이 만들고 관리합니다.

## Xiaoxiaodong 멀티플랫폼 멤버십 · CNY 699/년

> **광고 안내:** 아래 QR 코드와 멤버십·유료 서비스 링크는 XXD의 홍보 정보입니다. 스캔이나 구매는 선택 사항이며 이 프로젝트 이용에는 영향을 주지 않습니다.

연간 멤버십 하나로 **Knowledge Planet + XXD 회원 프롬프트 라이브러리 + 모든 General Skills 멤버십**을 함께 이용할 수 있습니다. 각각 따로 구매할 필요가 없습니다.

<!-- xxd-panel-command-system:start -->

### Skills가 함께 작동하는 방식

| 등급 | 포함 내용 | 역할 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 사용 가능한 번호형 Skills를 찾고, 이미지·주제·용도에 맞춰 추천하며, 여러 스타일과 일괄 작업을 정리합니다. |
| **Soldier** | `xxd-panel-NNN` | 각 번호가 고유한 원본 프롬프트와 미학에 따라 General이 배정한 구체적인 작업을 완성합니다. |

<!-- xxd-panel-command-system:end -->

### 회원 혜택

1. **WeChat 일대일 AI 학습·프로젝트 상담**
   아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 AI 학습, 도구, 실제 프로젝트를 일대일로 상담하고 실용적인 답변과 안내를 받을 수 있습니다. 대표적인 질문은 회원 자료로 정리됩니다.
2. **계속 업데이트되는 회원 프롬프트 라이브러리**
   [XXD 회원 프롬프트 라이브러리](https://vip.xiaoxiaodong.ai/)에는 현재 약 3만 2천 개의 프롬프트가 있으며, 10만 개 이상을 목표로 계속 확장합니다.
3. **모든 General Skills와 사용 지원**
   하나의 멤버십으로 모든 General Skills를 이용하고, 사용 중 도움이 필요할 때 안내와 Q&A를 받을 수 있습니다.
4. **필요성이 높은 요청을 우선 검토**
   회원이 제안한 수요가 높고 꼭 필요한 프롬프트와 Skills는 우선 검토하고 개발합니다.

### 가입 방법

- [회원 웹사이트에서 직접 가입](https://vip.xiaoxiaodong.ai/)할 수 있습니다.
- 또는 아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 일대일 가입 지원을 받을 수 있습니다.

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Xiaoxiaodong 연락처" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## 라이선스

**비상업적 이용은 무료이며, 상업적 이용은 별도 허가가 필요합니다.** 이 프로젝트(Skill, 원본 프롬프트, 스크립트, 문서)는 [PolyForm Noncommercial 1.0.0](LICENSE)을 따릅니다. 소스는 공개되어 있지만 OSI가 정의한 오픈 소스는 아닙니다.

- **무료:** 개인 학습과 취미 창작, 내 사진으로 만든 이미지를 보관하거나 개인 계정에 공유하는 것(광고, 협찬, 상품 홍보 제외), LICENSE를 함께 제공하는 비상업적 수정과 재배포.
- **개인의 상업적 이용은 허가 필요:** 의뢰받은 유료 작업, 광고·상품 홍보 콘텐츠, 소량 굿즈 판매, 유료 강의나 커뮤니티. 대체로 협의할 수 있으며 작성자의 서면 확인을 기준으로 합니다.
- **기관 이용은 계약 필수:** 회사, 스튜디오, MCN, 브랜드 등의 모든 상업적 이용(내부 이용 포함)과 앱, 웹사이트, SaaS, API로의 통합.
- **허가하지 않음:** Skill, 프롬프트, 샘플의 재판매, 이름 변경, 재포장 배포.
- Xiaoxiaodong 멤버십에는 상업 라이선스가 포함되지 않습니다. 샘플의 원본 사진은 각 촬영자에게 권리가 있으며 효과를 보여 주기 위해서만 싣습니다.

신청하려면 Xiaoxiaodong의 WeChat을 추가하고 "상업 라이선스"라고 적어 주세요. 전체 조건과 QR 코드는 [상업 라이선스 안내](COMMERCIAL.md)(중국어·영어)에 있습니다.
