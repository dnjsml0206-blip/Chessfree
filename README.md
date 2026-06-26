# ♟ 체스 PGN 리뷰 (Chess PGN Review)

체스 앱에서 내보낸 **PGN을 붙여넣으면 Stockfish로 한 수씩 분석**해 주는 단일 파일 웹앱입니다.
서버·빌드 과정 없이 `index.html` 하나로 동작합니다. (chess.js · Stockfish를 CDN에서 로드)

## 기능
- PGN 입력(붙여넣기 / 파일 열기) — 앞에 붙은 한글 설명 문구 등 군더더기 자동 제거
- Stockfish 브라우저 분석 (깊이 8~18 선택)
- 수 분류: 베스트 ★ / 좋음 ✓ / 부정확 ?! / 실수 ? / 블런더 ??
- 백·흑 정확도(%) (Lichess 공식 기반)
- 인터랙티브 보드: 수순 클릭·방향키 이동, 평가바, 둔 수 하이라이트, "더 나은 수" 제안
- 플레이어별 실수 집계 요약

## 실행 방법
브라우저 보안 정책상 로컬 서버로 여는 것이 가장 안정적입니다.

```bash
# 저장소 폴더에서
python -m http.server 8123
```
그 후 브라우저에서 http://localhost:8123 접속.

> `index.html`을 더블클릭(`file://`)으로 열면 Stockfish 엔진 로딩이 막힐 수 있습니다.

## 사용법
1. 체스 앱(Chess.com 등)에서 게임의 PGN을 복사
2. 입력창에 붙여넣기 (자동으로 불러와짐)
3. **분석 시작** 클릭

## 구조
- **규칙/파싱**: [chess.js](https://github.com/jhlywa/chess.js)
- **평가 엔진**: [Stockfish](https://stockfishchess.org/) (Web Worker, UCI 프로토콜)
- **리뷰 로직**: centipawn loss 계산 → 등급 분류 → 정확도 환산 (앱 자체 구현)

데이터는 전부 메모리에만 있으며 저장되지 않습니다(새로고침 시 초기화).
