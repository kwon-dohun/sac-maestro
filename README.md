# 2026 유니버설발레단 〈호두까기인형〉 — 세종문화회관 대극장 (공연 감상 버전)

Three.js + SpessaSynth(SoundFont MIDI) 기반의 3D 발레 공연 시뮬레이터입니다.

## 주요 특징
- **세종문화회관 대극장 무대 & 오케스트라 피트**: 마를리 무광 바닥, 붐 사이드 라이트, 좌석별 시점(VIP/R/S/A/B/OP/무대 눈높이), 오페라글라스(2.2x), 디렉터 컷(`[D]`)
- **결정론 안무 & 발레 물리**: 곡 시간(`masterTime`) 순수 함수 동선(`Choreography.ts`), 군무 대형(`Formations.ts`), 포물선 점프 물리(`JumpPhysics.ts`), 스폿팅·에폴망·턴아웃 보정(`BalletPose.ts`), 클래식/로맨틱 튀튀 물리(`TutuPhysics.ts`)
- **실시간 해설 & 박수**: 구간별 발레 기교 해설 자막 및 박수(`[Space]`)

## 실행 및 검증
```bash
npm install
npm run dev      # 로컬 개발 서버
npm run build    # 타입체크 + 프로덕션 빌드
```
- 동선/점프/루프 검증: `npx tsx scripts/check-formations.ts`, `scripts/check-jump.ts`, `scripts/check-loop.ts`
- 배포 URL: https://sac-maestro-gh.vercel.app
