# 롱폼 등록 정보 만들기

## 저장 위치
- 경로: `<선택한 영상 폴더>/registration.txt` (예: `03_LONGFORM_OUTPUTS/01_<주제>_hyperframes/registration.txt`)
- 같은 폴더 재호출 시 `registration_NN.txt` 로 누적, 덮어쓰기 금지

## 입력
- `03_LONGFORM_OUTPUTS/` 안 선택한 최종 영상 폴더
- `02_CAPTIONS_VOICES/NN_<자료이름>/caption.txt`

## 출력 섹션 (한 파일 안에)

```
--- YOUTUBE LONGFORM ---
Title:
Description:
Chapters:
Hashtags:
Tags:
Pinned Comment:

--- THUMBNAIL ---
Main Text:
Sub Text:
Visual Direction:

--- ACCESSIBILITY ---
Alt/Description:
On-screen text summary:
```

## 가이드라인
- 제목은 짧고 명확하게, 과장·낚시·압박형 표현 금지
- 설명은 영상 내용을 보충하고, 시청자가 얻을 내용을 먼저 안내
- `Chapters` 는 `caption.txt` 의 `[CHAPTERS]` 를 기준으로 작성
- 롱폼은 해시태그보다 제목/설명/챕터의 명확성이 중요
- 해시태그는 3~6개
- `Tags` 는 검색 트래픽용이 아니라 표기 변형/오타/영문 표기 흡수용
- 썸네일 문구는 8~14자 정도로 짧게

### YouTube Tags
- 한글/영문 표기 변형: `AI 에이전트`, `AI에이전트`, `ai agent`, `ai agents`
- 띄어쓰기 변형: `바이브코딩`, `바이브 코딩`, `vibe coding`, `vibecoding`
- 고유명사 표기 변형: `클로드`, `Claude`, `claude code`, `클로드코드`
- 형식: 쉼표(`,`) 로 구분된 단일 라인
- 개수: 8~15개 권장
- 무관 키워드/낚시 키워드/타 브랜드명 금지

## 공통 정책
브랜드 표기·톤은 `LONGFORM_VIDEO_GUIDE.md` 의 `## 공통 정책 (브랜드 표기 / 톤)` SOURCE OF TRUTH. 등록 정보에서는 아래만 추가 적용:
- 실제 운영자: **Dave Lee**
- 등록 정보(Description 등)에는 **"잔재미코딩"** 과 **`https://fun-coding.org`** 를 함께 표기 가능
  - 예: `잔재미코딩 (https://fun-coding.org)`

`Pinned Comment` 용으로 다음 문구를 기본 포함:

```
영상 내용이 도움이 되셨다면 좋아요/구독 부탁드려요 🙌

잔재미코딩(https://fun-coding.org) 에서 로그인만 하셔도,
20년 경험 기반의 실제 AI · IT 트렌드 뉴스레터를 무료로 받아보실 수 있어요.

👉 https://fun-coding.org

#잔재미코딩 #AI #IT트렌드 #뉴스레터
```
