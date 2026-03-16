# 블로그 글쓰기 프로젝트

## 프로젝트 구조
- `topic.txt` — 글 작성할 원문 (기사, 텍스트 등)
- `results/` — 완성된 글 저장 폴더

## 스킬
- `/blog-write` — topic.txt를 읽고 블로그 글을 작성하여 results/에 저장
  - `.claude/skills/blog-write/SKILL.md` — 메인 스킬
  - `.claude/skills/blog-write/writing-rules.md` — 글쓰기 규칙
  - `.claude/skills/blog-write/reference/references.pdf` — 기존 블로그 글 레퍼런스

## 트리거
- 사용자가 "글을 써줘", "블로그 글 써줘", "글 작성해줘" 등을 요청하면 `/blog-write` 스킬이 자동으로 실행됨
