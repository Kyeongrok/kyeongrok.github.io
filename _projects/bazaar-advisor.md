---
title: 더 바자르 헬퍼
tagline: The Bazaar에서 지금 무엇을 고르면 좋을지 알려 주는 추천 도구
repository: Kyeongrok/the-bazaar-helper
banner: /assets/images/bazaar-advisor.jpg
banner_position: center top
order: 4
downloads:
  - match: '^BazaarHelper-win-Setup\.exe$'
    label: ⬇ 설치하기
    sub: 설치판 · 자동 업데이트 (권장)
    primary: true
  - match: '^BazaarAdvisor-v[\d.]+-win-x64\.exe$'
    label: 단일 실행 파일
    sub: 설치 없이 바로 실행
---

## 소개

**The Bazaar**를 하는 동안 지금 상점과 선택지에서 무엇을 고르면 좋을지 알려 주는 Windows 앱입니다.
게임 안 플러그인이 현재 상황을 앱에 넘기면, 빌드 가이드와 전투 계산을 바탕으로 추천합니다.

<img class="screenshot" src="{{ '/assets/images/bazaar-advisor.jpg' | relative_url }}" alt="더 바자르 헬퍼 실행 화면">

## 기능

- **상점 · 스킬 · 이벤트 추천** — 지금 고를 수 있는 것에 순위를 매기고 이유를 표시
- **목표 빌드 판단** — 가진 카드로 어느 빌드가 유력한지, 핵심 아이템이 얼마나 모였는지 표시
- **배치 추천과 전투 시뮬레이션** — 카드 데이터로 전투를 계산해 더 나은 배치를 제안
- **패배 회고** — 진 전투에서 이길 수 있었던 조합이 있었는지 확인
- **게임 안 단축키** — 키 한 번으로 선택지나 추천 1순위 고르기
- **화면 언어** — 한국어, 영어

빌드 가이드는 **Mak**과 **Karnok** 두 영웅의 5종씩 들어 있습니다.

## 설치 방법

1. [BepInEx 5](https://github.com/BepInEx/BepInEx/releases)를 The Bazaar 게임 폴더에 설치합니다.
2. 설치판이나 단일 실행 파일을 내려받아 실행합니다.
3. 게임을 끈 상태에서 왼쪽 위 ⚙ → **플러그인 설치**를 누릅니다.
4. 게임을 켜고 런을 시작하면 추천이 나옵니다.

## 주의

- 개인이 만든 비공식 도구이며 게임 제작사와 관련이 없습니다.
- 게임 안 단축키와 버튼은 누를 때마다 플러그인이 카드를 대신 고르고 삽니다. 게임 이용 약관에 어긋날 수 있으니 확인하고 사용해 주세요.

## 필요 환경

- Windows 10 / 11 (64비트)
- The Bazaar (Steam)
- BepInEx 5
