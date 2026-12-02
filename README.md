# 블록런 파크 (Block Run Park)

브라우저에서 바로 하는 블록 캐릭터 장애물 코스 게임이에요. 용암을 피해 깃발까지 달리고, 막히면 블록을 직접 쌓아 길을 만들 수 있어요.

플레이: https://block-park.stanleetam-lab.workers.dev

## 조작

| 키 | 동작 |
|---|---|
| W A S D, 방향키 | 이동 |
| Space | 점프 |
| 마우스 끌기, Q E | 시점 돌리기 (휠로 거리) |
| B | 블록 모드: 클릭 쌓기, Shift+클릭 지우기 |
| R | 마지막 체크포인트로 |

휴대폰에서는 왼쪽 아래 조이스틱, 점프, 블록 버튼으로 해요.

## 구성

- `public/index.html` 한 파일. Three.js(0.160, jsDelivr)만 불러와요.
- 코스: 계단 점프, 용암 징검다리, 외나무다리, 오르막 탑, 하늘 점프 다섯 구간과 체크포인트 두 곳, 코인 10개.
- 서버 없음, 저장 없음.

## 로컬 실행

```bash
python3 -m http.server 8000 -d public
```

## 배포 (Cloudflare Workers 정적 자산)

```bash
npx wrangler deploy --assets ./public --name block-park --compatibility-date 2026-12-01
```

MIT 라이선스.
