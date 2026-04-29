---
name: component-spec
description: UI 컴포넌트 명세를 작성합니다. Props/변형/상태/사용 가이드를 포함합니다.
argument-hint: "[컴포넌트명] 예: Button, Card, BottomSheet"
---

# 컴포넌트 명세 (Component Specification)

컴포넌트: **$ARGUMENTS**

---

## 1. 개요
- 목적 및 사용 맥락
- 플랫폼: iOS / Android / Web / All
- 디자인 시스템 카테고리: Atoms / Molecules / Organisms

---

## 2. 변형 (Variants)

| 변형 | 설명 | 사용 맥락 |
|------|------|---------|
| Primary | 주요 액션 | CTA 버튼 |
| Secondary | 보조 액션 | 취소 버튼 |
| Destructive | 위험 액션 | 삭제 버튼 |
| Ghost | 텍스트형 | 링크형 버튼 |

---

## 3. 크기 (Sizes)

| 크기 | 높이 | 패딩(좌우) | 폰트 토큰 | 용도 |
|------|------|-----------|---------|------|
| Large | 52pt | 24pt | label-lg | 주요 CTA |
| Medium | 44pt | 20pt | label-md | 일반 버튼 |
| Small | 36pt | 16pt | label-sm | 인라인 |

---

## 4. 상태 (States)

| 상태 | 시각 변화 | 동작 |
|------|---------|------|
| Default | - | 탭 가능 |
| Hover | 배경 10% 어둡게 | - |
| Pressed | 배경 20% 어둡게 + 스케일 0.98 | - |
| Disabled | opacity 0.4 | 탭 불가 |
| Loading | 텍스트 숨김 + 스피너 표시 | 탭 불가 |

---

## 5. Props 정의 (개발팀 전달용)

| Prop | 타입 | 기본값 | 필수 | 설명 |
|------|------|--------|------|------|
| label | String | - | ✅ | 버튼 텍스트 |
| variant | enum | primary | | 변형 |
| size | enum | medium | | 크기 |
| isLoading | bool | false | | 로딩 상태 |
| isDisabled | bool | false | | 비활성화 |
| onTap | Function | - | ✅ | 탭 핸들러 |
| icon | Widget? | null | | 아이콘 (선택) |

---

## 6. 접근성
- 최소 터치 영역: 44×44pt
- semanticsLabel 제공 필수
- 색상만으로 상태 구분 금지 (아이콘/텍스트 병행)

---

## 7. 사용 가이드

### 해야 할 것 (Do)
- 한 화면에 Primary 버튼은 1개
- 버튼 텍스트는 동사로 시작

### 하지 말 것 (Don't)
- 버튼 텍스트 3단어 이상 금지
- 아이콘만 단독 사용 금지 (라벨 병행)

---

## 8. Figma 링크
- 컴포넌트: [링크]
- 사용 예시: [링크]
