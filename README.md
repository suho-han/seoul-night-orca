<p align="center"><img src="images/icon.png" width="128" alt="Seoul Night 로고"></p>

# Seoul Night for Orca

서울의 밤을 담은 Orca 다크 테마입니다. 앱, 코드, 터미널 색이 함께 바뀝니다.

<p align="center">
  <a href="https://orca.dev/plugins/suho-han.seoul-night?catalog=community"><img src="images/download-in-orca.svg" height="92" alt="Download this theme in Orca"></a>
</p>

![Seoul Night](images/cover.png)

## 설치

Orca 1.4.246 이상이 필요합니다.

1. **Settings → Plugins**에서 **Seoul Night**을 검색해 설치합니다.
2. **Settings → Appearance**에서 Dark 테마와 터미널 색을 **Seoul Night**으로 고릅니다.

직접 고쳐 쓰려면 저장소를 받아 개발용으로 불러옵니다.

```bash
git clone https://github.com/suho-han/seoul-night-orca.git
orca plugin dev load ./seoul-night-orca
```

## 추천 글꼴

한글과 영문이 섞인 화면에 잘 어울리는 조합입니다. 테마에는 글꼴이 들어 있지 않아 따로 설치하고 골라야 합니다. 아래 미리보기는 다른 글꼴로 찍은 화면입니다.

| 자리 | 글꼴 | 고르는 곳 (Settings → Appearance) |
| --- | --- | --- |
| 인터페이스 | [Pretendard GOV](https://github.com/orioncactus/pretendard/releases) | Interface font |
| 터미널, 에디터 | [Monoplex CJK Nerd Font](https://github.com/y-kim/monoplex/releases) | Terminal → Font family |

에디터는 기본적으로 터미널 글꼴을 따라갑니다.

## 미리보기

![편집기와 터미널](images/workspace.png)

![Python 딥러닝 예시 코드](images/code.png)

![변경 비교](images/diff.png)

## 팔레트

서울대표색 10을 어두운 화면에 맞게 밝힌 색입니다. 서울시 공식 색값은 아닙니다.

| 이름 | 색 | 쓰임 |
| --- | --- | --- |
| 기와진회색 | `#11151e` | 바탕 |
| 삼베연미색 | `#ebe6da` | 본문, 변수 |
| 한강은백색 | `#b9c2d2` | 연산자, 구두점 |
| 돌담회색 | `#8b96ad` | 주석 |
| 단청빨간색 | `#f5837a` | 키워드, 제목 |
| 남산초록색 | `#92d48f` | 문자열 |
| 서울하늘색 | `#78bbf7` | 함수, 링크, 커서 |
| 은행노란색 | `#f0ca6b` | 숫자, 상수 |
| 꽃담황토색 | `#e8aa72` | 매개변수 |
| 고궁갈색 | `#cfa988` | 매크로, 문서 태그 |
| 단청 옥색 | `#6fd3c0` | 타입, 클래스 |
| 스카이코랄 | `#f9a48f` | `this`/`self`, HTML 태그 |
| 네온 보라 | `#b9a5f7` | `true`/`null`, 데코레이터 |
| 벚꽃 분홍 | `#f59cc3` | 이스케이프, 정규식 |

## 라이선스

MIT
