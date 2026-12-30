# RootHide 빌드 안내

- 원본 저장소: https://github.com/akemin-dayo/AppSync
- 적용한 공식 커밋: b2476c8289a27e0b61c098db6c8c37b63d8ad075 (`add roothide support`)
- 라이선스: GPL-3.0 (원본 LICENSE 유지)
- 빌드 대상: RootHide / `iphoneos-arm64e`

이 저장소는 위 커밋 시점의 AppSync 전체 소스 트리를 가져오고 RootHide 빌드 워크플로를 추가했습니다. 원본 소스 파일은 수정하지 않았습니다.

## 빌드
GitHub Actions의 **Build AppSync Unified for RootHide** 워크플로가 실행되면 RootHide Theos 및 iOS SDK를 설치하고 `make package THEOS_PACKAGE_SCHEME=roothide`를 실행합니다.

성공 시 Actions 실행의 Artifacts에서 `AppSync-Unified-RootHide`를 내려받을 수 있습니다. 워크플로는 결과 패키지의 Architecture가 `iphoneos-arm64e`인지 검증하고 SHA-256을 함께 기록합니다.

## 주의
이 저장소에서 빌드한 파일은 원본 개발자가 배포한 공식 바이너리가 아닌 개인 빌드입니다. 설치 전 기기/iOS/부트스트랩 호환성을 확인하고, 기존 AppSync 패키지와 중복 설치하지 마십시오.
