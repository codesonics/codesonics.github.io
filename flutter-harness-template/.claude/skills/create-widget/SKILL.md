---
name: create-widget
description: Flutter 위젯을 생성합니다. 상태 필요 여부에 따라 StatelessWidget 또는 ConsumerWidget을 선택합니다.
argument-hint: "[위젯명] [타입: stateless|consumer|stateful]"
---

# Flutter 위젯 생성

대상 위젯: **$ARGUMENTS**

---

## 작업 순서

1. 위젯 이름과 타입을 파악합니다
   - `stateless` → StatelessWidget (기본값)
   - `consumer` → ConsumerWidget (Riverpod 상태 필요)
   - `stateful` → StatefulWidget (로컬 상태 필요)

2. 파일 위치를 결정합니다
   - 공통 위젯: `lib/shared/widgets/[widget_name].dart`
   - 피처 위젯: `lib/features/[feature]/presentation/widgets/[widget_name].dart`

3. 다음 구조로 위젯을 생성합니다:

### StatelessWidget 템플릿
```dart
import 'package:flutter/material.dart';

class WidgetName extends StatelessWidget {
  const WidgetName({super.key});

  @override
  Widget build(BuildContext context) {
    return const SizedBox.shrink();
  }
}
```

### ConsumerWidget 템플릿
```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class WidgetName extends ConsumerWidget {
  const WidgetName({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return const SizedBox.shrink();
  }
}
```

4. 위젯 파일 생성 후 반드시:
   - `dart format` 실행
   - `flutter analyze` 로 린트 확인
   - 기본 위젯 테스트 파일도 함께 생성
