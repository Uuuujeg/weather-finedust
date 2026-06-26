# 웨더에어

![project-weather](https://github.com/user-attachments/assets/da724ce9-6286-44bc-a991-d4644cfc1f26)

세계 날씨 조회 및 위치 기반 미세먼지 정보 서비스

- 1인 개발
- 기간: 2023.12 - 2024.02
- 배포 사이트: [사이트](https://weather-finedust.vercel.app)
- 기술: ```React``` ```styled-components``` ```Express``` ```Zustand```

## :mag_right: 개발 내용
- Open API를 활용한 날씨 및 미세먼지 데이터 연동
- Zustand를 활용해 날씨와 대기질 데이터를 전역 상태로 관리
- Flexbox, Grid, 미디어 쿼리 기반 반응형 UI 구현
- react-router-dom을 활용한 페이지 라우팅 및 NavLink 기반 활성 메뉴 스타일링 적용

### :point_right: 세계 날씨
- 세계 도시명을 영문으로 검색하여 실시간 날씨 정보 조회
### :point_right: 위치 기반 미세먼지
- 현재 위치 기반 미세먼지 및 대기질 정보 조회
- 대기질 정보를 이모지·색상·메시지로 시각화

### :rotating_light: 트러블 슈팅
```문제점```
- API 키가 클라이언트에 포함되어 브라우저 개발자 도구에서 노출되는 문제 발생

```해결 방법```
- Express 서버를 구축하여 API 요청을 서버에서 처리하도록 구조 개선
- API 키를 서버 환경 변수로 관리하여 클라이언트 노출 문제 해결
// test redeploy