# 부부 8체질 빠른 조회

김영상(목양)·김혜인(토양) 부부 전용 PWA. 단일 HTML.

## 로컬 확인

```
cd C:/Users/user/Projects/couple-health
npx serve .
```

또는 그냥 `index.html`을 브라우저로 열기.

## Vercel 배포

```
cd C:/Users/user/Projects/couple-health
vercel
```

처음 배포 시 프로젝트 이름·계정 선택. 이후 `vercel --prod`로 프로덕션 배포.

배포 URL이 곧 부부 전용 앱 URL. 검색엔진 색인 차단(robots noindex)되어 있어 URL 모르면 못 들어옴.

## 모바일 PWA 설치

1. 배포 URL을 사파리/크롬으로 열기
2. "홈 화면에 추가"
3. 일반 앱처럼 사용

## 데이터

기기별 localStorage에 보관. 영상님 폰과 혜인님 폰의 즐겨찾기·메모는 각자 저장됨.

부부 데이터 동기화 필요하면 Firebase·Supabase 등 백엔드 붙이는 별도 작업 필요.

## 구성

- `index.html` — v7 본체 (음식·외식·레시피·약·운동·생활·증상·계절별 244항목)
- `vercel.json` — Vercel 호스팅 설정 (검색엔진 차단 포함)
- `README.md` — 이 문서

## 출처

- 음식·영양제: ecmed.org 2023.10.11
- 운동·생활·레시피·증상: 권도원 박사 자료 일반 공개분
- "확인 필요" 항목은 8체질 전문의 진료 시 재확인 권장
- 의료 조언 아니며, 담당 한의사 처방지 최우선
