# 롱폼 영상 만들기

## 루트 구조
루트 폴더는 Claude Code를 실행한 폴더.

```
<루트 폴더>/
├─ 01_HYPERFRAMES/
│  ├─ templates/
│  └─ projects/
├─ 02_CAPTIONS_VOICES/
│  └─ 01_<주제>/
│     ├─ caption.txt
│     ├─ voice_original.mp4
│     └─ transcript.json
└─ 03_LONGFORM_OUTPUTS/
   └─ 01_<주제>_hyperframes/
      ├─ final.mp4
      └─ registration.txt
```

## 입력
- `02_CAPTIONS_VOICES/NN_<자료이름>/caption.txt`
  - `[RECORDING_SCRIPT]`: 실제 발화 문장, 음성 자막 기준
  - `[CHAPTERS]`: 유튜브 챕터 기준
  - `[SCREEN_STEPS]`: 장면별 화면 구조와 씬 내부 단계 변화 기준
- `02_CAPTIONS_VOICES/NN_<자료이름>/voice_original.mp4` (파일명 다르면 해당 폴더의 MP4 파일 기반)
- `02_CAPTIONS_VOICES/NN_<자료이름>/transcript.json` (없으면 생성)

## 프로젝트 코드 위치
- HyperFrames 프로젝트: `01_HYPERFRAMES/projects/NN_<자료이름>/`
- 프로젝트 코드, 장면 HTML, assets, package 파일은 모두 위 프로젝트 폴더 안에 둠
- 최종 MP4와 등록 정보만 `03_LONGFORM_OUTPUTS/` 에 둠

## 프로젝트 내부 구조

```
01_HYPERFRAMES/projects/NN_<자료이름>/
├─ storyboard.json
├─ review.html
├─ index.html
├─ compositions/
│  ├─ scenes/
│  │  ├─ scene_01.html
│  │  ├─ scene_02.html
│  │  └─ ...
│  └─ components/
└─ assets/
```

## 출력 사양
- 1920×1080 MP4, 16:9 가로
- 길이: 별도 요청 없으면 약 8분
- 파일명: `final.mp4`
- 저장: `03_LONGFORM_OUTPUTS/NN_<자료이름>_hyperframes/final.mp4`

## 템플릿/소스 우선순위
1. 사용자 템플릿: `01_HYPERFRAMES/templates/`
2. 배경음/효과음: `00_LONGFORM_GUIDES/100_BACKGROUNDS/` 가 있으면 활용
3. HyperFrames registry: `npx hyperframes add <블록>` 으로 필요한 블록/컴포넌트 활용
4. HyperFrames 예제: `npx hyperframes init --example <이름>` 은 참고/변형용으로 활용
5. 적합한 템플릿이 없으면 장면 내용에 맞춰 직접 HTML/CSS 작성하되, 단순 정적 슬라이드 금지

## 핵심 차이: 롱폼은 씬 안에서 변화한다

쇼츠는 짧은 씬을 빠르게 넘기는 방식이지만, 롱폼은 한 장면을 더 오래 보여준다.
대신 한 장면 안에서 설명 흐름에 맞춰 요소가 단계적으로 등장해야 한다.

예:
- 0초: 큰 제목과 첫 번째 박스만 표시
- 8초: 두 번째 박스 등장
- 15초: 두 박스를 화살표로 연결
- 24초: 세 번째 박스 등장
- 35초: 핵심 단어 하이라이트
- 50초: 요약 문장 표시

이 방식으로 시청자가 화면을 계속 따라가게 만든다.

## 작업 운영 원칙: 계획 후 병렬 실행

롱폼은 장면 수와 파일 수가 많다. 바로 코드를 쓰지 말고, 먼저 전체 계획을 철저히 세운 뒤 실행한다.

### 먼저 한 번에 정해야 할 것
- 전체 8분 흐름
- 장면 수와 각 장면 시간
- 각 장면의 목적
- 씬 내부 단계 변화
- 사용할 어댑터/레지스트리 블록
- 파일 구조와 담당 파일

### 병렬 실행 가능한 작업
씬 디렉팅 표와 `storyboard.json` 이 확정된 뒤에는, 서로 독립적인 작업을 서브에이전트로 나눠 실행해도 된다.

권장:
- `scene_01.html` ~ `scene_03.html` 담당 서브에이전트
- `scene_04.html` ~ `scene_06.html` 담당 서브에이전트
- `scene_07.html` 이후 담당 서브에이전트
- `review.html` 구성/검증 담당 서브에이전트
- 오디오 transcript / 타이밍 점검 담당 서브에이전트

### 병렬 실행 금지 또는 주의
- 씬 디렉팅 표 작성 전에는 병렬 실행 금지
- 같은 파일을 여러 서브에이전트가 동시에 수정하지 않기
- `index.html` 최종 통합은 메인 작업자가 담당
- 공통 CSS/컴포넌트는 먼저 규칙을 정하고, 각 서브에이전트가 그 규칙을 따르게 하기
- 서브에이전트 결과는 반드시 메인 작업자가 통합 후 `review.html` 로 확인

### 서브에이전트 지시 원칙
서브에이전트에게는 담당 범위를 좁게 준다.

예:
```
scene_01.html ~ scene_03.html 만 담당해줘.
storyboard.json 의 해당 장면 계획을 따르고,
공통 스타일 규칙은 유지해줘.
다른 scene 파일, index.html, guide 파일은 수정하지 마.
```

## 작업 단계

반드시 아래 순서로 진행. 최종 MP4는 사용자가 장면별 HTML 화면을 확인한 뒤에만 렌더.

### 0단계. 톤 결정 + 카탈로그 인지

- 사용자가 톤을 지정했으면 그대로 따른다
- 사용자가 톤을 지정하지 않았으면 작업을 멈추지 말고, 원본 내용과 잔재미코딩 톤에 맞춰 Claude Code가 하나를 선택한다
- 롱폼 기본 톤은 쇼츠보다 차분하고 설명 중심
- HyperFrames 어댑터/레지스트리 카탈로그를 확인하고 필요한 것만 사용
- 카탈로그 인지 없이 씬 디렉팅 표 작성 금지

### 1단계. 씬 디렉팅 표 + storyboard.json
- `caption.txt` 를 읽고 `[SCREEN_STEPS]` 를 장면 단위로 해석
- `voice_original.mp4` 기준으로 Whisper transcript 생성
- 코드 작성 전에 먼저 씬 디렉팅 표를 작성
- 씬 디렉팅 표 필수 컬럼:
  - `#`
  - `시간`
  - `장면 목적`
  - `화면 구조`
  - `씬 내부 단계 변화`
  - `사용할 어댑터`
  - `사용할 레지스트리 블록`
  - `전환`
  - `자막/발화 타이밍 기준`
- `storyboard.json` 생성
- 각 장면에 다음 정보 포함:
  - scene id
  - 시작/종료 시간
  - 화면 제목
  - 장면 핵심 메시지
  - 연결되는 녹음 대본 구간
  - 단계별 화면 변화 목록
  - 각 단계가 연결될 transcript 시간
  - 사용할 HTML 파일명
- 전체 8분 기준 6~9개 장면 권장
- 장면당 45~90초 권장
- 모든 장면의 `화면 구조` 가 같으면 재작성

### 2단계. 장면별 HTML 화면 시안
- 각 장면을 `compositions/scenes/scene_XX.html` 로 생성
- 장면 HTML은 나중에 `index.html` 에서 `data-composition-src` 로 재사용 가능한 구조로 작성
- `review.html` 에 모든 장면을 16:9 프레임으로 나열
- 이 단계는 **정적 화면 시안 + 단계별 상태 확인**만 만든다. MP4 렌더 금지
- `review.html` 에서 각 장면은 다음을 확인할 수 있어야 한다:
  - 최종 화면 상태
  - 장면 안의 단계 변화 목록
  - 박스/화살표/강조 요소가 어느 순서로 나타나는지
- 장면 내용에 맞춰 다음 패턴을 섞어 사용:
  - 단계별 다이어그램
  - 비교 분할
  - 카드 스택
  - 타임라인
  - 플로우차트
  - 체크리스트
  - 코드/문서 화면
  - 요약 슬라이드
- 한 화면에 모든 요소를 처음부터 다 띄우지 않기
- 사용자에게 `review.html` 경로 또는 미리보기 방법을 안내하고 확인을 기다림

### 3단계. 최종 MP4 렌더
- 사용자가 장면별 HTML 화면을 확인하고 최종 렌더를 요청하기 전까지 진행 금지
- 현재 프로젝트의 `review.html`, `storyboard.json`, `compositions/scenes/scene_XX.html` 을 기준으로 HyperFrames `index.html` 컴포지션 작성
- 각 장면 내부 단계 변화를 transcript 타이밍에 맞춰 애니메이션으로 구현
- 예: 박스 등장, 화살표 연결, 리스트 항목 순차 표시, 핵심 단어 하이라이트, 요약 박스 등장
- 장면 전환은 너무 잦게 쓰지 않고, 챕터 전환 지점에만 자연스럽게 사용
- 자막은 보조 역할로 하단에 작고 안정적으로 표시
- 자막보다 화면 단계 변화가 설명 흐름을 따라가는 것이 우선
- 사용자 프롬프트에 BGM/SFX 지정이 있으면 반드시 반영
- BGM 볼륨은 목소리보다 낮게 깔고, 효과음은 필요한 지점에서만 적절히 사용
- 렌더 전 `npx hyperframes lint` 로 0 errors 확인
- `final.mp4` 렌더

## 자막/타이밍
- 영상 생성 전 Whisper 로 `transcript.json` 생성
- 저장: `02_CAPTIONS_VOICES/NN_<자료이름>/transcript.json`
- 기본: `npx hyperframes transcribe <녹음> --model small --language ko`
- 결과에 `�` 가 보이면 폐기하고 시스템 Whisper 등 다른 구현체로 재생성
- 표시 텍스트는 항상 `caption.txt` 기준
- transcript 는 화면 단계 변화와 보조 자막의 타이밍 용도
- `[SCREEN_STEPS]` 의 각 단계는 실제 발화 타이밍에 맞춰 표시

## 화면 규칙
- 16:9 가로 화면 기준으로 넓게 구성
- 쇼츠처럼 세로 안전영역이나 하단 UI 회피 규칙을 적용하지 않음
- 한 장면 안에서 화면 요소가 3~6단계로 변화해야 함
- 장면이 45초 이상 지속되면 최소 3번 이상 화면 변화가 있어야 함
- 텍스트는 크게, 문장은 짧게
- 박스 안 문장은 한 줄 또는 두 줄 이내
- 단어 중간 줄바꿈 금지: `word-break: keep-all`, 보호 토큰은 `.nobr`
- 1분 가까이 정지 화면이면 실패로 간주하고 단계 변화를 추가

## 오디오 자원
- 사용자 프롬프트에서 BGM/SFX를 지정하면 그 파일을 우선 사용
- 기본은 BGM 없이도 가능
- BGM 사용 시 목소리보다 낮게 깔기
- 효과음은 챕터 전환이나 중요한 단계 변화에만 사용

## 테스트
- `review.html` 에서 모든 장면이 잘 보이는지 확인
- 각 장면이 16:9 화면으로 보이는지 확인
- 씬 디렉팅 표 기준으로 장면 내부 단계 변화가 충분한지 확인
- 최종 `final.mp4` 를 직접 열어 확인
- 목소리가 잘 들리는지 확인
- 화면 변화가 발화 타이밍과 맞는지 확인
- 자막과 화면 요소가 겹치지 않는지 확인
- `ffprobe` 로 길이·코덱·오디오 트랙 확인
- 문제 있으면 수정 후 다시 렌더

## 공통 정책 (브랜드 표기 / 톤)
> 이 섹션은 모든 롱폼 가이드 문서(SCRIPT/REG/VIDEO)의 **SOURCE OF TRUTH**. 다른 가이드는 여기를 참조한다.

### 브랜드 표기 (잔재미코딩 / fun-coding.org)
- `fun-coding.org` 는 URL, 브랜드명은 **잔재미코딩**
- 실제 운영자: **Dave Lee**
- 영상 화면·녹음 대본에 URL 직접 노출 금지 (등록 정보에서만 함께 표기 가능)
- 화면에 브랜드명을 띄울 경우 `잔재미코딩` 워드마크로. 임의 로고/마스코트/이니셜 마크 추가 금지

### 톤
- 친절한 정중체 (`~입니다 / ~합니다`)
- 롱폼은 쇼츠보다 차분하고 설명 중심
