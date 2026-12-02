<p align="center">
  <img src="icons/icon-192.png" alt="Cosmic Scale 3D Icon" width="96" height="96" />
</p>

<h1 align="center">Cosmic Scale 3D</h1>

<p align="center">
  알려진 31개의 별과 행성을 <strong>WebGL 3D 1:1 실측 비율</strong>로 배치해 비교하는 인터랙티브 우주 스케일 서비스
</p>

<p align="center">
  <a href="https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fknoxxr%2Fcosmic-scale-3d">
    <img src="https://vercel.com/button" alt="Deploy with Vercel" />
  </a>
</p>

---

## 스크린샷 (Screenshots)

### 1. 태양계 8행성 1:1 실측 비교 (나란히 배치 & 바닥 지름 링)
![태양계 8행성 3D 비교](screenshots/01-solar-system.png)

### 2. 거대 항성 열전 — 집중 보기 (Theater Mode)
![거대 항성 열전 3D](screenshots/02-giant-stars-theater.png)

### 3. 겹쳐보기 단면 비교 (태양 내부의 목성과 지구)
![겹쳐보기 단면 비교](screenshots/03-nested-comparison.png)

### 4. 연속 우주 스케일 여행 & 시네마틱 카메라워킹
![연속 스케일 여행 카메라워킹](screenshots/04-scale-ladder-flight.png)

### 5. 암석 행성·위성 다중 겹쳐보기 (지구 내부의 화성·가니메데·수성·달·명왕성·세레스)
![암석 행성·위성 다중 겹쳐보기](screenshots/05-earth-closeup.png)

---

## 주요 기능

- **31개 천체 카탈로그**: 세레스(`939 km`)부터 스티븐슨 2-18(`29.94억 km`)까지 약 320만 배 스케일 범위 지원
- **비교 스테이지 (Compare Stage)**:
  - **나란히 비교 (Lineup)**: 선택한 천체(최대 10개)를 1:1 실측 비율로 배치, 바닥 정렬 / 중심 정렬 지원
  - **겹쳐보기 단면 비교 (Nested)**: 동심원 반투명 껍질로 부피와 지름 차이를 직관적으로 확인
  - **추천 프리셋 6종**: 태양계 8행성, 지구→목성→태양, 거대 항성 열전, 시리우스 B의 충격, 암석·위성 비교, 외계행성 vs 왜성
- **상대크기 리빌 카메라워킹**: `다음(▶)` / `이전(◀)` 전환 시 광각 투샷 풀백 → 슬로모션 정점 스윕 → 히어로 안착의 3단계 카메라 연출
- **연속 우주 스케일 여행 (Scale Ladder & Auto Tour)**: 세레스부터 스티븐슨 2-18까지 연속 돌리 플라이트, 마일스톤 점프, 배속 투어 지원
- **순수 WebGL + GLSL 프로시저럴 셰이더**: 은하수 성운 스카이박스, 지구 야간 도시 불빛, 토성·천왕성 고리 및 행성 그림자, 목성 대적점, 항성 플라즈마 대류 및 코로나 글로우

## 프로젝트 구조

```text
cosmic-scale-3d/
├── index.html          # 단독 실행형 WebGL 3D 애플리케이션
├── manifest.json       # PWA 웹 앱 매니페스트
├── favicon.ico         # 멀티 해상도 파비콘 (16/32/48px)
├── vercel.json         # Vercel 정적 배포 설정
├── icons/              # 앱 아이콘 (PNG 512/192/64, Apple Touch 180, SVG)
└── screenshots/        # 서비스 스크린샷 5종
```

## 배포 및 실행

- **Vercel 원클릭 배포**: 상단 **Deploy with Vercel** 버튼 클릭 또는 `npx vercel --prod`
- **로컬 실행**: `python3 -m http.server 8080`
