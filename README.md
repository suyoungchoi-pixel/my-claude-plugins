# my-claude-plugins

Claude Code용 커스텀 플러그인 모음입니다.

## 플러그인 목록

| 플러그인 | 설명 |
|----------|------|
| [check-mail](plugins/check-mail/) | Google Calendar + Gmail 기반 리캡/문의 체크리스트 자동 생성 |

## 설치 방법

각 플러그인 폴더의 `skills/`, `commands/`, `agents/` 하위 파일을 `~/.claude/` 아래 동일 경로에 복사합니다.

```bash
# 예: check-mail 설치
cp -r plugins/check-mail/skills/check-mail ~/.claude/skills/check-mail
```

## 라이선스

MIT
