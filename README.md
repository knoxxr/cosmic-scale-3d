# Cosmic Scale 3D — 알려진 별과 행성 3D 크기 비교 서비스

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fknoxxr%2Fcosmic-scale-3d)

알려진 31개의 위성·왜행성·암석 행성·외계행성·가스 행성·백색왜성·주계열성·적색/청색 초거성·극대거성을 **WebGL 3D 공간에 1:1 실측 비율**로 배치하여 비교하는 인터랙티브 웹 서비스입니다.

## 주요 기능

- **31개 천체 카탈로그**: 세레스(`939 km`)부터 스티븐슨 2-18(`29.94억 km`)까지 약 320만 배 스케일 범위 지원
- **비교 스테이지 (Compare Stage)**:
  - **나란히 비교 (Lineup)**: 선택한 천체(최대 10개)를 1:1 실측 비율로 배치, 바닥 정렬 / 중심 정렬 지원
  - **겹쳐보기 단면 비교 (Nested)**: 동심원 반투명 껍질로 부피와 지름 차이를 직관적으로 확인
  - **추천 프리셋 6종**: 태양계 8행성, 지구→목성→태양, 거대 항성 열전, 시리우스 B의 충격, 암석·위성 비교, 외계행성 vs 왜성
- **연속 우주 스케일 여행 (Scale Ladder & Auto Tour)**:
  - 세레스부터 스티븐슨 2-18까지 로그 스케일 줌 전환으로 연속 탐색 및 자동 투어 재생
- **실시간 3D 프로시저럴 WebGL 셰이더**:
  - 외부 3D 라이브러리 없이 순수 WebGL + GLSL로 구현한 행성 대륙/바다/구름/대기 산란, 목성 대적점, 토성·천왕성 고리 및 행성 그림자, 항성 플라즈마 대류 및 코로나 글로우
- **실시간 비율 & 광속 통과 계산기**:
  - 임의의 기준 천체 대비 지름·표면적·부피 배수 및 빛이 지름을 통과하는 시간 자동 계산

## Vercel 배포

상단의 **Deploy with Vercel** 버튼을 클릭하거나, [Vercel New Project](https://vercel.com/new/import?s=https://github.com/knoxxr/cosmic-scale-3d)에서 `knoxxr/cosmic-scale-3d` 저장소를 선택해 바로 배포할 수 있습니다. (별도 빌드 설정 없이 정적 사이트로 즉시 배포됩니다.)

또는 Vercel CLI로 배포:

```bash
npx vercel --prod
```

## 로컬 실행

```bash
python3 -m http.server 8080
```
