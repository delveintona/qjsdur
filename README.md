# 한·영·중 동시통역 (Trilingual Interpreter)

한국어 · English · 中文 실시간 동시통역 웹앱. 브라우저 음성 인식(Web Speech API)으로 말을 받아 Claude Haiku로 나머지 두 언어로 즉시 번역해 3분할 화면에 보여줍니다.

- 말하는 언어 선택(한/영/중) → **통역 시작** → 말하는 중에도 임시 번역이 갱신되고, 문장이 끝나면 확정
- 선택한 언어로 **음성 출력**(브라우저 TTS) 가능 (스피커 사용 시 마이크에 다시 들어가므로 이어폰 권장)
- 마이크 없이 하단 입력창으로도 테스트 가능
- API 키는 서버리스 함수(`api/translate.js`)에만 있고 브라우저로 노출되지 않음

## 구조

```
public/index.html   프론트엔드 (정적)
api/translate.js    Vercel 서버리스 함수 → Anthropic Messages API
dev-server.js       로컬 테스트용 서버
```

## 환경변수

| 이름 | 필수 | 설명 |
|---|---|---|
| `ANTHROPIC_API_KEY` | ✅ | Anthropic API 키 |
| `ANTHROPIC_MODEL` | | 기본값 `claude-haiku-5-5` |
| `ACCESS_CODE` | | 설정하면 코드를 입력한 사람만 사용 가능 (링크를 공유할 때 API 비용 보호용) |

## 로컬 실행

```powershell
copy .env.example .env.local   # 열어서 ANTHROPIC_API_KEY 입력
npm run dev                    # http://localhost:3000
```

## 배포 (Vercel)

GitHub 레포를 Vercel에 연결(Framework: Other)하고 위 환경변수를 추가한 뒤 배포합니다. 환경변수를 추가/변경한 뒤에는 재배포가 필요합니다.

## 브라우저 지원

음성 인식은 Chrome / Edge 권장 (HTTPS 또는 localhost 필요). Safari·Firefox는 제한적이라 입력창 모드를 사용하세요.
