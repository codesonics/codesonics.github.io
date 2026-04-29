---
name: design-token
description: 디자인 토큰을 정의합니다. 컬러/타이포그래피/스페이싱/이펙트 토큰을 체계적으로 정리합니다.
argument-hint: "[토큰 카테고리: color|typography|spacing|all]"
---

# 디자인 토큰 정의 (Design Tokens)

카테고리: **$ARGUMENTS**

---

## 토큰 네이밍 원칙

```
[카테고리]-[역할]-[변형]-[상태]
예: color-primary-default
    color-primary-hover
    spacing-component-padding-md
```

---

## 컬러 토큰 구조

### Primitive (원시값)
| 토큰명 | 값 | 설명 |
|--------|-----|------|
| color-blue-50 | #EFF6FF | |
| color-blue-500 | #3B82F6 | |
| color-blue-900 | #1E3A5F | |

### Semantic (의미값) — Primitive 참조
| 토큰명 | 참조값 | 사용처 |
|--------|--------|-------|
| color-primary-default | color-blue-500 | 주요 버튼, 링크 |
| color-primary-hover | color-blue-600 | 호버 상태 |
| color-surface-default | color-neutral-0 | 배경 |
| color-text-primary | color-neutral-900 | 본문 텍스트 |
| color-text-disabled | color-neutral-400 | 비활성 텍스트 |

---

## 타이포그래피 토큰

| 토큰명 | 크기 | 굵기 | 줄간격 | 용도 |
|--------|------|------|--------|------|
| type-display-lg | 48pt | 700 | 1.2 | 히어로 타이틀 |
| type-heading-xl | 32pt | 700 | 1.3 | 페이지 제목 |
| type-heading-md | 24pt | 600 | 1.4 | 섹션 제목 |
| type-body-lg | 18pt | 400 | 1.6 | 본문 강조 |
| type-body-md | 16pt | 400 | 1.6 | 기본 본문 |
| type-body-sm | 14pt | 400 | 1.5 | 보조 텍스트 |
| type-label-md | 14pt | 500 | 1.4 | 버튼, 라벨 |
| type-caption | 12pt | 400 | 1.4 | 캡션, 힌트 |

---

## 스페이싱 토큰 (4pt 베이스)

| 토큰명 | 값 | 용도 |
|--------|-----|------|
| space-1 | 4pt | 아이콘 내부 |
| space-2 | 8pt | 요소 내부 패딩 |
| space-3 | 12pt | 컴포넌트 간격 |
| space-4 | 16pt | 화면 여백 |
| space-6 | 24pt | 섹션 내 간격 |
| space-8 | 32pt | 섹션 간 간격 |
| space-12 | 48pt | 대형 섹션 |

---

## 이펙트 토큰

| 토큰명 | 값 | 용도 |
|--------|-----|------|
| shadow-sm | 0 1px 2px rgba(0,0,0,0.05) | 카드 기본 |
| shadow-md | 0 4px 6px rgba(0,0,0,0.07) | 드롭다운 |
| shadow-lg | 0 10px 15px rgba(0,0,0,0.1) | 모달 |
| radius-sm | 4pt | 버튼, 입력창 |
| radius-md | 8pt | 카드 |
| radius-lg | 16pt | 바텀시트 |
| radius-full | 9999pt | 칩, 태그 |
