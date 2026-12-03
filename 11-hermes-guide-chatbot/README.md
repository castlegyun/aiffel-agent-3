# 11. Hermes Agent 안내 RAG 챗봇 (메인 퀘스트)

Nous Research의 [Hermes Agent](https://github.com/NousResearch/hermes-agent) 공식 문서(커밋 고정)로만 한국어로 답하고, 문장마다 근거 조각 ID와 원문 링크를 보여 주는 RAG 챗봇입니다.

- **배포 주소:** https://castlegyun.github.io/hermes-guide-chatbot/
- **소스 저장소:** https://github.com/castlegyun/hermes-guide-chatbot
- **PRD:** [PRD.md](https://github.com/castlegyun/hermes-guide-chatbot/blob/main/PRD.md)
- **실험 결과·실패 분석·회고:** [README.md](https://github.com/castlegyun/hermes-guide-chatbot/blob/main/README.md)
- **진행 기록:** [PROGRESS.md](https://github.com/castlegyun/hermes-guide-chatbot/blob/main/PROGRESS.md)

> 소스가 커서(문서 조각·벡터 약 25MB) 이 폴더에는 링크만 두고, 코드와 데이터는 위 저장소에 있습니다. 답변 엔진은 수업 Colab vLLM(`cyankiwi/Qwen3.5-4B-AWQ-4bit`)이라, 배포 주소에서는 화면의 "API 서버 연결"에 서버 주소(`/v1`까지)를 넣어야 답이 나옵니다.

## 구성
- 공식 문서 182개 → 사실 단위 청크 6,260개 (영어 원문, 원문 일치 99.18%)
- 브라우저 안 EmbeddingGemma-300m(q4) 질문 임베딩 + int8 문서 벡터 + BM25 → RRF
- 스트리밍 답변·중지, 출처 칩(커밋 고정 링크), 약한 근거 경고, 판정 배지("출처를 가진 답인가" / "문장이 자연스러운가" 따로), 사람 피드백(👍/👎·별점·실패 태그)
- GitHub Actions → GitHub Pages 배포

## 결과 요약 (모두 측정값)
| 항목 | 결과 |
|---|---|
| 검색 Hit@5 (134문항) | 교안 방식 69.4 → 최종 85.1 (질문별 24↑ 3↓, p<0.0001) |
| 답변: 정답 조각 인용 | 9/15 → 12~13/15 |
| 답변: 검색 결과에 없는 ID 인용 | 5/27 → 1/27 |
| 판정기 비교 (앱 피드백 8건) | 사람 👍/👎과 일치: 4B 판정 2/8, Claude 판정 8/8 |
| 해 보고 버린 것 | 번역 지시문 v2, 프롬프트 v3·v3b, 생각 모드 — 모두 측정 후 나아지지 않아 버림 |
| 배포 주소 수용 기준 | 통과 5 · 부분 통과 1 · 실패 1 (실패: 코인·토큰 질문, 검색 단계) |

자세한 표·단계별 실패 분석·한계는 소스 저장소 README에 있습니다.
