# 🎯 언리얼 플러그인으로 시스템 만들기: 개요

## ✅ 왜 플러그인으로 뺄까?
- **게임 로직을 모듈화**해서 깔끔하게 분리 가능
- 다른 프로젝트에서도 **재사용 가능**
- 팀 작업 시 **역할 분담/관리 쉬움**
- 컴파일 속도 최적화 가능

---

## 🧱 플러그인 구성 구조 예시

```
ExampleGame/
└── Plugins/
    └── ExampleInteractionSystem/
        ├── ExampleInteractionSystem.uplugin
        ├── Source/
        │   └── ExampleInteractionSystem/
        │       ├── ExampleInteractionSystem.Build.cs
        │       ├── Public/
        │       │   └── ExampleInteractionSystem.h
        │       └── Private/
        │           └── ExampleInteractionSystem.cpp
        └── Resources/
            └── Icon128.png
```

---

## 📂 플러그인 만들기 단계

1. **에디터에서 생성**
   - 메뉴: `Edit → Plugins → New Plugin → Blank`
   - 이름 예시: `ExampleInteractionSystem`, `ExamplePuzzleSystem` 등

2. **모듈 구조 정의**
   - `Build.cs` 파일에서 종속성 설정:
     ```csharp
     PublicDependencyModuleNames.AddRange(
         new string[] { "Core", "CoreUObject", "Engine", "InputCore" });
     ```

3. **코드 구성 팁**
   - `Public`: 외부에서 접근할 API, 인터페이스, 데이터 구조 등
   - `Private`: 내부 구현 로직, 헬퍼 함수 등
   - 네임스페이스로 정리하면 충돌 줄일 수 있어요

4. **플러그인 활성화**
   - `*.uplugin`에 `Modules` 항목 확인
   - `EnabledByDefault: true`, `LoadingPhase: Default` or `PostEngineInit`

---

## 📃 `ExampleInteractionSystem.uplugin` 예시

```json
{
  "FileVersion": 3,
  "Version": 1,
  "VersionName": "1.0",
  "FriendlyName": "Example Interaction System",
  "Description": "A modular interaction system for the ExampleGame project.",
  "Category": "Gameplay",
  "CreatedBy": "ExampleGameTeam",
  "Modules": [
    {
      "Name": "ExampleInteractionSystem",
      "Type": "Runtime",
      "LoadingPhase": "Default"
    }
  ]
}
```

---

## 🧩 플러그인 분리 기준 추천

| 시스템 이름                 | 기능 설명                                      | 추천 여부 |
|----------------------------|-----------------------------------------------|------------|
| `ExampleInteractionSystem` | 상호작용 로직 (버튼, NPC, 아이템 등)           | ✅         |
| `ExamplePuzzleSystem`      | 퍼즐 룰, 기믹 연결 구조                        | ✅         |
| `ExampleDialogueSystem`    | 대화 UI, 텍스트 노드, 선택지 등               | ✅         |
| `ExampleMultiplayerCore`   | 네트워크/세션/플레이어 동기화                 | ✅         |
| `ExampleVFXKit`            | 특수 이펙트/포스트프로세스 전용 도구          | ❕ 선택적  |

---

## ✨ 개발 팁

- 각 시스템마다 **README.md** 파일로 설명 정리해두면 최고
- 블루프린트 함수 라이브러리(`BlueprintFunctionLibrary`)로 유틸리티 제공
- `Developer` / `Editor` 전용 기능은 `Type: Editor`로 분리
