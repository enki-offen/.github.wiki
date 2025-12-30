# GitHub issue 작성하기

## 개요

이 문서는 우리의 GitHub organization 내 특정 프로젝트에서 이슈를 남기는 절차와 세부사항을 설명합니다.

## 소개

모든 팀원은 다음과 같은 경우 활성 레포지토리에서 자유롭게 이슈를 작성할 수 있습니다:

- **버그 또는 예기치 않은 동작**
- **개선의 여지** (문서, 새로운 기능, 리팩토링)
- **기존 구성 요소에 대한 설명 요청** (보통 주석이 없거나 문서화가 부실한 경우 등)

**Issues** 탭을 단일 진실 출처로 사용하면, 누락되거나 잘못 기억되는 일이 없습니다.

## 왜 먼저 Issue를 남겨야 하나요?

구조화된 이슈 프로세스가 없으면 피드백이 사라지거나 잊히거나 잘못 전달될 수 있습니다(사람은 시간이 지나면 보통 하던 말을 까먹거나 잘못 기억하곤 하지요.). 명확하게 이슈를 남기면 아래와 같은 장점을 얻을 수 있게 됩니다.

- 모든 요청 및 버그를 추적
- 투명한 논의 및 반복 작업
- 코드 변경을 원래 요구사항과 연결

## 절차

1. **프로젝트의 Issues 탭으로 이동**  
   ![Issues 탭](<img width="1864" height="647" alt="image" src="https://github.com/user-attachments/assets/59bf5f54-6cfc-4f53-9933-428773a326a5" />)

2. **New Issue 클릭** 후 이슈 작성 폼 열기  
   ![New Issue 폼](<img width="1895" height="1465" alt="image" src="https://github.com/user-attachments/assets/040b82f2-71aa-49b4-90d5-5b4f25f40cc3" />)

3. **폼 작성**
    - **제목(Title)** (_필수_)
    - **설명(Description)** (_필수_) – 어떤 일이 발생했나요? 무엇이 필요한가요? 단계, 로그, 스크린샷을 포함하세요.
    - **담당자(Assignee(s))** (_필수_) – 이 이슈를 담당할 사람 (보통 레포지토리 유지관리자).  
     ![담당자 지정](
<img width="598" height="551" alt="image" src="https://github.com/user-attachments/assets/1f04d65b-4ec3-4ead-a91c-a3b9871b2803" />
){width=300px}
    - **레이블(Labels)** (_선택_) – 예: bug, feature, docs. `wontfix` 레이블은 유지관리자만 추가 가능합니다.  
      ![레이블 선택](
<img width="607" height="1059" alt="image" src="https://github.com/user-attachments/assets/3d818a0f-6a1e-4640-a636-f081b767486c" />
){width=300px}
    - **유형(Type)** (_필수_) – 다음 중 선택:
        - **Bug**: 오작동 또는 예기치 않은 동작
        - **Feature**: 새로운 기능 또는 성능 개선
        - **Task**: 문서화, 리팩토링 등 기타 작업  
          ![유형 선택](
<img width="593" height="468" alt="image" src="https://github.com/user-attachments/assets/f5b824e2-2b70-43b5-8c2b-27871eca664f" />
){width=300px}
    - **프로젝트(Projects)** (_필수_) – 관련 프로젝트 보드에 연결.  
      ![프로젝트 선택](
<img width="593" height="468" alt="image" src="https://github.com/user-attachments/assets/7a834e91-dc77-4ec7-be15-7310dc1fed00" />
){width=300px}

4. **Submit** 버튼을 눌러 이슈를 등록하세요. 급한 이슈의 경우 유지관리자에게 Slack으로 바로 연락하거나 말을 걸어서 알려주시면 됩니다.

_최종 업데이트: 2025년 12월 30일 by SungHyun Hong_