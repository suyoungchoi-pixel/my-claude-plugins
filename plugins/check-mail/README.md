# check-mail

"메일 체크해줘" 한마디로 Google Calendar + Gmail을 조회하여, 리캡 미발송 / 미답변 문의 / 후속 문의를 체크리스트로 정리합니다.

## 기능

- Google Calendar에서 최근 7일 고객사 미팅 자동 수집
- Gmail 고객사 라벨별 수신/발신 메일 분석
- 리캡 메일 발송 여부 자동 확인
- 스레드 기반 미답변/후속 문의 판단
- 5개 섹션 체크리스트 출력 (미발송 / 미답변 / 후속 문의 / 발송 완료 / 답변 완료)

## 필요 MCP 서버

| MCP 서버 | 용도 |
|----------|------|
| Google Calendar | 미팅 일정 조회 |
| Gmail | 메일 조회 및 라벨 검색 |

## 설치

```bash
# 1. skills 디렉토리에 복사
cp -r plugins/check-mail/skills/check-mail ~/.claude/skills/check-mail
```

## 사용법

```
메일 체크해줘
체크메일
리캡 체크
```
