# Study Notes for University Students (Korean)

필기한 수업 슬라이드 PDF를 **시험 공부용 정리본**으로 바꿔 주는 AI 스킬이에요.

- 왼쪽에는 필기가 담긴 원본 슬라이드, 오른쪽에는 쉬운 한국어 요약(핵심 용어는 영어 함께 표기)
- 화면용 정리본(설명 가리기 복습 모드 포함) + 태블릿용 PDF(챕터마다 따로)
- 시험 포인트 / 필기 체크 / 교재 연결 칸으로 내용의 출처를 나눠서 표시
- 필기·슬라이드의 오타나 틀린 곳은 고친 다음, 원래 표기와 고친 이유를 함께 남겨요 (슬라이드가 교재와 다른 곳은 슬라이드 기준으로 두고 교재 쪽을 같이 적어요)
- 계산 예제는 다시 계산해서 확인하고, 식의 첨자와 비교표도 그대로 살려요

디자인과 빌드 코드가 `SKILL.md` 안에 고정돼 있어서 Claude가 아닌 다른 AI(ChatGPT 등)에서도 같은 모양의 결과물이 나와요.

## 사용법

1. 스킬을 넣는 방법은 두 가지예요.
   - **가끔 쓸 때:** 새 대화에 `SKILL.md`를 첨부하고 "이 지침대로 공부자료 만들어줘"라고 해요. 그 대화에서만 적용돼요.
   - **Claude에서 자주 쓸 때:** `study-notes-for-university-students-ko.zip`을 받아서 Claude의 사용자 정의 > 스킬 > "+" > 스킬 만들기 > 스킬 업로드로 올려요. 한 번 설치하면 모든 대화에서 "공부자료 만들어줘"만으로 켜져요. (ZIP은 압축을 풀지 말고 그대로 올려요)
   - 어느 쪽이든 AI의 코드 실행 기능이 켜져 있어야 해요.
2. 필기한 수업 PDF를 올리고 아래 3가지를 알려 주세요.
   - 과목명과 교재 여부(교재 파일이 있으면 같이 올리기)
   - 시험 유형(단답·빈칸, 서술형, 객관식 등)
   - 정리할 챕터·슬라이드 범위
   - (있으면) 작년 기출 주제나 교수님이 말씀하신 답안 규칙
3. 화면용 정리본과 챕터별 PDF를 받아요.

## 필요한 환경

코드를 실행할 수 있는 AI 환경이어야 해요. 필요한 것: Python 3, Pillow, PyMuPDF 또는 pdftoppm, pypdf, Playwright(Chromium), 한글 글꼴(Noto Sans CJK KR 등).

```
pip install pillow pymupdf pypdf playwright && playwright install chromium
```

## 제작자 · 라이선스

- 제작: Sogang-mech-student · 2026 (Claude와 함께 작성)
- 이용 조건: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ko)
  출처(제작자와 이 저장소 링크)를 밝히면 비상업적인 목적으로 자유롭게 쓰고 고칠 수 있어요. 판매 등 상업적 이용은 안 돼요.

전문은 [LICENSE](LICENSE) 파일에 있어요.
