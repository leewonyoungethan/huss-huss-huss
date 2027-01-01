# 우리 마을은

빈 만화 칸에 장면과 인물을 놓아 "우리 마을은 ○○임" 이야기를 만드는 3D 게임. 후스 후스 후스 마을을 포함해 마을 9곳, 이야기 32개가 있고, 주민·표정·대사·자막까지 내 맘대로 만들어 쇼츠처럼 재생할 수 있습니다.

## 실행

빌드 과정이 없습니다. 정적 서버로 폴더를 열면 됩니다.

```bash
python3 -m http.server
```

브라우저에서 `http://localhost:8000` 접속.

## 구성

- `engine.js` 이야기 규칙 계산
- `levels.js` 마을과 이야기 목록 (`node test.js` 로 모두 풀리는지 검증)
- `art3d.js` three.js 3D 그림 · `art.js` 말풍선과 3D가 안 될 때의 SVG 그림
- `sound.js` 합성 소리 · `game.js` 화면과 조작
- `vendor/` three.js (MIT)
