---
name: create-feature
description: Clean Architecture 기반의 Flutter 피처 폴더 구조를 생성합니다. 도메인/데이터/프레젠테이션 레이어를 모두 스캐폴딩합니다.
argument-hint: "[기능명] 예: auth, product, cart"
---

# Flutter 피처 구조 생성

대상 기능: **$ARGUMENTS**

---

## 생성할 전체 구조

```
lib/features/[feature_name]/
│
├── data/
│   ├── datasources/
│   │   ├── [feature]_local_datasource.dart
│   │   └── [feature]_remote_datasource.dart
│   ├── models/
│   │   └── [feature]_model.dart          # JSON 직렬화 포함
│   └── repositories/
│       └── [feature]_repository_impl.dart
│
├── domain/
│   ├── entities/
│   │   └── [feature]_entity.dart         # 순수 Dart 클래스
│   ├── repositories/
│   │   └── [feature]_repository.dart     # abstract interface
│   └── usecases/
│       ├── get_[feature]_usecase.dart
│       └── update_[feature]_usecase.dart
│
└── presentation/
    ├── providers/
    │   └── [feature]_provider.dart
    ├── screens/
    │   └── [feature]_screen.dart
    └── widgets/
        └── [feature]_card.dart
```

---

## 레이어별 의존성 규칙

```
presentation → domain (UseCase 호출)
data        → domain (Repository interface 구현)
domain      → 없음 (순수 비즈니스 로직)
```

- domain은 data/presentation을 절대 import 하지 않음
- presentation은 data를 직접 import 하지 않음

---

## 작업 순서

1. 디렉토리 구조 생성
2. Entity 클래스 작성 (불변 객체, copyWith 포함)
3. Repository interface 작성
4. Model 클래스 작성 (fromJson/toJson)
5. DataSource 작성 (Remote: Dio, Local: Hive)
6. Repository 구현체 작성
7. UseCase 작성
8. Provider 작성 (Riverpod)
9. Screen/Widget 작성
10. 각 레이어 단위 테스트 작성
11. `flutter analyze` 실행
