---
name: setup-riverpod
description: Riverpod 상태관리를 설정합니다. Provider 타입 선택부터 상태 구조 설계까지 가이드합니다.
argument-hint: "[기능명 또는 Provider명]"
---

# Riverpod 상태관리 설정

대상: **$ARGUMENTS**

---

## Provider 타입 선택 가이드

| 상황 | Provider 타입 |
|------|-------------|
| 단순 값/설정 | `Provider` |
| 변경 가능한 단순 상태 | `StateProvider` |
| 비동기 데이터 (API) | `FutureProvider` |
| 스트림 데이터 | `StreamProvider` |
| 복잡한 상태 + 메서드 | `NotifierProvider` |
| 복잡한 비동기 상태 | `AsyncNotifierProvider` |
| 매개변수 있는 Provider | `FutureProvider.family` |

---

## 구현 패턴

### AsyncNotifierProvider (권장 — API 연동)

```dart
// provider 파일 구조
@riverpod
class FeatureName extends _$FeatureName {
  @override
  Future<List<Entity>> build() async {
    return ref.read(repositoryProvider).fetchAll();
  }

  Future<void> refresh() async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() =>
      ref.read(repositoryProvider).fetchAll()
    );
  }
}
```

### UI에서 소비 패턴

```dart
// AsyncValue 처리 3단계
ref.watch(featureNameProvider).when(
  loading: () => const CircularProgressIndicator(),
  error: (e, st) => ErrorWidget(e.toString()),
  data: (items) => ListView(...),
);
```

---

## 작업 순서

1. **필요 Provider 타입 결정** (위 표 참조)
2. **Provider 파일 생성** (`lib/features/[feature]/presentation/providers/`)
3. **의존성 주입 설정** (Repository → UseCase → Provider)
4. **UI 연결** (ConsumerWidget에서 ref.watch)
5. **code_gen 사용 시** `dart run build_runner build` 실행
6. **Provider 테스트** (ProviderContainer로 단위 테스트)

---

## Riverpod 핵심 규칙

- ref.watch → 상태 구독 (build 메서드 내)
- ref.read → 1회 읽기 (이벤트 핸들러 내)
- ref.listen → 사이드 이펙트 (navigation, snackbar)
- Provider 순환 참조 금지
- autoDispose 사용으로 메모리 누수 방지
