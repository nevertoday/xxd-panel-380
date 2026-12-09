<div align="center">

# XXD Panel 380｜가로줄 크레용 수첩

**사진 속 주체와 작은 물건 하나를 틀 밖으로 넘치는 크레용 낙서로 옮겨 파스텔 가로줄 위에 얹습니다.**

<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 380 · 01 · 풀밭에서 책 읽는 소녀"><br><sub>01 · 풀밭에서 책 읽는 소녀</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 380 · 02 · 조개껍데기를 든 두 손"><br><sub>02 · 조개껍데기를 든 두 손</sub></td>
  </tr>
</table>

<p align="center"><sub>위는 원본 사진, 아래는 이 스타일로 다시 그린 모습입니다.</sub></p>

## 무엇인가요

Claude Code, Codex 같은 AI 에이전트용 Skill입니다. 사진 한 장을 주면 Panel 380의 원본 프롬프트대로 완성된 PNG를 그립니다.

- **어떤 그림이 되나요:** 위쪽은 원래 사진의 자연스러운 모습을 그대로 두고, 아래쪽은 차분한 회백색 바닥 위에 사진의 주체와 물건 하나를 크고 작은 두 가지 간결한 낙서 형태로 추려 크레용 수첩 일러스트로 그려냅니다. 흔들리는 크레용 윤곽선과 군데군데 채운 검은 면을 경계가 또렷한 가는 가로줄 직사각형에 겹쳐 느슨한 선이 반듯한 줄무늬 테두리를 넘어 밖으로 뻗어 나가며, 사진의 주된 색을 맑고 연한 파스텔 톤 가로줄로 풀어내어 전체 대비를 낮추고 검은 선만으로 포인트를 줍니다. 줄무늬 직사각형은 오른쪽 아래로 치우쳐 왼쪽 위에 L자형 여백을 열어 두고, 큰 형태가 사각형의 왼쪽 위 모서리를 가로지르며 작은 물건이 맞은편 오른쪽 아래에 놓여 비대칭 균형을 이루고, 둘레에 작은 기호 몇 개가 성글게 흩어집니다. 사각형 위쪽에는 같은 크레용으로 짧은 손글씨 메모를 세 줄, 계단처럼 어긋나게 적어 사진 속 구체적인 사물이나 동작, 장소만 기록하며 감상이나 교훈은 넣지 않고 중국어를 쓸 때는 간체자를 사용합니다.
- **키워드:** 회백색 바닥과 가는 가로줄 사각형 · 흔들리는 크레용 선과 부분 검정 채움 · 틀을 넘는 큰 주체와 오른쪽 아래 소품 · 맑은 파스텔 저대비와 검은 선 강조 · 계단식 세 줄 크레용 손글씨 메모
- **만들 수 있는 것:** 위아래 비교(위 사진, 아래 디자인), 좌우 비교, 디자인만, 또는 휴대폰·태블릿·PC·워치 배경화면 세트. 여러 개를 함께 고를 수 있고 비율과 픽셀도 자유입니다.
- **이런 것은 아닙니다:** 필터도 템플릿도 아닙니다. 매번 사진에서 새로 그리며, 사진 한 장이 하나의 독립된 작업입니다.

## 세 단계로 시작하기

**1. 설치.** Claude Code, Codex 등 Skills를 지원하는 에이전트에서 쓸 수 있습니다:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-380 --skill xxd-panel-380
```

설치 후 에이전트 세션을 다시 시작하세요. 이 저장소를 `git clone`한 뒤 `~/.claude/skills/xxd-panel-380` 또는 `~/.codex/skills/xxd-panel-380`에 링크해도 됩니다.

**2. 에이전트가 이미지를 생성할 수 있는지 확인.** 이 Skill에는 자체 이미지 모델이 없고, 에이전트의 이미지 생성(GPT Image 2 권장)을 사용합니다.

- Codex는 내장 이미지 생성이 켜져 있으면 바로 쓸 수 있습니다.
- Claude Code처럼 내장 이미지 생성이 없는 에이전트는 OpenAI 호환 이미지 API가 필요합니다. 5분 정도면 됩니다: [이미지 생성 설정](#이미지-생성-설정).

잘 모르겠다면 그냥 써 보세요. 생성할 수 없으면 작업을 시작하기 전에 Skill이 멈추고 알려 줍니다.

**3. 사진을 보내고 한 문장으로 말하기:**

> xxd-panel-380으로 이 사진을 3:4 위아래 비교 포스터로 만들고 한국어 제목을 붙여 줘.

요청이 충분하면 바로 생성하고, 빠진 것(레이아웃, 비율, 글자)은 보통 한두 가지만 묻습니다. 결과 PNG는 `~/Desktop/xxd/xxd-panel-380/` 아래 새 폴더에 저장됩니다.

## 잘 맞는 사진

**잘 맞아요**

- 주체와 곁들일 물건 하나가 분명한 사진: 사과를 든 사람, 창가 방석 위의 고양이, 딥펜을 쥔 손
- 가로줄로 부드럽게 풀어내기 좋은 주된 색이 있는 일상 장면: 라일락 꽃다발, 빗방울 맺힌 창, 눈 덮인 소나무
- 가벼운 동작이나 소품이 돋보이는 순간: 우산을 쓰고 걷는 모습, 탁자 위 찻잔, 담벼락 옆 자전거

**잘 맞지 않아요**

- 사람이 많거나 요소가 가득해 하나의 주체와 소품 하나로 추리기 어려운 복잡한 장면
- 사실적인 세부 묘사, 강한 명암 대비, 어둡고 무거운 배경이나 정교한 질감을 원하는 경우
- 그림을 테두리 안에 반듯하게 가두거나, 긴 감상문과 교훈적인 문구를 넣고 싶은 경우

## 샘플

아래 이미지는 모두 이 Skill이 사진 한 장으로 만든 완성작입니다. 위아래 비교와 좌우 비교는 서로 다른 사진을 썼습니다.

### 위아래 비교: 위 사진, 아래 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 380 · 01 · 풀밭에서 책 읽는 소녀"><br><sub>01 · 풀밭에서 책 읽는 소녀</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 380 · 02 · 조개껍데기를 든 두 손"><br><sub>02 · 조개껍데기를 든 두 손</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 380 · 03 · 파란 털실을 뜨는 손"><br><sub>03 · 파란 털실을 뜨는 손</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 380 · 04 · 창틀 위의 치즈 고양이"><br><sub>04 · 창틀 위의 치즈 고양이</sub></td>
  </tr>
</table>

<details>
<summary>16장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 380 · 05 · 잔디밭의 웰시코기"><br><sub>05 · 잔디밭의 웰시코기</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 380 · 06 · 연못가의 흰 거위"><br><sub>06 · 연못가의 흰 거위</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 380 · 07 · 초록 화병의 데이지"><br><sub>07 · 초록 화병의 데이지</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 380 · 08 · 창가의 초록 화분들"><br><sub>08 · 창가의 초록 화분들</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 380 · 09 · 나뭇가지의 빨간 체리"><br><sub>09 · 나뭇가지의 빨간 체리</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 380 · 10 · 도자기 주전자와 찻잔"><br><sub>10 · 도자기 주전자와 찻잔</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 380 · 11 · 접시 위의 딸기 케이크"><br><sub>11 · 접시 위의 딸기 케이크</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 380 · 12 · 빵이 담긴 피크닉 바구니"><br><sub>12 · 빵이 담긴 피크닉 바구니</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 380 · 13 · 밀짚모자와 선글라스"><br><sub>13 · 밀짚모자와 선글라스</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 380 · 14 · 색연필과 스케치북"><br><sub>14 · 색연필과 스케치북</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 380 · 15 · 파란 벽과 나무 문"><br><sub>15 · 파란 벽과 나무 문</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 380 · 16 · 호숫가의 나무 벤치"><br><sub>16 · 호숫가의 나무 벤치</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 380 · 17 · 담벼락 옆 민트색 자전거"><br><sub>17 · 담벼락 옆 민트색 자전거</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 380 · 18 · 잔잔한 호수의 빨간 나룻배"><br><sub>18 · 잔잔한 호수의 빨간 나룻배</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 380 · 19 · 푸른 하늘과 뭉게구름"><br><sub>19 · 푸른 하늘과 뭉게구름</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 380 · 20 · 눈 덮인 소나무 가지"><br><sub>20 · 눈 덮인 소나무 가지</sub></td>
  </tr>
</table>

</details>

### 좌우 비교: 왼쪽 사진, 오른쪽 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 380 · 21 · 노란 벽 앞 파란 우산"><br><sub>21 · 노란 벽 앞 파란 우산</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 380 · 22 · 손에 든 해바라기"><br><sub>22 · 손에 든 해바라기</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 380 · 23 · 따뜻한 머그잔을 든 모습"><br><sub>23 · 따뜻한 머그잔을 든 모습</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 380 · 24 · 나뭇가지에 앉은 울새"><br><sub>24 · 나뭇가지에 앉은 울새</sub></td>
  </tr>
</table>

<details>
<summary>16장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 380 · 25 · 꽃길 위의 흰 토끼"><br><sub>25 · 꽃길 위의 흰 토끼</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 380 · 26 · 나뭇가지 위의 다람쥐"><br><sub>26 · 나뭇가지 위의 다람쥐</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 380 · 27 · 유리병에 꽂힌 튤립"><br><sub>27 · 유리병에 꽂힌 튤립</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 380 · 28 · 하얀 벽 앞 선인장"><br><sub>28 · 하얀 벽 앞 선인장</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 380 · 29 · 푸른 하늘과 분홍 벚꽃"><br><sub>29 · 푸른 하늘과 분홍 벚꽃</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 380 · 30 · 나무 탁자의 아이스 라떼"><br><sub>30 · 나무 탁자의 아이스 라떼</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 380 · 31 · 반으로 자른 라임"><br><sub>31 · 반으로 자른 라임</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 380 · 32 · 크루아상과 잼"><br><sub>32 · 크루아상과 잼</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 380 · 33 · 유리 구슬 풍경"><br><sub>33 · 유리 구슬 풍경</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 380 · 34 · 라탄 의자와 쿠션"><br><sub>34 · 라탄 의자와 쿠션</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 380 · 35 · 해안의 하얀 등대"><br><sub>35 · 해안의 하얀 등대</sub></td>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 380 · 36 · 파스텔 톤 아치문"><br><sub>36 · 파스텔 톤 아치문</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 380 · 37 · 하늘색 레트로 스쿠터"><br><sub>37 · 하늘색 레트로 스쿠터</sub></td>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 380 · 38 · 푸른 하늘의 열기구"><br><sub>38 · 푸른 하늘의 열기구</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-39.png" alt="XXD Panel 380 · 39 · 빗방울 맺힌 유리창"><br><sub>39 · 빗방울 맺힌 유리창</sub></td>
    <td width="50%"><img src="./assets/examples/sample-40.png" alt="XXD Panel 380 · 40 · 분홍 노을과 초승달"><br><sub>40 · 분홍 노을과 초승달</sub></td>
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
/xxd-panel-380 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale ko-KR
/xxd-panel-380 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-380 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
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
| `--out` | 출력 루트 변경(기본 `~/Desktop/xxd/xxd-panel-380/`) |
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
