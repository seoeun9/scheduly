# 스케줄리 (Scheduly)

<img src="./src/assets/icon.png" alt="스케줄리 앱 아이콘" width="96" />

오늘 할 일과 반복되는 루틴을 날짜별로 정리하는 앱입니다. 해야 할 일을 적고 색과 아이콘을 골라 커스터마이징 할 수 있습니다.
기존 일정 관리 앱들의 복잡한 UI를 덜어내고, 캘린더/To-do/루틴 등 여러 기능을 한 데 모으고자 시작한 프로젝트입니다.  

[App Store에서 다운로드](https://apps.apple.com/kr/app/%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A6%AC-scheduly/id6798095601) · [Google Play에서 다운로드](https://play.google.com/store/apps/details?id=com.scheduly)

## 이렇게 쓸 수 있어요

**오늘 할 일 정리**  
날짜를 고르고 할 일을 추가합니다. 일을 마쳤다면 완료로 표시하고, 순서를 바꾸거나 다음 날로 미룰 수 있습니다.

**반복되는 일은 루틴으로**  
운동, 공부처럼 꾸준히 할 일은 매일/매주/매월 반복되도록 설정할 수 있습니다. 시작일과 종료일, 반복할 요일이나 날짜도 정할 수 있습니다.

**내가 보기 편한 화면으로**  
할 일마다 색과 아이콘을 고를 수 있습니다. 라이트/다크 테마도 지원합니다.

**남은 일을 잊지 않도록**  
설정에서 원하는 리마인드 시간을 고르면 아직 완료하지 않은 할 일을 알림으로 확인할 수 있습니다. 알림을 받으려면 기기 알림 권한이 필요합니다.

## 개발 환경

React Native와 Expo로 만든 iOS/Android 앱입니다. 화면 이동에는 React Navigation, 앱 안의 상태와 기기 저장에는 Zustand를 사용합니다.

```bash
npm ci
npm start
```
추후 로그인 및 일정 저장을 위한 백엔드를 구현 예정입니다.

## 기술 스택

`React Native` · `Expo` · `TypeScript` · `Zustand` · `React Navigation`

## 프로젝트 구조

```text
src/screens/       앱 화면들
src/components/    공통 UI 컴포넌트
src/stores/        상태 관리
src/navigation/    탭과 화면 이동 관리
src/utils/         반복적으로 사용되는 함수
```
## 미리보기

<img src="./src/assets/images/scheduly_preview.png" alt="스케줄리 미리보기" width="1000" />
