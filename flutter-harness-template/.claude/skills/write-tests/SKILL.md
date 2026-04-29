---
name: write-tests
description: Flutter 테스트를 작성합니다. 위젯 테스트/유닛 테스트/통합 테스트를 대상에 맞게 작성합니다.
argument-hint: "[테스트 대상] [타입: widget|unit|integration]"
---

# Flutter 테스트 작성

대상: **$ARGUMENTS**

---

## 테스트 타입 선택 기준

| 타입 | 대상 | 도구 |
|------|------|------|
| **Unit** | Entity, UseCase, Repository, Provider | `flutter_test` + `mocktail` |
| **Widget** | Screen, Widget 렌더링 | `flutter_test` + `WidgetTester` |
| **Integration** | 전체 유저 플로우 | `integration_test` |

---

## 파일 위치 규칙

```
test/
├── unit/
│   └── features/[feature]/
│       ├── domain/usecases/[usecase]_test.dart
│       └── data/repositories/[repo]_test.dart
├── widget/
│   └── features/[feature]/
│       └── presentation/screens/[screen]_test.dart
integration_test/
│   └── [feature]_flow_test.dart
```

---

## 테스트 작성 원칙

### Given / When / Then 구조
```dart
test('설명', () {
  // Given — 초기 상태 설정
  // When  — 동작 실행
  // Then  — 결과 검증
});
```

### Mock 작성 (mocktail)
```dart
class MockRepository extends Mock implements FeatureRepository {}

setUp(() {
  mockRepo = MockRepository();
  when(() => mockRepo.fetchAll()).thenAnswer((_) async => []);
});
```

### Widget 테스트 패턴
```dart
testWidgets('화면이 로딩 상태를 표시한다', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [featureProvider.overrideWith(() => FakeNotifier())],
      child: const MaterialApp(home: FeatureScreen()),
    ),
  );
  expect(find.byType(CircularProgressIndicator), findsOneWidget);
});
```

---

## 작업 순서

1. 대상 파일 분석 (lib/ 폴더 탐색)
2. 테스트 파일 생성 (test/ 폴더 동일 경로)
3. Mock 클래스 작성
4. Happy Path 테스트
5. Edge Case / 에러 케이스 테스트
6. `flutter test [파일경로]` 실행하여 통과 확인
7. 커버리지 확인: `flutter test --coverage`
