---
title: "How posts in this Journal Club are organized"
date: 2026-12-17
draft: true
summary: Template and workflow for adding and editing Journal Club posts.
tags: [meta]
---

> 이 글은 작성 안내용 초안이라 `draft: true` 상태이며 사이트에 표시되지 않습니다.

## 새 글 올리기

1. GitHub 저장소에서 `content/journal-club/` → **Add file → Create new file**
2. 파일 이름을 `2026-12-20-short-slug/index.md` 형식으로 입력
3. 아래 front matter 템플릿을 붙여 넣고 작성 → **Commit changes**
4. 1–2분 뒤 GitHub Actions가 사이트를 다시 빌드해 반영

로컬에서는 `hugo new content journal-club/2026-12-20-short-slug/index.md` 로 같은 템플릿이 생성됩니다.

## 수정하기

각 글 하단의 **Edit this page** 링크 → GitHub 편집기에서 수정 → Commit.

## 수식

인라인 $S_z(t)$, 디스플레이:

$$
H_{\mathrm{SOC}} = \frac{\hbar}{4m^2c^2}\,\boldsymbol{\sigma}\cdot\left[\nabla V \times \left(\mathbf{p} + \frac{e}{c}\mathbf{A}\right)\right]
$$
