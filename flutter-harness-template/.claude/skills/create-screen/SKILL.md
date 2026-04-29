---
name: create-screen
description: Flutter 화면(Screen)을 생성합니다. Screen + Provider + GoRouter Route를 함께 구성합니다.
argument-hint: "[화면명] 예: login, home, profile"
---

# Flutter 화면 생성

대상 화면: **$ARGUMENTS**

---

## 생성할 파일 목록

```
lib/features/[feature]/presentation/
├── screens/
│   └── [screen_name]_screen.dart      # 화면 위젯
├── providers/
│   └── [screen_name]_provider.dart    # Riverpod Provider
lib/core/router/
│   └── app_router.dart               # GoRouter에 Route 추가
```

---

## 작업 순서

1. **Screen 파일 생성**
   - ConsumerWidget 기반
   - AppBar, Body, 에러/로딩 상태 UI 포함
   - ref.watch()로 Provider 구독

2. **Provider 파일 생성**
   - AsyncNotifierProvider 사용 (비동기 데이터)
   - State 클래스: 로딩/성공/에러 상태 포함
   - UseCase 주입

3. **GoRouter에 Route 등록**
   - path 규칙: `/kebab-case`
   - 이름 규칙: `camelCase`
   - 파라미터 필요 시 pathParameters 사용

4. **생성 후 검증**
   - `flutter analyze` 실행
   - 화면 렌더링 위젯 테스트 작성

---

## Provider 상태 패턴

```
AsyncValue 상태:
  loading → 로딩 스피너
  error   → 에러 메시지 + 재시도 버튼
  data    → 실제 콘텐츠
```
