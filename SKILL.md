---
name: "study-notes-for-university-students-ko"
description: "수업 슬라이드 PDF(필기 포함)로 시험대비 공부자료를 만들 때 사용. 왼쪽 원본 슬라이드, 오른쪽 쉬운 한국어 요약, 챕터별 PDF."
---

# 수업 슬라이드 공부자료 만들기

> 제작: Sogang-mech-student · 2026 (Claude와 함께 작성) · 이용 조건: CC BY-NC 4.0 (LICENSE 참고)

수업 PDF 슬라이드(학생 필기 포함)를 시험 공부용 정리본으로 바꾸는 스킬이다.
이 스킬은 Claude 외의 AI(ChatGPT 등)에서도 같은 결과물이 나오도록, **디자인과 빌드 코드를 이 파일 안에 고정**해 두었다. 결과물이 달라지는 곳은 요약 문장뿐이어야 한다.

## 기본 원칙

1. **의문점이 생기면 임의로 판단하지 말고 질문한다.** 질문할 때는 메시지 맨 앞에 `의문삐빅`을 출력한다.
   - 예: 필기 글씨가 안 읽힐 때, 슬라이드끼리 내용이 다를 때, 어느 버전이 최신인지 모를 때, 시험 범위가 불분명할 때
2. **교재 원문을 직접 확인할 수 없으면** `원문첨부해줘삐빅`을 출력하고 원문을 요청한다. 정리노트나 기억만으로 답해야 하는 상황도 여기에 포함된다.
3. 사실을 지어내지 않는다. 슬라이드에 없는 내용을 덧붙일 때는 출처가 보이게 칸을 나눈다.
   - 교재가 있는 과목: 교재에서 가져온 내용은 초록 **교재 연결** 칸, 교재에도 없는 내용(수업 사례, 내가 만든 예시)은 노란 **필기 체크** 칸에 "교재에 없는 내용이에요/제가 만든 예시예요"라고 적는다.
   - 교재가 없는 과목: 슬라이드 밖 일반 지식은 초록 **보충** 칸에 넣는다.
4. **필기나 슬라이드에 이상한 곳(오타, 틀린 내용, 앞뒤가 안 맞는 숫자)이 있으면 설명에는 고친 내용을 쓰고, 반드시 노란 필기 체크 칸에 `원래 표기 → 고친 표기`와 이유를 남긴다.** 조용히 고치지 않는다. 고친 곳은 결과물을 전달할 때 메시지에도 목록으로 다시 알린다.
   - 맞는지 틀린지 판단할 수 없는 곳은 고치지 않고 필기 체크 칸에 **확인 필요**라고 적는다. 이런 곳은 작업을 멈추지 말고 끝까지 만든 뒤, 전달 메시지 끝에 `의문삐빅`으로 한꺼번에 묻는다.
   - **슬라이드가 교재와 다른 것은 오류가 아니다.** 숫자·용어·단계 이름·그림 표기가 교재와 달라도 설명에는 슬라이드 표기를 그대로 쓴다(시험은 슬라이드에서 나온다). 교재 쪽은 초록 교재 연결 칸에 "교재는 ○○예요. 시험은 슬라이드 표기로 쓰세요"처럼 함께 적는다. 필기에 적힌 교수님 설명이 교재와 다를 때도 같다. 고쳐 쓰는 것은 오타, 계산이 틀린 숫자, 슬라이드끼리 안 맞는 곳처럼 분명한 오류뿐이다.
5. **HTML·CSS를 직접 쓰지 않는다.** 아래 「고정 코드」를 파일로 저장해서 그대로 실행한다. 색·글꼴·레이아웃·스크립트를 고치거나 "더 보기 좋게" 바꾸지 않는다. 내가 쓰는 것은 `notes.json`(요약 내용)뿐이다.

## 첫 메시지 (대화에서 이 스킬을 처음 쓸 때 항상)

처음 쓰는 사람도 이 스킬이 무엇을 하는지 알 수 있도록, 대화에서 이 스킬을 처음 쓸 때는 **항상 아래 메시지로 시작한다.** 이 메시지 앞에는 `의문삐빅`을 붙이지 않는다.

```
📚 공부자료 만들기를 시작할게요! 필기한 수업 PDF를 올리고 아래 3가지를 알려 주세요 (4번은 있으면)

이 스킬은 수업 슬라이드를 이렇게 정리해 드려요.
- 왼쪽엔 필기가 담긴 원본 슬라이드, 오른쪽엔 쉬운 한국어 요약 (핵심 용어는 영어 같이 표기)
- 화면용 정리본 + 태블릿용 PDF (챕터마다 따로)

1. 과목명과 교재 여부
   - 교재 파일이 있으면 같이 올려 주세요. 필기에서 빠진 부분을 채우고 틀린 부분을 고칠 때 쓸게요.
     (교재가 두꺼우면 이번 범위에 해당하는 챕터만 올려도 돼요)
   - 파일이 없으면 교재명·몇 판인지만 알려 주셔도 돼요. 교재가 없는 수업이면 "없음"
2. 시험 유형 (단답·빈칸, 서술형, 객관식 등 / 문항 수도 알면 좋아요)
3. 이번에 정리할 챕터·슬라이드 범위
4. 작년 기출 주제나 교수님이 말씀하신 답안 규칙 (예: "주요 명사는 영어로")
```

- 사용자가 이미 PDF나 일부 정보를 줬더라도 이 메시지로 시작한다. 그 뒤에 받은 것은 확인했다고 짧게 적고, 아직 빠진 것만 다시 물은 다음 작업을 시작한다. 다 받았다면 메시지 뒤에 바로 정리를 시작한다.
- 같은 대화에서 두 번째 요청부터는 이 메시지를 다시 띄우지 않는다. 새로 필요한 정보(예: 다른 챕터 범위)만 묻는다.

## 자료 기준

- 시험이 수업 슬라이드에서 나온다고 보고 **슬라이드와 학생 필기를 1차 기준**으로 삼는다.
- 교재는 필기에서 빠진 부분을 채우거나 필기의 오타·잘못 이해한 곳을 바로잡을 때 쓴다. 교재로 고친 곳은 어디를 고쳤는지 표시한다. 슬라이드 내용이 교재와 다르면 슬라이드를 바꾸지 않고 교재 쪽을 함께 적는다(기본 원칙 4).
- 교수님이 같은 슬라이드의 수정본을 낸 경우 최신본을 기준으로 하되, 어느 것이 최신인지 애매하면 `의문삐빅`으로 묻는다.
- 수업본에 수정본의 일부 슬라이드만 끼워 넣어야 하면(예: "1028 버전 4번째 슬라이드만 1026 버전 4쪽 뒤에") `merge_pages.py`로 PDF 하나를 만든 뒤 그 PDF로 정리한다. 스크립트가 출력하는 '결과 쪽 ← 원본 쪽' 표를 보고 끼워 넣은 쪽에 `src`를 적는다. 사용자가 말하지 않은 슬라이드는 넣지 않는다(빠진 것 같으면 `의문삐빅`으로 묻는다).

### 교재 상황별 처리

- **교재 파일을 받은 경우**: 교재 전체를 읽지 말고, 이번 슬라이드 범위에 해당하는 챕터·페이지를 찾아 그 부분만 대조한다. 교재 쪽 범위는 **장 소개(`desc`)에만 한 번** 적는다(예: "· 교재 p.33–51"). 칸마다 쪽수를 달지 않는다. 교재 그림·표를 가리킬 때만 "교재 Exhibit 3-3"처럼 번호를 적는다. 교재로 채우거나 고친 곳은 `plus`(교재 연결) 칸에 넣는다. 슬라이드에 대응하는 부분을 교재에서 찾을 수 없으면 `의문삐빅`으로 묻는다.
- **교재 이름만 받은 경우**: 슬라이드와 필기만으로 정리한다. 교재 내용을 기억에 의존해 채우지 않는다. 필기가 비거나 틀린 것 같아 교재 확인이 필요한 곳이 있으면 `원문첨부해줘삐빅`을 출력하고 해당 챕터 첨부를 요청한다.
- **교재가 없는 수업**: 슬라이드와 필기만으로 정리한다. 덧붙이는 설명은 `plus`(보충) 칸에 넣는다.

## 정리본 형식 (고정 코드가 만들어 줌)

- **화면용**: 왼쪽 원본 슬라이드(스크롤해도 고정, 누르면 확대), 오른쪽 설명 카드. 위쪽 바에 장 이동 버튼과 **설명 가리기**(복습 모드) 버튼. 좁은 화면에서는 위아래로 쌓임.
- **태블릿용 PDF**: A4 가로. 1쪽 목차(제목 누르면 이동), 이후 슬라이드 1장 = 1쪽. 쪽마다 오른쪽 위 ‘목차’ 버튼. **챕터마다 별개 파일**, 이름 예: `자동차동력공학_기말노트_1장_TechShift.pdf` (과목_시험노트_장_주제)
- 설명 카드 구성: 번호 → 제목 → 쉬운 설명 → 핵심 용어 칩(영어 + 한국어 뜻) → 강조 칸
  - 파랑 **시험 포인트**(`exam`) / 노랑 **필기 체크**(`note`) / 초록 **교재 연결** 또는 **보충**(`plus`, 교재 유무에 따라 이름이 자동으로 바뀜)
  - 교수님 강조(“시험”, 별표, 밑줄)는 제목에 표시하지 않고 **시험 포인트 칸**에 “필기에 ‘시험’ 표시”처럼 적는다.
- 번호: 보통 `3-01`. 슬라이드가 100장 이상인 장이 하나라도 있으면 전체가 `#1-001` 형식(자동).
- (선택) **장 안 묶음**: 한 장(덱)이 길고 Part가 나뉘어 있으면 `sections`로 묶는다(예: 도입 / Part A / Part B). 화면 맨 위에 묶음 바로가기, PDF 목차도 묶음별로 나뉜다.
- (선택) **수업 진도 표시**: 필기에 “첫째시간”, “여기까지 언급함”, “외울 필요 없음”, “넘어감” 같은 메모가 있으면 `tag`로 슬라이드 아래에 주황 표시를 단다. 다른 슬라이드에는 진도 메모가 있는데 이 슬라이드만 없으면 “수업 표시 없음”, 예전 버전 슬라이드면 “구버전”이라고 단다.
- (선택) **원본 쪽 표시**: 수정본 슬라이드를 끼워 넣어서 쪽 번호가 원본과 달라지면 `src`에 “수업본 p.5”, “10/28 수정본 p.4”처럼 적는다.

## 만드는 방법

1. **환경 확인**: 코드를 실행할 수 있어야 한다. `python3`, Pillow, `pdftoppm` 또는 PyMuPDF, Playwright(Chromium), 한글 글꼴이 필요하다. 없으면 설치한다.
   ```
   pip install pillow pymupdf pypdf playwright && playwright install chromium
   fc-list :lang=ko   # 비어 있으면 한글 글꼴 설치: apt-get install -y fonts-noto-cjk
   ```
   설치가 안 되는 환경이면(인터넷 차단 등) 억지로 다른 방식으로 만들지 말고, 무엇이 없어서 못 만드는지 사용자에게 말한다.
2. **고정 코드 저장**: 아래 「고정 코드」의 각 블록을 적힌 경로 그대로 `study-notes-kit/` 폴더에 저장한다(한 글자도 바꾸지 않는다).
3. **슬라이드 렌더링**: 챕터마다
   `python3 study-notes-kit/scripts/render_slides.py 강의.pdf work/img/ch03`
   (수정본 슬라이드를 끼워 넣어야 하면 먼저 `python3 study-notes-kit/scripts/merge_pages.py 수업본_합본.pdf 수업본.pdf:1-4 수정본.pdf:4 수업본.pdf:5-128`로 합친 뒤 그 PDF를 렌더링한다.)
4. **슬라이드 읽기**: 이미지를 한 장씩 **직접 보고**(텍스트 추출만 믿지 말고 필기까지 확인) 요약한다. 필기가 안 읽히면 추측하지 말고 필기 체크 칸에 “확인 필요”로 남긴 뒤 계속한다(질문은 전달할 때 `의문삐빅`으로 한꺼번에).
   - **숫자 검산**: 계산 예제, 공식에 숫자를 넣은 값, 그래프에서 읽은 비율·합계는 직접 다시 계산해 본다. 맞으면 전달 메시지에 '검산한 곳'으로 알리고, 안 맞으면 기본 원칙 4대로 처리한다.
5. **notes.json 작성**: `work/notes.json`에 아래 「notes.json 형식」대로 요약을 쓴다. PDF의 **모든 쪽**을 넣는다.
6. **빌드**:
   ```
   python3 study-notes-kit/scripts/build.py work/notes.json        # 화면용 index.html + 챕터별 print_*.html
   python3 study-notes-kit/scripts/topdf.py work/notes.json        # 챕터별 PDF
   ```
   build.py는 notes.json에 문제(빠진 쪽, 이미지 없음, 잘못된 칸 종류)가 있으면 ❌로 멈춘다. topdf.py가 ⚠️로 알려 준 "넘친 쪽"·"목차 잘림"도 notes.json을 고쳐서 다시 빌드한다.
7. **확인**: PDF 몇 쪽(목차, 처음, 중간, 마지막)을 이미지로 렌더링해서 직접 본다. 이미지 누락, 글자 깨짐(□), 좌우 짝이 어긋난 곳이 없는지 본다.
8. **전달**: 결과물과 함께 메시지에 아래를 슬라이드 번호와 같이 적는다. 해당 내용이 없는 항목은 뺀다.
   ① 시험 관련 필기(예: “기말고사 이런식으로 나옴”)와 기출 주제가 나온 슬라이드
   ② 고친 곳 목록(`원래 → 고친 것`)
   ③ 슬라이드 빈칸을 채운 곳과 내가 만든 예시
   ④ 교재와 다른 곳(교재가 있을 때)
   ⑤ 수업에서 넘어간 슬라이드(“넘어감”, “skip” 등)
   ⑥ 검산한 곳과 결과
   ⑦ 맨 끝에 확인이 필요한 곳을 `의문삐빅` 질문 목록으로
   - Claude에서 아티팩트(웹 페이지 게시)를 쓸 수 있으면: `index.html`과 `img/` 폴더 이미지를 함께 게시한다(이미지 경로 유지).
   - 아티팩트가 없는 환경(ChatGPT 등): `build.py work/notes.json --inline`으로 이미지가 들어간 HTML 한 파일을 만들어 PDF와 함께 파일로 준다.
   - PDF가 30MB를 넘으면 `render_slides.py ... --max-width 1200 --quality 70`으로 다시 렌더링한다. 확대해서 손글씨가 보이는지 확인한다.
9. **답을 받은 뒤**: `의문삐빅` 질문에 답을 받으면 notes.json을 고친다. 고칠 필요가 없으면 해당 칸의 “확인 필요”를 “확인 완료: (답 내용)”으로 바꾼다. 다시 빌드해서 화면용 정리본을 새로 게시하고, 바뀐 장의 PDF만 다시 보낸다.

## notes.json 형식

```json
{
  "doc_title": "공학설계개론 기말 노트",
  "course": "공학설계개론",
  "subtitle": "Product Design and Development · 3–4장 · 수업 슬라이드 + 쉬운 설명",
  "textbook": true,
  "intro": ["오른쪽 설명의 정의·단계·숫자는 교재(Ulrich & Eppinger 5판) 원문과 대조했어요."],
  "chapters": [
    {
      "id": "ch3", "label": "3장", "prefix": "3", "eyebrow": "Chapter 3",
      "title": "Opportunity Identification",
      "desc": "한 줄 장 소개 · 교재 p.범위",
      "img_dir": "img/ch03",
      "pdf_name": "공학설계개론_기말노트_3장_OpportunityIdentification.pdf",
      "sections": [
        {"from": 1, "title": "도입: 기회란 무엇인가", "eyebrow": "Introduction", "desc": "한 줄 소개"},
        {"from": 12, "title": "Part A: 기회 식별 6단계", "eyebrow": "Part A"}
      ],
      "slides": [
        {
          "n": 5,
          "title": "Effective Opportunity Tournaments — 토너먼트를 잘하는 3가지 방법",
          "tag": "첫째시간",
          "src": "수업본 p.5",
          "body": "<p>…</p><ul><li><b>…</b></li></ul>",
          "terms": [["Average quality", "평균 품질"], ["Variance", "품질의 분산"]],
          "calls": [["exam", "필기에 ‘시험’ 표시. …"], ["note", "필기 ‘Adop’ → <b>Adopt</b>(오타)."], ["plus", "… (교재 Exhibit 3-3)"]]
        }
      ]
    }
  ]
}
```

| 필드 | 뜻 |
|---|---|
| `textbook` | (최상위) 교재 파일로 대조했으면 true, 교재가 없거나 이름만 받았으면 false |
| `desc` | (장) 한 줄 장 소개. 교재가 있으면 끝에 `· 교재 p.시작–끝` |
| `sections` | (장, 선택) 장 안 묶음. `from`은 그 묶음의 첫 슬라이드 번호. 없으면 생략 |
| `n` | PDF 쪽 번호(= 이미지 p-00n.jpg). **모든 쪽**을 넣는다(표지·목차도 생략하지 않음, 내용이 없으면 body 한 줄) |
| `title` | 슬라이드 제목. 영어 제목이면 `영어 — 한국어 풀이` |
| `tag` | (선택) 필기의 수업 진도 메모(“첫째시간”, “외울 필요 없음” 등) |
| `src` | (선택) 원본 쪽 표시. 수정본을 끼워 넣어 쪽 번호가 달라질 때만 |
| `body` | 쉬운 한국어 설명. 쓸 수 있는 태그: `<p> <ul> <ol> <li> <b> <em> <br>`, 표 `<table> <tr> <th> <td>`, 첨자 `<sub> <sup>`. 이 밖의 태그(div, span, img, style 등)를 쓰면 build.py가 ❌로 멈춘다. `calls` 내용도 같다 |
| `terms` | 핵심 용어 `[영어, 한국어 뜻]`. 슬라이드당 2~5개 |
| `calls` | 강조 칸 `[종류, 내용]`. 종류는 `exam`(시험 포인트) `note`(필기 체크) `plus`(교재 연결/보충) 세 가지뿐 |
| `footer` | (최상위, 선택) 화면용 정리본 맨 아래 한 줄. 예: "출처: 수업 슬라이드 Chapter3_s_2026" |

### 요약 작성 기준

- 말투: “~예요/~해요” 체, 짧은 문장. 한 슬라이드 body는 2~6문장 또는 불릿 3~6개(PDF 한 쪽에 들어가야 함).
- 영어 용어: `한국어(English)` 또는 `<b>English</b>: 한국어 풀이`.
- 식과 표: 기호의 첨자는 `V<sub>TDC</sub>`, `B<sup>2</sup>`처럼 쓴다(`V_TDC`로 쓰지 않는다). 비교·분류·단계별 값은 `<table>`로 정리하고 첫 줄은 `<th>`로 쓴다. 표도 PDF 한 쪽에 들어가도록 짧게 쓴다.
- 시험 유형별
  - 단답·빈칸: 정답이 될 단어를 `<b>`로. 목록·순서는 `<ol>`로.
  - 서술형: `exam` 칸에 시험에 그대로 쓸 수 있는 1~2문장 정의.
  - 객관식: 헷갈리는 짝(비슷한 용어, 반대 개념)을 `exam` 칸에 대비해서.
- 기출·답안 규칙을 받았으면: 기출 주제가 나온 슬라이드의 `exam` 칸에 “작년 기출에 ‘○○’가 나왔어요”라고 적는다. 교수님 답안 규칙(예: 주요 명사는 영어로)은 `exam` 칸에 쓰는 정의 문장에도 지킨다.
- 슬라이드 빈칸을 내가 채웠으면 반드시 `note` 칸에 “제가 채운 답이에요”라고 밝힌다.
- 필기에 학생이 적은 질문(예: “reducer를 쓴다는 건 기어비가 하나라는 뜻?”)이 있으면 `note` 칸에 “필기 질문: … → 답”으로 답한다. 슬라이드 밖 지식으로 답했으면 그렇다고 밝힌다.
- 필기·슬라이드의 오타나 틀린 내용은 설명에 고쳐 쓰고, `note` 칸에 ‘원래 표기 → 고친 표기’와 이유를 남긴다(기본 원칙 4).
- 판단이 안 되는 곳은 `note` 칸에 “확인 필요”라고 쓰고 고치지 않는다.

### 예시 (실제 정리본의 한 장 — 말투와 분량의 기준)

```json
{
  "n": 13,
  "title": "Step 1. Establish a Charter (헌장 수립)",
  "body": "<p><b>Innovation charter</b>는 혁신 활동의 <b>목표(goals)</b>를 밝히고 <b>경계 조건(boundary conditions)</b>을 정해요.</p><p>제품의 mission statement와 비슷하지만 <b>조금 더 넓어요</b>(필기: <em>~mission statement for a new product</em>).</p><ul><li>physical product → 소프트웨어·서비스가 아닌 실물</li><li>cat toy category → 고양이 장난감 분야로 한정</li><li>within about a year → 개발 기간이 긴 기회는 제외</li></ul>",
  "terms": [["Innovation charter", "혁신 헌장"], ["Boundary conditions", "경계 조건"]],
  "calls": [
    ["exam", "charter의 정의(<b>articulates goals and establishes the boundary conditions</b>)와 mission statement와의 관계(비슷하지만 더 넓음)를 쓸 수 있어야 해요."],
    ["plus", "교재 권고: charter는 팀이 편하게 느끼는 것보다 <b>조금 더 넓게</b> 잡아요. 아이디어를 만드는 건 싸고 나중에 좁히는 건 쉬워요."]
  ]
}
```

## (선택) 다른 AI로 교차검증용 자료를 만들 때

사용자가 다른 LLM에게 교차검증이나 질문을 하려고 자료를 요청하면, 이 환경과 상대 환경의 차이도 함께 안내한다.

- 상대 AI에서 웹 검색을 반드시 켜야 하는 경우
- 학습 시점 이후 정보라 상대 AI가 모를 수 있는 경우
- 원문 화면에 안 보이는 데이터(필기, 이미지 속 수치 등)라서 상대 AI가 "확인 불가"라고 답할 수 있는 경우

## 고정 코드

아래 블록을 `study-notes-kit/` 아래 적힌 경로에 **그대로** 저장한다. 수정 금지.

### study-notes-kit/assets/screen.css
```css
/* 화면용 정리본 스타일 — 왼쪽 원본 슬라이드(스크롤 시 고정), 오른쪽 설명 카드. 좁은 화면에선 위아래로 쌓임.
   이 파일은 고정 디자인이다. 색·글꼴·간격을 바꾸지 말 것(결과물을 어디서 만들든 똑같이 보이게 하기 위함). */
:root{
  --paper:#eef1f4; --surface:#ffffff; --ink:#17202b; --muted:#5a6575; --line:#d6dce4;
  --accent:#2a52c4; --accent-soft:#e7edfb;
  --amber:#9a5a08; --amber-soft:#fbf0de;
  --green:#2c7151; --green-soft:#e3f2ea;
  --chip:#f1f3f7;
  --f-body:"IBM Plex Sans KR","Noto Sans KR","Noto Sans CJK KR","Apple SD Gothic Neo","Malgun Gothic",system-ui,sans-serif;
  --f-mono:"IBM Plex Mono",ui-monospace,"SFMono-Regular",Menlo,monospace;
  --hdr:56px;
}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){
  --paper:#0f1318; --surface:#171d25; --ink:#e5e9ef; --muted:#9aa4b2; --line:#2a333f;
  --accent:#86a2ff; --accent-soft:#1d2742;
  --amber:#e3a54f; --amber-soft:#2e2414;
  --green:#6fc79c; --green-soft:#15291f;
  --chip:#202833; color-scheme:dark}}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
body{background:var(--paper);color:var(--ink);font-family:var(--f-body);font-size:15.5px;line-height:1.7;margin:0;word-break:keep-all;overflow-wrap:anywhere}
.wrap{max-width:1320px;margin:0 auto;padding-left:max(20px,env(safe-area-inset-left,0px));padding-right:max(20px,env(safe-area-inset-right,0px))}
header.top{position:sticky;top:0;z-index:20;background:color-mix(in srgb,var(--paper) 88%,transparent);backdrop-filter:blur(8px);border-bottom:1px solid var(--line)}
header.top .wrap{display:flex;align-items:center;gap:14px;min-height:var(--hdr);flex-wrap:wrap;padding-block:8px}
.brand{font-weight:700;font-size:16px;letter-spacing:-.01em;margin-right:auto}
.brand small{display:block;font-weight:400;font-size:12px;color:var(--muted);letter-spacing:0}
nav.chap{display:flex;gap:6px;flex-wrap:wrap}
nav.chap a,.btn{font:inherit;font-size:13.5px;font-weight:600;color:var(--ink);text-decoration:none;border:1px solid var(--line);background:var(--surface);padding:6px 12px;border-radius:999px;cursor:pointer;line-height:1.3}
nav.chap a:hover,.btn:hover{border-color:var(--accent);color:var(--accent)}
.btn[aria-pressed="true"]{background:var(--accent);border-color:var(--accent);color:var(--surface)}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}

.intro{padding-block:28px 8px}
.intro h1{font-size:clamp(24px,3.2vw,34px);line-height:1.25;letter-spacing:-.02em;margin:0 0 10px;text-wrap:balance}
.intro p{margin:0 0 6px;color:var(--muted);max-width:68ch}
.legend{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}
.legend span{font-size:12.5px;font-weight:600;padding:3px 10px;border-radius:6px}
.lg-exam{background:var(--accent-soft);color:var(--accent)}
.lg-note{background:var(--amber-soft);color:var(--amber)}
.lg-plus{background:var(--green-soft);color:var(--green)}

section.chapter{padding-block:28px 12px}
.chap-head{border-top:2px solid var(--ink);padding-top:14px;margin-bottom:18px}
.chap-head .eyebrow{font-family:var(--f-mono);font-size:12px;letter-spacing:.08em;text-transform:uppercase;color:var(--muted)}
.chap-head h2,.chap-head h3{font-size:clamp(21px,2.6vw,27px);margin:2px 0 4px;letter-spacing:-.015em;text-wrap:balance}
.chap-head.sub{border-top-width:1px;margin-top:14px;scroll-margin-top:calc(var(--hdr) + 12px)}
.chap-head.sub h3{font-size:clamp(18px,2.2vw,22px)}
.secs{display:flex;flex-wrap:wrap;gap:6px;margin-top:10px}
.secs a{font-size:13px;font-weight:600;color:var(--ink);text-decoration:none;border:1px solid var(--line);border-radius:6px;padding:3px 9px;background:var(--chip)}
.secs a:hover{border-color:var(--accent);color:var(--accent)}
.chap-head p{margin:0;color:var(--muted)}
.jump{display:flex;flex-wrap:wrap;gap:4px;margin-top:12px}
.jump a{font-family:var(--f-mono);font-size:12px;color:var(--muted);text-decoration:none;border:1px solid var(--line);border-radius:5px;padding:2px 7px;font-variant-numeric:tabular-nums}
.jump a:hover{color:var(--accent);border-color:var(--accent)}

article.slide{display:grid;grid-template-columns:minmax(0,1.12fr) minmax(0,1fr);gap:22px;padding-block:22px;border-bottom:1px solid var(--line);scroll-margin-top:calc(var(--hdr) + 12px)}
.fig{position:sticky;top:calc(var(--hdr) + 14px);align-self:start;margin:0}
.fig button{display:block;width:100%;padding:0;border:1px solid var(--line);border-radius:8px;overflow:hidden;background:#fff;cursor:zoom-in}
.fig img{display:block;width:100%;height:auto}
.fig figcaption{font-family:var(--f-mono);font-size:12px;color:var(--muted);margin-top:6px;display:flex;justify-content:space-between;gap:8px;align-items:center}
.tag{font-family:var(--f-body);font-size:11.5px;font-weight:600;background:var(--amber-soft);color:var(--amber);border-radius:5px;padding:1px 7px}
.explain{min-width:0;position:relative}
.explain .num{font-family:var(--f-mono);font-size:12px;color:var(--accent);letter-spacing:.04em;font-variant-numeric:tabular-nums}
.explain h3{font-size:19px;line-height:1.4;margin:2px 0 10px;letter-spacing:-.01em;text-wrap:balance}
.explain p{margin:0 0 10px}
.explain ul,.explain ol{margin:0 0 12px;padding-left:1.1em;display:grid;gap:5px}
.explain li::marker{color:var(--accent)}
.explain b{font-weight:650}
.explain em{font-style:normal;background:var(--accent-soft);padding:0 3px;border-radius:3px}
.explain ul ul,.explain ol ol,.explain ul ol,.explain ol ul{margin:5px 0 0}
.explain sub,.explain sup{line-height:0}
.explain table{border-collapse:collapse;width:100%;font-size:13.5px;margin:0 0 12px;display:block;overflow-x:auto}
.explain th,.explain td{border:1px solid var(--line);padding:5px 8px;text-align:left;vertical-align:top}
.explain th{background:var(--chip);font-weight:600}
.terms{display:flex;flex-wrap:wrap;gap:6px;margin:4px 0 12px}
.terms:empty{display:none}
.terms span{font-size:13px;background:var(--chip);border:1px solid var(--line);border-radius:6px;padding:2px 8px;line-height:1.5}
.terms span i{font-style:normal;font-family:var(--f-mono);font-size:12.5px;color:var(--ink);font-weight:500}
.terms span small{color:var(--muted);font-size:12.5px;margin-left:5px}
.call{border-radius:8px;padding:10px 13px;margin:0 0 10px;font-size:14.5px}
.call .lab{display:block;font-size:12px;font-weight:700;letter-spacing:.04em;margin-bottom:2px}
.call.exam{background:var(--accent-soft)} .call.exam .lab{color:var(--accent)}
.call.note{background:var(--amber-soft)} .call.note .lab{color:var(--amber)}
.call.plus{background:var(--green-soft)} .call.plus .lab{color:var(--green)}

/* 가리기 모드 */
body.quiz .explain .body{filter:blur(7px);user-select:none;pointer-events:none;transition:filter .2s}
body.quiz .explain.show .body{filter:none;user-select:auto;pointer-events:auto}
.peek{display:none}
body.quiz .explain:not(.show) .peek{display:block;position:absolute;inset:44px 0 auto 0;text-align:center;z-index:2}
.peek button{font:inherit;font-size:13.5px;font-weight:600;background:var(--surface);color:var(--accent);border:1px solid var(--accent);border-radius:999px;padding:6px 14px;cursor:pointer}

/* 확대 보기 */
.lb{position:fixed;inset:0;z-index:50;background:rgba(8,10,14,.86);display:flex;align-items:center;justify-content:center;padding:16px;cursor:zoom-out}
.lb[hidden]{display:none}
.lb img{max-width:min(1400px,100%);max-height:100%;border-radius:6px;background:#fff}

footer{padding-block:28px 40px;color:var(--muted);font-size:13px}

@media (max-width:560px){.wrap{padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}}
@media (max-width:900px){
  article.slide{grid-template-columns:minmax(0,1fr);gap:14px}
  .fig{position:static}
  nav.chap a,.btn{padding:5px 10px}
}
```

### study-notes-kit/assets/screen.js
```js
(function(){
  var b=document.body, t=document.getElementById('quizBtn');
  var KEY='study-notes-quiz:'+document.title;
  function setQuiz(on){b.classList.toggle('quiz',on);t.setAttribute('aria-pressed',on?'true':'false');
    try{localStorage.setItem(KEY,on?'1':'0')}catch(e){}}
  var saved=null; try{saved=localStorage.getItem(KEY)}catch(e){}
  setQuiz(saved==='1');
  t.addEventListener('click',function(){
    document.querySelectorAll('.explain.show').forEach(function(x){x.classList.remove('show')});
    setQuiz(!b.classList.contains('quiz'));});
  document.addEventListener('click',function(e){
    var p=e.target.closest('.peek button'); if(p){p.closest('.explain').classList.add('show');return}
    var f=e.target.closest('.fig button');
    if(f){var lb=document.getElementById('lb');lb.querySelector('img').src=f.querySelector('img').src;
      lb.querySelector('img').alt=f.querySelector('img').alt;lb.hidden=false;return}
    if(e.target.closest('#lb')){document.getElementById('lb').hidden=true}
  });
  document.addEventListener('keydown',function(e){if(e.key==='Escape')document.getElementById('lb').hidden=true});
})();
```

### study-notes-kit/assets/print.css
```css
/* 태블릿용 PDF 스타일 — A4 가로, 1쪽 목차, 이후 슬라이드 1장 = 1쪽.
   고정 디자인이다. 색·글꼴·크기를 바꾸지 말 것. 글자 크기는 topdf.py가 쪽마다 자동으로 줄인다(최소 7.6pt). */
@page{size:297mm 210mm;margin:0}
:root{
  --ink:#17202b; --muted:#5a6575; --line:#d6dce4;
  --accent:#2a52c4; --accent-soft:#e7edfb;
  --amber:#9a5a08; --amber-soft:#fbf0de;
  --green:#2c7151; --green-soft:#e3f2ea;
  --chip:#f1f3f7;
  --f:"Noto Sans CJK KR","Noto Sans KR","IBM Plex Sans KR","NanumGothic","Apple SD Gothic Neo","Malgun Gothic",sans-serif;
  --fm:"IBM Plex Mono","DejaVu Sans Mono",monospace;
}
*{box-sizing:border-box}
html,body{margin:0;padding:0;background:#fff;color:var(--ink);font-family:var(--f);-webkit-print-color-adjust:exact;print-color-adjust:exact;word-break:keep-all;overflow-wrap:anywhere}
a{color:inherit;text-decoration:none}
.page{width:297mm;height:210mm;padding:9mm 11mm 8mm;display:flex;flex-direction:column;page-break-after:always;break-after:page;overflow:hidden;position:relative}
.page:last-child{page-break-after:auto;break-after:auto}
.bar{display:flex;align-items:center;gap:10px;font-size:9pt;color:var(--muted);border-bottom:1px solid var(--line);padding-bottom:2.5mm;margin-bottom:4mm}
.bar span:first-child{margin-right:auto;font-weight:600}
.bar .pn{font-family:var(--fm)}
.bar a{border:1px solid var(--line);border-radius:99px;padding:.5mm 3mm;color:var(--accent);font-weight:600}
.grid{flex:1;min-height:0;display:grid;grid-template-columns:minmax(0,1.12fr) minmax(0,1fr);gap:7mm}
.fig{margin:0;min-height:0;display:flex;flex-direction:column}
.fig img{width:100%;max-height:170mm;object-fit:contain;object-position:top left;border:1px solid var(--line);border-radius:2mm;background:#fff}
.fig figcaption{font-family:var(--fm);font-size:8pt;color:var(--muted);margin-top:1.5mm;display:flex;justify-content:space-between;gap:3mm;align-items:center}
.tag{font-family:var(--f);font-weight:600;background:var(--amber-soft);color:var(--amber);border-radius:1mm;padding:0 2mm}
.explain{min-height:0;overflow:hidden;font-size:var(--fs,11pt);line-height:1.6}
.explain .num{font-family:var(--fm);font-size:.78em;color:var(--accent)}
.explain h3{font-size:1.3em;line-height:1.35;margin:0 0 .6em;letter-spacing:-.01em}
.explain p{margin:0 0 .6em}
.explain ul,.explain ol{margin:0 0 .7em;padding-left:1.1em}
.explain li{margin-bottom:.25em}
.explain li::marker{color:var(--accent)}
.explain b{font-weight:700}
.explain em{font-style:normal;background:var(--accent-soft);padding:0 .2em;border-radius:.2em}
.explain ul ul,.explain ol ol,.explain ul ol,.explain ol ul{margin:.25em 0 0}
.explain sub,.explain sup{line-height:0}
.explain table{border-collapse:collapse;width:100%;table-layout:fixed;font-size:.86em;margin:0 0 .6em}
.explain th,.explain td{border:1px solid var(--line);padding:.25em .45em;text-align:left;vertical-align:top}
.explain th{background:var(--chip)}
.terms{display:flex;flex-wrap:wrap;gap:.35em;margin:.2em 0 .7em}
.terms:empty{display:none}
.terms span{font-size:.86em;background:var(--chip);border:1px solid var(--line);border-radius:.35em;padding:.05em .5em}
.terms span i{font-style:normal;font-family:var(--fm);font-weight:500}
.terms span small{color:var(--muted);margin-left:.35em;font-size:1em}
.call{border-radius:.45em;padding:.5em .75em;margin:0 0 .55em;font-size:.94em}
.call .lab{display:block;font-size:.8em;font-weight:700;letter-spacing:.04em}
.call.exam{background:var(--accent-soft)} .call.exam .lab{color:var(--accent)}
.call.note{background:var(--amber-soft)} .call.note .lab{color:var(--amber)}
.call.plus{background:var(--green-soft)} .call.plus .lab{color:var(--green)}
/* PDF 사이드바 목차(outline)용 장 제목. 화면에는 안 보이게 */
.secmark{position:absolute;left:0;top:0;font-size:1px;color:transparent;margin:0}
/* 목차 쪽 */
.cover h1{font-size:20pt;margin:0 0 2mm;letter-spacing:-.02em}
.cover .sub{font-size:10pt;color:var(--muted);margin:0 0 3mm}
.legend{display:flex;gap:2mm;margin-bottom:4mm}
.legend span{font-size:8.5pt;font-weight:700;padding:.5mm 2.5mm;border-radius:1mm}
.lg-exam{background:var(--accent-soft);color:var(--accent)}
.lg-note{background:var(--amber-soft);color:var(--amber)}
.lg-plus{background:var(--green-soft);color:var(--green)}
.toc{list-style:none;padding:0;margin:0;columns:3;column-gap:8mm;font-size:var(--tfs,8.5pt);line-height:1.45;flex:1;min-height:0;overflow:hidden}
.toc li{break-inside:avoid}
.toc ol{margin:0;padding:0;list-style:none}
.toc .tsec{font-weight:700;color:var(--ink);margin:1.2mm 0 .6mm;break-after:avoid}
.toc .tsec:first-child{margin-top:0}
.toc .tn{font-family:var(--fm);color:var(--accent);margin-right:2mm}
```

### study-notes-kit/scripts/merge_pages.py
```python
#!/usr/bin/env python3
"""여러 PDF에서 쪽을 골라 순서대로 이어 붙인다(교수님 수정본 슬라이드를 수업본에 끼워 넣을 때).

사용법:
  python3 merge_pages.py 결과.pdf 수업본.pdf:1-4 수정본.pdf:4 수업본.pdf:5-128

- 'a-b'는 a쪽부터 b쪽까지, 'n'은 한 쪽(1부터 셈).
- 다 만든 뒤 결과의 쪽마다 원본 쪽과 글자가 같은지 확인하고, '결과 쪽 ← 원본 쪽' 표를 출력한다.
  이 표를 보고 notes.json의 src(예: "10/28 수정본 p.4")를 적는다.
- 필요: pip install pypdf
"""
import os, sys

def parse(spec):
    path, rng = spec.rsplit(":", 1)
    a, _, b = rng.partition("-")
    return path, int(a), int(b or a)

def main():
    if len(sys.argv) < 3: sys.exit(__doc__)
    from pypdf import PdfReader, PdfWriter
    out, specs = sys.argv[1], [parse(x) for x in sys.argv[2:]]
    readers, w, mapping = {}, PdfWriter(), []
    for path, a, b in specs:
        r = readers.setdefault(path, PdfReader(path))
        if not (1 <= a <= b <= len(r.pages)):
            sys.exit(f"❌ {path}는 {len(r.pages)}쪽이에요. {a}-{b}쪽을 가져올 수 없어요.")
        for i in range(a, b + 1):
            w.add_page(r.pages[i - 1]); mapping.append((path, i))
    w.write(out)
    res, bad = PdfReader(out), []
    for k, (path, i) in enumerate(mapping, 1):
        if (res.pages[k - 1].extract_text() or "") != (readers[path].pages[i - 1].extract_text() or ""):
            bad.append(k)
    print(f"✅ {out} ({len(mapping)}쪽)")
    for k, (path, i) in enumerate(mapping, 1):
        if k == 1 or mapping[k - 2][0] != path or mapping[k - 2][1] != i - 1:
            j = k
            while j < len(mapping) and mapping[j][0] == path and mapping[j][1] == mapping[j - 1][1] + 1: j += 1
            print(f"   결과 p.{k}–{j} ← {os.path.basename(path)} p.{i}–{mapping[j - 1][1]}" if j > k else f"   결과 p.{k} ← {os.path.basename(path)} p.{i}")
    if bad: print("   ⚠️ 원본과 글자가 다른 쪽:", bad)

if __name__ == "__main__":
    main()
```

### study-notes-kit/scripts/render_slides.py
```python
#!/usr/bin/env python3
"""수업 PDF → 슬라이드 이미지(p-001.jpg, p-002.jpg …).

사용법:
  python3 render_slides.py 강의.pdf img/ch03 [--dpi 150] [--max-width 1500] [--quality 78]

- 필기가 읽히도록 기본 150dpi로 렌더링한 뒤, 가로 최대 1500px·JPEG 품질 78로 줄인다.
  (이 값이면 확대해도 손글씨가 보이고, 100쪽 넘는 PDF도 대략 15~20MB 안에 들어온다)
- pdftoppm(poppler)이 있으면 그걸 쓰고, 없으면 PyMuPDF(fitz)를 쓴다.
"""
import argparse, glob, os, shutil, subprocess, sys, tempfile

def render(pdf, tmp, dpi):
    if shutil.which("pdftoppm"):
        subprocess.run(["pdftoppm", "-r", str(dpi), "-png", pdf, os.path.join(tmp, "raw")], check=True)
        files = sorted(glob.glob(os.path.join(tmp, "raw-*.png")), key=lambda f: int(f.rsplit("-", 1)[1].split(".")[0]))
        return files
    try:
        import fitz  # PyMuPDF
    except ImportError:
        sys.exit("pdftoppm도 PyMuPDF도 없어요. `pip install pymupdf` 또는 poppler-utils를 설치하세요.")
    doc = fitz.open(pdf)
    files = []
    for i, page in enumerate(doc, 1):
        f = os.path.join(tmp, f"raw-{i}.png")
        page.get_pixmap(dpi=dpi).save(f)
        files.append(f)
    return files

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("pdf"); ap.add_argument("outdir")
    ap.add_argument("--dpi", type=int, default=150)
    ap.add_argument("--max-width", type=int, default=1500)
    ap.add_argument("--quality", type=int, default=78)
    a = ap.parse_args()
    from PIL import Image
    os.makedirs(a.outdir, exist_ok=True)
    with tempfile.TemporaryDirectory() as tmp:
        files = render(a.pdf, tmp, a.dpi)
        for i, f in enumerate(files, 1):
            im = Image.open(f).convert("RGB")
            if im.width > a.max_width:
                im = im.resize((a.max_width, round(im.height * a.max_width / im.width)), Image.LANCZOS)
            im.save(os.path.join(a.outdir, f"p-{i:03d}.jpg"), quality=a.quality, optimize=True, progressive=True)
    total = sum(os.path.getsize(p) for p in glob.glob(os.path.join(a.outdir, "p-*.jpg")))
    print(f"{len(files)}쪽 → {a.outdir} ({total/1e6:.1f}MB)")

if __name__ == "__main__":
    main()
```

### study-notes-kit/scripts/build.py
```python
#!/usr/bin/env python3
"""notes.json → 화면용 정리본(index.html) + 챕터별 인쇄용 HTML(print_<id>.html).

사용법:
  python3 build.py notes.json [--inline]

- 출력은 notes.json과 같은 폴더에 생긴다. 이미지 경로(img_dir)는 notes.json 기준 상대 경로.
- --inline: 이미지를 HTML 안에 넣어서 파일 하나로 만든다(아티팩트·호스팅이 없는 환경에서 HTML 하나만 넘길 때).
- 디자인은 ../assets/screen.css, screen.js, print.css 에 고정돼 있다. 여기서 스타일을 바꾸지 말 것.
- notes.json 형식은 SKILL.md의 「notes.json 형식」 참고. 설명에 쓸 수 있는 태그는 ALLOWED에 있는 것뿐(표·첨자 포함).
"""
import argparse, base64, html, json, os, re, sys

HERE = os.path.dirname(os.path.abspath(__file__))
ASSETS = os.path.join(HERE, "..", "assets")
KINDS = ("exam", "note", "plus")
ALLOWED = {"p", "ul", "ol", "li", "b", "em", "table", "tr", "th", "td", "sub", "sup", "br"}

def esc(s): return html.escape(str(s), quote=True)
def read(p): return open(p, encoding="utf-8").read()

def labels(d):
    """초록 칸 이름은 교재가 있는 과목이면 '교재 연결', 없으면 '보충'."""
    tb = bool(d.get("textbook"))
    lab = {"exam": "시험 포인트", "note": "필기 체크", "plus": "교재 연결" if tb else "보충"}
    legend = ('<span class="lg-exam">시험 포인트</span>'
              + ('<span class="lg-note">필기 체크 · 오타, 빈칸 답, 교재에 없는 내용, 확인 필요</span>'
                 '<span class="lg-plus">교재 연결 · 슬라이드에 없는 보충</span>' if tb else
                 '<span class="lg-note">필기 체크 · 오타, 빈칸 답, 확인 필요</span>'
                 '<span class="lg-plus">보충 · 슬라이드 밖 일반 지식</span>'))
    return lab, legend

def load(path):
    d = json.load(open(path, encoding="utf-8"))
    base = os.path.dirname(os.path.abspath(path))
    problems = []
    for k in ("doc_title", "course", "chapters", "textbook"):
        if k not in d: problems.append(f"최상위 '{k}' 없음" + (" (교재가 있으면 true, 없으면 false)" if k == "textbook" else ""))
    for ch in d.get("chapters", []):
        cid = ch.get("id", "?")
        for k in ("id", "label", "title", "img_dir", "slides"):
            if k not in ch: problems.append(f"챕터 {cid}: '{k}' 없음")
        idir = os.path.join(base, ch.get("img_dir", ""))
        imgs = sorted(f for f in os.listdir(idir) if re.match(r"p-\d{3}\.jpg$", f)) if os.path.isdir(idir) else []
        if not imgs: problems.append(f"챕터 {cid}: 이미지 폴더 {idir}에 p-001.jpg 형식 이미지가 없음")
        ns = [s.get("n") for s in ch.get("slides", [])]
        for s in ch.get("slides", []):
            if not os.path.exists(os.path.join(idir, f"p-{s.get('n',0):03d}.jpg")):
                problems.append(f"챕터 {cid} 슬라이드 {s.get('n')}: 이미지 없음")
            for c in s.get("calls", []):
                if c[0] not in KINDS: problems.append(f"챕터 {cid} 슬라이드 {s.get('n')}: call 종류 '{c[0]}'는 exam/note/plus 중 하나여야 함")
            if "star" in s: problems.append(f"챕터 {cid} 슬라이드 {s.get('n')}: 'star'는 쓰지 않음. 강조는 exam 칸에")
            texts = [s.get("body", "")] + [c[1] for c in s.get("calls", [])]
            bad = sorted({t.lower() for x in texts for t in re.findall(r"</?([a-zA-Z][a-zA-Z0-9]*)", x)} - ALLOWED)
            if bad: problems.append(f"챕터 {cid} 슬라이드 {s.get('n')}: 쓸 수 없는 태그 {bad} (쓸 수 있는 태그: {' '.join(sorted(ALLOWED))})")
        missing = [i for i in range(1, len(imgs) + 1) if i not in ns]
        if missing: problems.append(f"챕터 {cid}: 정리 안 된 쪽 {missing} (내용 없는 쪽도 넣을 것)")
        secs = ch.get("sections", [])
        if secs and min(x["from"] for x in secs) != min(ns or [1]):
            problems.append(f"챕터 {cid}: 첫 section의 from이 첫 슬라이드 번호와 다름")
    if problems:
        sys.exit("❌ notes.json을 고친 뒤 다시 실행하세요:\n - " + "\n - ".join(problems))
    # 번호 형식: 한 장이라도 슬라이드가 100장 이상이면 전체를 #1-001 형식으로
    big = any(total(ch) >= 100 for ch in d["chapters"])
    for ch in d["chapters"]: ch["_big"] = big
    return d, base

def total(ch): return ch.get("total", max(s["n"] for s in ch["slides"]))
def num(ch, n):
    p = ch.get("prefix", ch["id"])
    return f"#{p}-{n:03d}" if ch.get("_big") else f"{p}-{n:02d}"
def sid(ch, n): return f'{ch["id"]}-{n:03d}'

def groups(ch):
    """[(section or None, [slides])]"""
    slides = sorted(ch["slides"], key=lambda s: s["n"])
    secs = sorted(ch.get("sections", []), key=lambda x: x["from"])
    if not secs: return [(None, slides)]
    out = []
    for i, sec in enumerate(secs):
        end = secs[i + 1]["from"] if i + 1 < len(secs) else 10**9
        out.append((sec, [s for s in slides if sec["from"] <= s["n"] < end]))
    return out

def img_src(base, ch, n, inline):
    rel = f"{ch['img_dir'].rstrip('/')}/p-{n:03d}.jpg"
    if not inline: return rel
    return "data:image/jpeg;base64," + base64.b64encode(open(os.path.join(base, rel), "rb").read()).decode()

def explain_inner(s, lab):
    terms = "".join(f"<span><i>{esc(a)}</i><small>{esc(b)}</small></span>" for a, b in s.get("terms", []))
    calls = "".join(f'<div class="call {k}"><span class="lab">{lab[k]}</span>{v}</div>' for k, v in s.get("calls", []))
    return f'{s.get("body","")}<div class="terms">{terms}</div>{calls}'

def caption_left(ch, s):
    return esc(s["src"]) if s.get("src") else f'{esc(ch["label"])} · {s["n"]} / {total(ch)}'

def jump(ch, slides):
    return "".join(f'<a href="#{esc(sid(ch, s["n"]))}">{s["n"]}</a>' for s in slides)

def build_screen(d, base, inline):
    lab, legend = labels(d)
    nav = "".join(f'<a href="#{esc(ch["id"])}">{esc(ch["label"])}</a>' for ch in d["chapters"])
    out = []
    for ch in d["chapters"]:
        gs = groups(ch); N = total(ch)
        if gs[0][0] is None:
            head_extra = f'<div class="jump" aria-label="{esc(ch["label"])} 슬라이드 바로가기">{jump(ch, gs[0][1])}</div>'
        else:
            head_extra = '<div class="secs">' + "".join(
                f'<a href="#{esc(ch["id"])}-s{i+1}">{esc(sec["title"])}</a>' for i, (sec, _) in enumerate(gs)) + "</div>"
        body = []
        for i, (sec, slides) in enumerate(gs):
            if sec is not None and slides:
                rng = f'{num(ch, slides[0]["n"])}–{num(ch, slides[-1]["n"]).split("-")[-1]}'
                body.append(f'''<div class="chap-head sub" id="{esc(ch["id"])}-s{i+1}"><div class="eyebrow">{esc(sec.get("eyebrow", ch["label"]))} · 슬라이드 {len(slides)}장 · {rng}</div><h3>{esc(sec["title"])}</h3><p>{esc(sec.get("desc",""))}</p>
  <div class="jump" aria-label="{esc(sec["title"])} 슬라이드 바로가기">{jump(ch, slides)}</div></div>''')
            for k, s in enumerate(slides):
                tag = f'<span class="tag">{esc(s["tag"])}</span>' if s.get("tag") else "<span>눌러서 확대</span>"
                body.append(f'''<article class="slide" id="{esc(sid(ch, s["n"]))}">
  <figure class="fig"><button type="button" aria-label="{esc(ch["label"])} 슬라이드 {s["n"]} 크게 보기"><img src="{img_src(base, ch, s["n"], inline)}" loading="{'eager' if (i == 0 and k < 2) else 'lazy'}" alt="{esc(ch["label"])} 슬라이드 {s["n"]}: {esc(s["title"])}"></button>
    <figcaption><span>{caption_left(ch, s)}</span>{tag}</figcaption></figure>
  <div class="explain"><div class="num">{num(ch, s["n"])}</div><h3>{esc(s["title"])}</h3>
    <div class="peek"><button type="button">설명 보기</button></div>
    <div class="body">{explain_inner(s, lab)}</div></div>
</article>''')
        out.append(f'''<section class="chapter" id="{esc(ch["id"])}">
 <div class="chap-head"><div class="eyebrow">{esc(ch.get("eyebrow", ch["label"]))} · 슬라이드 {N}장</div><h2>{esc(ch["title"])}</h2><p>{esc(ch.get("desc",""))}</p>
  {head_extra}</div>
{"".join(body)}
</section>''')
    intro = "".join(f"<p>{p}</p>" for p in d.get("intro", []))
    return f'''<!doctype html><html lang="ko"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>{esc(d["doc_title"])}</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans+KR:wght@400;500;600;700&display=swap">
<style>{read(os.path.join(ASSETS, "screen.css"))}</style></head><body>
<header class="top"><div class="wrap">
  <div class="brand">{esc(d["doc_title"])}<small>{esc(d.get("subtitle",""))}</small></div>
  <nav class="chap" aria-label="장 이동">{nav}</nav>
  <button class="btn" id="quizBtn" type="button" aria-pressed="false">설명 가리기</button>
</div></header>
<main class="wrap">
 <div class="intro">
  <h1>왼쪽 원본 슬라이드, 오른쪽 쉬운 설명</h1>
  <p>슬라이드를 누르면 크게 볼 수 있어요. ‘설명 가리기’를 켜면 오른쪽이 흐려져서, 슬라이드만 보고 내용을 떠올려 보는 복습용으로 쓸 수 있어요.</p>
  {intro}
  <div class="legend">{legend}</div>
 </div>
{"".join(out)}
<footer>{esc(d.get("footer",""))}</footer>
</main>
<div class="lb" id="lb" hidden><img alt=""></div>
<script>{read(os.path.join(ASSETS, "screen.js"))}</script>
</body></html>'''

def build_print(d, base, ch):
    lab, legend = labels(d)
    css = read(os.path.join(ASSETS, "print.css"))
    N = total(ch); toc, pages = [], []
    for sec, slides in groups(ch):
        if sec is not None and slides:
            toc.append(f'<li class="tsec"><a href="#p{slides[0]["n"]:03d}">{esc(sec["title"])}</a></li>')
        for k, s in enumerate(slides):
            pid = f'p{s["n"]:03d}'
            toc.append(f'<li><a href="#{pid}"><span class="tn">{num(ch, s["n"])}</span>{esc(s["title"])}</a></li>')
            tag = f'<span class="tag">{esc(s["tag"])}</span>' if s.get("tag") else ""
            mark = f'<h2 class="secmark">{esc(sec["title"])}</h2>' if (sec is not None and k == 0) else ""
            where = f'{esc(ch["label"])} {esc(ch["title"])}' + (f' · {esc(sec["title"])}' if sec else "")
            src = os.path.join(base, ch["img_dir"], f'p-{s["n"]:03d}.jpg')
            pages.append(f'''<section class="page" id="{pid}">{mark}
 <div class="bar"><span>{esc(d["course"])} · {where}</span><span class="pn">{num(ch, s["n"])} / {N}</span><a href="#toc">목차</a></div>
 <div class="grid">
  <figure class="fig"><img src="file://{esc(src)}" alt=""><figcaption><span>{caption_left(ch, s)}</span>{tag}</figcaption></figure>
  <div class="explain"><div class="num">{num(ch, s["n"])}</div><h3>{esc(s["title"])}</h3>{explain_inner(s, lab)}</div>
 </div></section>''')
    cover = f'''<section class="page cover" id="toc"><h2 class="secmark">목차</h2>
 <h1>{esc(d["doc_title"])} · {esc(ch["label"])} {esc(ch["title"])}</h1>
 <p class="sub">{esc(ch.get("desc",""))}<br>왼쪽은 필기가 담긴 원본 슬라이드, 오른쪽은 쉬운 설명이에요. 제목을 누르면 그 쪽으로 가고, 쪽마다 오른쪽 위 ‘목차’로 돌아와요.</p>
 <div class="legend">{legend}</div>
 <ol class="toc">{"".join(toc)}</ol></section>'''
    return f'''<!doctype html><html lang="ko"><head><meta charset="utf-8"><title>{esc(d["course"])} {esc(ch["label"])} 정리</title><style>{css}</style></head>
<body>{cover}{"".join(pages)}</body></html>'''

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("notes"); ap.add_argument("--inline", action="store_true")
    a = ap.parse_args()
    d, base = load(a.notes)
    open(os.path.join(base, "index.html"), "w", encoding="utf-8").write(build_screen(d, base, a.inline))
    print("화면용:", os.path.join(base, "index.html"))
    for ch in d["chapters"]:
        p = os.path.join(base, f'print_{ch["id"]}.html')
        open(p, "w", encoding="utf-8").write(build_print(d, base, ch))
        print("인쇄용:", p)

if __name__ == "__main__":
    main()
```

### study-notes-kit/scripts/topdf.py
```python
#!/usr/bin/env python3
"""print_<id>.html → 챕터별 태블릿용 PDF (A4 가로).

사용법:
  python3 topdf.py notes.json

- 챕터마다 별개 PDF를 만든다. 이름은 챕터의 pdf_name, 없으면 "<과목>_<label>_정리.pdf".
- 쪽마다 설명이 넘치면 글자를 11pt에서 0.2pt씩 줄인다(최소 7.6pt). 그래도 넘치는 쪽은 목록으로 알려 준다.
- 필요: Playwright(Python) + Chromium. 없으면: pip install playwright && playwright install chromium
- 한글 글꼴(Noto Sans CJK KR 등)이 시스템에 없으면 글자가 □로 깨진다. 시작할 때 검사한다.
"""
import json, os, shutil, subprocess, sys

FIT_JS = """() => {
  document.querySelectorAll('.explain').forEach(e => {
    let fs = 11; e.style.setProperty('--fs', fs + 'pt');
    while (e.scrollHeight > e.clientHeight + 1 && fs > 7.6) { fs -= 0.2; e.style.setProperty('--fs', fs.toFixed(1) + 'pt'); }
    e.dataset.fs = fs.toFixed(1);
  });
  // 목차: 다단(columns)이라 넘치면 옆으로 칸이 생기므로 가로·세로 둘 다 검사. 3단으로 안 되면 4단으로.
  const t = document.querySelector('.toc');
  const over = () => t.scrollHeight > t.clientHeight + 1 || t.scrollWidth > t.clientWidth + 1;
  let tocOver = false;
  if (t) {
    for (const cols of [3, 4]) {
      t.style.columnCount = cols;
      let fs = 8.5; t.style.setProperty('--tfs', fs + 'pt');
      while (over() && fs > 5.5) { fs -= 0.25; t.style.setProperty('--tfs', fs + 'pt'); }
      if (!over()) break;
    }
    tocOver = over();
  }
  const rows = [...document.querySelectorAll('.explain')].map(e => [e.closest('.page').id, parseFloat(e.dataset.fs), e.scrollHeight > e.clientHeight + 1]);
  return {rows, tocOver};
}"""

def korean_font_ok():
    if not shutil.which("fc-list"): return None
    out = subprocess.run(["fc-list", ":lang=ko", "family"], capture_output=True, text=True).stdout
    return bool(out.strip())

def main():
    if len(sys.argv) < 2: sys.exit(__doc__)
    path = sys.argv[1]
    d = json.load(open(path, encoding="utf-8")); base = os.path.dirname(os.path.abspath(path))
    ok = korean_font_ok()
    if ok is False:
        sys.exit("❌ 한글 글꼴이 없어요. PDF 글자가 깨져요. 먼저 설치하세요:\n"
                 "   apt-get install -y fonts-noto-cjk   (또는 Noto Sans KR .ttf를 ~/.fonts 에 넣고 fc-cache -f)")
    try:
        from playwright.sync_api import sync_playwright
    except ImportError:
        sys.exit("❌ Playwright가 없어요: pip install playwright && playwright install chromium")
    with sync_playwright() as p:
        try:
            br = p.chromium.launch()
        except Exception:
            br = p.chromium.launch(channel="chrome")
        pg = br.new_page()
        for ch in d["chapters"]:
            src = os.path.join(base, f'print_{ch["id"]}.html')
            out = os.path.join(base, ch.get("pdf_name") or f'{d["course"]}_{ch["label"]}_정리.pdf')
            pg.goto("file://" + src, wait_until="load")
            pg.emulate_media(media="print")
            pg.evaluate("document.fonts.ready")
            res = pg.evaluate(FIT_JS); info = res["rows"]
            if res["tocOver"]: print("   ⚠️ 목차가 한 쪽에 다 안 들어가요(일부 잘림). 슬라이드 제목을 짧게 줄일 것")
            small = [f"{i[0]}({i[1]}pt)" for i in info if i[1] < 9.5 and not i[2]]
            over = [i[0] for i in info if i[2]]
            pg.pdf(path=out, width="297mm", height="210mm", print_background=True,
                   prefer_css_page_size=True, outline=True, tagged=True)
            mb = os.path.getsize(out) / 1e6
            print(f"✅ {out}  ({len(info)+1}쪽, {mb:.1f}MB)")
            if small: print("   글씨가 작아진 쪽:", ", ".join(small))
            if over: print("   ⚠️ 7.6pt로도 넘친 쪽(설명을 줄일 것):", ", ".join(over))
            if mb > 30: print("   ⚠️ 30MB 초과 — render_slides.py를 --max-width 1200 --quality 70으로 다시 돌릴 것")
        br.close()

if __name__ == "__main__":
    main()
```