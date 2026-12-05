# 한·중·영 동시통역

한국어 ↔ 中文 / 한국어 ↔ English 대화형 동시통역 웹앱. 상단 **통역 언어**에서 한국어의 상대 언어(中文 또는 English)를 고릅니다. 말하는 언어를 **자동으로 판단**해 상대 언어로 즉시 번역하고, 대화가 말풍선으로 계속 쌓입니다. 번역은 Claude Haiku를 사용합니다.

- **자동 감지**: 한국어 인식기와 상대 언어(中文/English) 인식기를 동시에 돌리고, 어느 쪽이 실제 말인지는 Haiku가 문맥으로 판단
- 언어별 색 구분 말풍선(한국어 파랑 · 中文 초록 · English 보라) / 말하는 도중에도 임시 번역이 갱신되고 문장이 끝나면 확정
- 대화 기록은 브라우저(localStorage)에 저장 (새로고침해도 유지, 최대 300개)
- 번역 읽어주기(TTS) 옵션 — 스피커를 쓰면 마이크로 다시 들어갈 수 있어 이어폰 권장 (읽는 동안 인식은 잠시 무시)
- 인식이 불안정하면 상단에서 "한국어만" / "中文만" / "English만" 고정 모드 사용 (해당 언어 인식기 하나만 쓰므로 자동 감지보다 정확). 마이크 대신 하단 입력창도 가능
- 번역 규칙: URL·이메일·코드·고유명사 등은 번역하지 않고 보존, 한국어는 합니다/해요체, 자연스러운 문장 구조 (Claude 스킬 skill-i18n의 Translation Rules 참고)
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
| `ACCESS_CODE` | | 설정하면 코드를 입력한 사람만 사용 가능 (링크 공유 시 API 비용 보호용) |

## 로컬 실행

```powershell
copy .env.example .env.local   # 열어서 ANTHROPIC_API_KEY 입력
npm run dev                    # http://localhost:3000
```

## 배포 (Vercel)

GitHub 레포를 Vercel에 연결(Framework: Other)하고 위 환경변수를 추가한 뒤 배포합니다. 환경변수를 추가/변경한 뒤에는 재배포가 필요합니다.

## 브라우저 지원

음성 인식은 Chrome / Edge 권장 (HTTPS 또는 localhost 필요). 두 인식기를 동시에 쓰는 자동 감지가 브라우저에서 불안정하면 자동으로 "한국어만" 모드로 전환됩니다.
