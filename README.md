# 임수하 블로그 템플릿

Minimal Mistakes Jekyll 테마를 바탕으로 만든 개인 블로그 시작용 프로젝트입니다. 원본 저장소의 데모 글과 샘플 페이지, 테마 개발용 문서는 포함하지 않았습니다.

## 글 추가하기

`_posts` 폴더에 `YYYY-MM-DD-제목.md` 파일을 만들고 아래처럼 작성합니다.

```markdown
---
title: "첫 글"
date: 2026-12-13
categories: [일상]
tags: [기록]
---

여기에 글을 씁니다.
```

## GitHub Pages 배포

1. 이 폴더의 파일을 GitHub 저장소에 올립니다.
2. 저장소 Settings → Pages에서 배포 소스를 GitHub Actions 또는 브랜치로 설정합니다.
3. 개인 도메인을 연결하는 경우 `_config.yml`의 `url`과 `baseurl`을 실제 주소에 맞게 수정합니다.

테마는 `mmistakes/minimal-mistakes@4.24.0`을 사용합니다. 테마 저작권 및 라이선스는 `LICENSE`를 참고하세요.
