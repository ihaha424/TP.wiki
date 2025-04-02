# 🎯 언리얼 엔진 C++ 코딩 표준 정리
(참고자료: https://dev.epicgames.com/documentation/ko-kr/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine)


## ✅ 기본 원칙

- 기존 표준 및 모범 사례를 준수하여 **유지보수 가능한 코드** 작성
- 모든 언어에서 일관된 규칙 준수 (C++ 중심이나 다른 언어에도 적용 가능)
- **가독성**, **재사용성**, **협업성** 향상 목적


## 🔠 명명 규칙

- **PascalCase** 사용: 각 단어의 첫 글자 대문자, 언더스코어 사용 X
- **접두사** 활용:
  - 클래스: `U`, `A`, `S`, `F`, `I`, `T`, `E`
  - 부울 변수: `b` (예: `bIsVisible`)
- 함수명은 동사, 변수는 명사
- 불리언 함수는 `Is`, `Has`, `Should` 등으로 시작


## 🏗️ 클래스 구조

- 퍼블릭 → 프로텍티드 → 프라이빗 순서로 선언
- 독자가 이해하기 쉽게 설계
```c++
	UCLASS()
 
	class EXAMPLEPROJECT_API AExampleActor : public AActor
	{
		GENERATED_BODY()
		
	public:	
		// 이 액터 프로퍼티의 디폴트값 설정
		AExampleActor();
 
	protected:
		
			  // 게임 시작 또는 스폰 시 호출
		virtual void BeginPlay() override;
 
	};
```


## 📘 코멘트 규칙

- **의도**를 문서화 (코드 = 구현 설명 / 코멘트 = 의도 설명)
- 모호하거나 중복된 코멘트 ❌
- `@param`, `@return`, `@see`, `@note` 등 JavaDoc 스타일 지원
- 변수마다 개별 줄에 선언, 가능하면 코멘트 추가


## 🔒 Const 사용

- 수정되지 않는 인자, 메서드, 반복 변수 등 `const` 선언
- 반환 타입에는 `const` 사용 ❌, 대신 레퍼런스나 포인터에 사용


## 🔠 매크로 및 상수

- 매크로: `UE_` 접두사, 모두 대문자, 언더스코어로 구분
- 스트링 리터럴은 `TEXT()` 매크로 사용


## ✍ 포용적인 언어 사용

- `blacklist`, `whitelist`, `slave`, `master` 등 차별적 표현 지양
- `they`, `them`, `their` 등 성중립적 표현 사용


## ⚙ 표준 라이브러리 사용

- 가능하면 UE 라이브러리 대신 C++ 표준 라이브러리 사용 권장
- 예: `<type_traits>`, `<atomic>`, `<cmath>` 등


## 🚦 함수 및 API 설계

- 부울 플래그 대신 enum class 플래그 사용 권장
- 파라미터가 많다면 구조체로 래핑
- 함수는 명확한 이름, 오버로딩은 지양


## 🧠 최신 C++ 사용

- C++20 표준 사용
- `auto`, 람다 등은 가독성 유지되는 선에서만 사용
- `static_assert`, `override`, `nullptr` 적극 사용


## 💡 기타 스타일 가이드

- 중괄호는 항상 새 줄에 작성
- 들여쓰기는 탭(4칸)
- `switch`는 `break` 또는 `// falls through` 명시
- 네임스페이스 사용 시 `UE::` 또는 `UE::Something::Private::` 권장
- 전방 선언 적극 활용
- `#pragma once` 필수
