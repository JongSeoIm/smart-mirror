# Smart Mirror

> Raspberry Pi와 MagicMirror를 활용해 거울을 보면서 생활 정보를 확인하고 음성으로 일부 기능을 제어하도록 구성한 IoT 팀 프로젝트

<p align="center">
  <img src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/MagicMirror%C2%B2-000000?style=flat-square" alt="MagicMirror">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Google_Assistant-4285F4?style=flat-square&logo=googleassistant&logoColor=white" alt="Google Assistant">
  <img src="https://img.shields.io/badge/Spotify-1DB954?style=flat-square&logo=spotify&logoColor=white" alt="Spotify">
</p>

> 이 저장소는 3인 팀 설계 프로젝트를 공개 포트폴리오 형태로 정리하는 작업 공간입니다.
> 현재 원본 실행 코드와 실제 설정 파일은 확보되지 않아, 재현 가능한 코드 저장소가 아닌 프로젝트 기록과 공개용 설정 템플릿을 제공합니다.

- 진행 기간: 2024년 1학기
- 참여 인원: 3명

![Smart Mirror 최종 시연 화면](assets/smart-mirror-demo-redacted.png)

> 2024년 최종 시연 당시 촬영한 스마트 미러 화면입니다. 개인 일정과 콘텐츠 정보는 공개용 이미지에서 가렸습니다.

## 문제와 목적

날씨, 일정, 뉴스처럼 준비 중에 자주 확인하는 정보는 보통 스마트폰이나 PC를 별도로 열어야 합니다. 이 프로젝트는 일상적으로 사용하는 거울 화면에 정보를 함께 표시하고, 음성으로 일부 기능을 호출할 수 있는 스마트 미러를 구성하는 것을 목표로 했습니다.

## 프로젝트 진행

### 역설계 · 단기 분석 및 재현

선배 팀의 Google Assistant 기반 IoT 프로젝트를 제한된 기간에 분석·재현했습니다. Raspberry Pi 환경 설정, 센서·입출력 장치 연결, 음성 인터페이스와 API 연동 방식을 학습하기 위한 단계였습니다.

선배 팀의 원본 코드·발표자료·매뉴얼은 이 저장소에 포함하지 않으며, 역설계 결과를 팀의 재설계 결과로 표현하지 않습니다.

### 재설계 · Smart Mirror 구현

역설계 경험을 바탕으로 팀이 스마트 미러의 요구사항과 기능 구성을 새로 정의해 수개월간 구현했습니다. 아래 내용은 최종 발표·보고 자료에서 확인한 재설계 범위입니다.

## 시스템 구조

| 구성 요소 | 역할 | 확인된 구성 |
| --- | --- | --- |
| 화면 플랫폼 | 정보를 표시하는 미러 UI 구성 | Raspberry Pi 4, MagicMirror, 7인치 터치스크린 |
| 외관 | 화면을 거울처럼 보이게 하는 구조물 | 하프 미러 필름, 액자, 아크릴판 |
| 생활 정보 | 시간·일정·뉴스·환경 정보 표시 | 시계, Google Calendar, RSS, 날씨·미세먼지 모듈 |
| 음성·음악 | 음성 명령과 음악 재생 구성 | USB 마이크·스피커, Google Assistant, Spotify |
| 외부 서비스 | 사용자 정보와 환경 데이터 연결 | Google Calendar, Google Photos, OpenWeather, Air Quality API |

## 핵심 기능과 확인 가능한 결과

### 정보 표시

현재 시각과 날짜, 사용자 일정, 뉴스 RSS, 날씨와 미세먼지 정보를 미러 화면에 표시하도록 구성했습니다. 발표 자료에는 사진·웹 뷰어를 포함한 화면 확장 기능도 제시되어 있습니다.

### 음성 인터페이스와 음악 재생

Google Assistant 모듈을 이용해 음성 명령을 처리하고, Spotify 모듈을 이용한 음악 재생을 구성했습니다. 이를 위해 USB 마이크와 스피커의 입력·출력 장치를 Raspberry Pi에서 설정했습니다.

### 하드웨어 조립

Raspberry Pi 4, 7인치 터치스크린, USB 마이크·스피커, 하프 미러 필름과 프레임을 조합해 스마트 미러 형태의 결과물을 제작했습니다.

## 실제 시연 화면

아래 이미지는 2024년 최종 발표자료에 포함된 시연 영상의 대표 프레임입니다. 개인 일정과 음악·뉴스 콘텐츠는 공개용 이미지에서 가렸습니다.

| 음악 재생 | 날씨 조회 | 음성 대화 |
| --- | --- | --- |
| ![음악 재생 시연](assets/demo-music-playback-redacted.png) | ![날씨 조회 시연](assets/demo-weather-query-redacted.png) | ![음성 대화 시연](assets/demo-voice-assistant-redacted.png) |

## 내가 담당한 역할

최종 발표자료와 API·입출력 장치 설정 문서를 기준으로, 이시연의 담당 범위는 다음과 같습니다.

- Google Calendar, 날씨, 미세먼지 API 설정 조사·연동
- Google Assistant 및 Spotify 연동에 필요한 API 설정 지원
- USB 마이크·스피커 인식 확인과 ALSA 입출력 설정

최종 결과물은 팀의 공동 산출물입니다. 위 목록은 팀 전체 기능을 개인 성과로 표현하지 않고, 문서로 확인되는 담당 범위만 구분한 것입니다.

## 포트폴리오 정리 범위

프로젝트 종료 당시의 수업 산출물은 비공개 아카이브에 보존합니다. 공개 저장소에는 다음 항목만 선별해 추가합니다.

- 직접 작성한 코드와 비밀값을 제거한 설정 예시
- 팀의 동의를 받고 개인정보가 없는 하드웨어·UI 사진
- 개인 정보와 제3자 자료를 제거한 보고서 발췌본 또는 시연 영상 링크

공개 가능·제외 자료의 상세 기준은 [공개 산출물 선별 기준](docs/ARTIFACTS.md)에서 확인할 수 있습니다.

## 실행·재현 방법

현재는 원본 코드, 정확한 MagicMirror·모듈 버전, 실제 `config.js`를 확보하지 못해 이 저장소만으로 실행을 재현할 수 없습니다.

원본 프로젝트 폴더를 확보한 뒤에는 다음 순서로 공개용 재현 범위를 구성합니다.

1. 실제 `config.js`에서 API 키, OAuth JSON 경로, 토큰, 비공개 iCal URL과 계정 정보를 제거합니다.
2. 정리한 설정을 [`config/config.js.example`](config/config.js.example)에 반영합니다.
3. 직접 수정한 레시피·스크립트와 사용 모듈·버전을 추가합니다.
4. Raspberry Pi에서 실제 실행을 확인한 뒤 설치·실행 명령과 검증 결과를 기록합니다.

## 제한 사항과 출처

- 원본 코드와 실제 실행 환경이 아직 없어 현재 공개 파일만으로는 기능을 독립적으로 재현하거나 재검증할 수 없습니다.
- 외부 API와 계정 기반 서비스는 2024년 당시의 설정·정책에 의존했으므로, 현재 사용 가능 여부는 별도 검증이 필요합니다.
- API 키, OAuth 자격 증명, 액세스 토큰, 비공개 iCal URL, Spotify 계정 정보는 저장소에 포함하지 않습니다.
- 역설계 단계에서 참고한 선배 팀의 자료는 출처와 재사용 권한을 확인하기 전 공개하지 않습니다.
- [MagicMirror²](https://github.com/MagicMirrorOrg/MagicMirror) 및 서드파티 모듈은 각 원 저장소의 라이선스와 설치 안내를 따릅니다.
