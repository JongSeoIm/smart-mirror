# Smart Mirror

> Raspberry Pi와 MagicMirror를 활용해 거울을 보면서 생활 정보를 확인하고 음성으로 일부 기능을 제어하도록 구성한 IoT 팀 프로젝트

<p align="center">
  <img src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/MagicMirror%C2%B2-000000?style=flat-square" alt="MagicMirror">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Google_Assistant-4285F4?style=flat-square&logo=googleassistant&logoColor=white" alt="Google Assistant">
  <img src="https://img.shields.io/badge/Spotify-1DB954?style=flat-square&logo=spotify&logoColor=white" alt="Spotify">
</p>

- 진행 기간: 2024.03 – 2024.06
- 참여 인원: 3명

## 문제와 목적

날씨, 일정, 뉴스처럼 준비 중에 확인하는 정보는 보통 스마트폰이나 PC를 별도로 열어야 합니다. 이 프로젝트는 일상적으로 사용하는 거울 화면에 정보를 함께 표시하고, 음성으로 일부 기능을 호출할 수 있는 스마트 미러를 구성하는 것을 목표로 했습니다.

## 프로젝트 진행

<table align="center">
  <thead>
    <tr><th width="240">단계</th><th width="960">내용</th></tr>
  </thead>
  <tbody>
    <tr><td><b>역설계&nbsp;·&nbsp;분석과&nbsp;재현</b></td><td>선배 팀의 Google Assistant 기반 IoT 프로젝트를 제한된 기간에 분석·재현했습니다.<br>Raspberry Pi 설정, 입출력 장치 연결, 음성 인터페이스와 API 연동을 익히는 단계였습니다.<br>선배 팀의 원본 코드·발표자료·매뉴얼은 저장소에 포함하지 않습니다.</td></tr>
    <tr><td><b>재설계&nbsp;·&nbsp;Smart&nbsp;Mirror&nbsp;구현</b></td><td>역설계 경험을 바탕으로 요구사항과 기능 구성을 새로 정의해 구현했습니다.<br>아래 내용은 최종 발표·보고 자료에서 확인한 재설계 범위입니다.</td></tr>
  </tbody>
</table>

## 시스템 구조

<table align="center">
  <thead>
    <tr><th width="200">구성 요소</th><th width="450">역할</th><th width="550">구성</th></tr>
  </thead>
  <tbody>
    <tr><td>화면 플랫폼</td><td>정보를 표시하는 미러 UI 구성</td><td>Raspberry Pi 4, MagicMirror, 7인치 터치스크린</td></tr>
    <tr><td>외관</td><td>화면을 거울처럼 보이는 구조물</td><td>하프 미러 필름, 액자, 아크릴판</td></tr>
    <tr><td>생활 정보</td><td>시간·일정·뉴스·환경 정보 표시</td><td>시계, Google Calendar, RSS, 날씨·미세먼지 모듈</td></tr>
    <tr><td>음성·음악</td><td>음성 명령과 음악 재생 구성</td><td>USB 마이크·스피커, Google Assistant, Spotify</td></tr>
    <tr><td>외부 서비스</td><td>사용자 정보와 환경 데이터 연결</td><td>Google Calendar, OpenWeather, Air Quality API</td></tr>
  </tbody>
</table>

## 핵심 기능

**정보 표시**
- 현재 시각과 날짜, 사용자 일정, 뉴스 RSS, 날씨와 미세먼지 정보를 미러 화면에 표시했습니다.
- 발표 자료에는 사진·웹 뷰어를 포함한 화면 확장 기능도 제시되어 있습니다.

**음성 명령과 음악 재생**
- Google Assistant 모듈로 음성 명령을 처리하고, Spotify 모듈로 음악 재생을 구성했습니다.
- 이를 위해 USB 마이크와 스피커를 Raspberry Pi에서 입출력 장치로 설정했습니다.

**하드웨어 조립**
- Raspberry Pi 4, 7인치 터치스크린, 마이크·스피커, 하프 미러 필름과 프레임으로 제작했습니다.

## 실제 시연 화면

아래 이미지는 2024년 최종 발표자료에 포함된 시연 영상의 대표 프레임이며, 개인 일정과 콘텐츠 정보는 가렸습니다.

<table align="center">
  <thead>
    <tr><th width="400">음악 재생</th><th width="400">날씨 조회</th><th width="400">음성 대화</th></tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="assets/demo-music-playback-redacted.png" alt="음악 재생 시연" width="100%"></td>
      <td align="center"><img src="assets/demo-weather-query-redacted.png" alt="날씨 조회 시연" width="100%"></td>
      <td align="center"><img src="assets/demo-voice-assistant-redacted.png" alt="음성 대화 시연" width="100%"></td>
    </tr>
  </tbody>
</table>

## 내가 담당한 역할

- 라즈베리파이 OS·네트워크 설정과 USB 마이크·스피커(ALSA) 입출력 설정
- MagicMirror 모듈 배치와 설정(`config.js`)
- Google Calendar·날씨·미세먼지 API 연동, Google Assistant·Spotify 연동 설정 지원
- 설치 매뉴얼 작성

## 제한 사항과 출처

- 외부 API와 계정 기반 서비스는 2024년 당시의 설정·정책에 의존했으므로, 현재 사용 가능 여부는 별도 검증이 필요합니다.
- API 키, OAuth 자격 증명, 액세스 토큰, 비공개 iCal URL, Spotify 계정 정보는 저장소에 포함하지 않습니다.
- 역설계 단계에서 참고한 선배 팀의 자료는 출처와 재사용 권한을 확인하기 전 공개하지 않습니다.
- 원본 수업 산출물은 비공개로 보관하며, 공개 자료 선별 기준은 [docs/ARTIFACTS.md](docs/ARTIFACTS.md)를 따릅니다.
- [MagicMirror²](https://github.com/MagicMirrorOrg/MagicMirror) 및 서드파티 모듈은 각 원 저장소의 라이선스와 설치 안내를 따릅니다.

---

© 2024 Smart Mirror 프로젝트 참여자. All rights reserved. 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
