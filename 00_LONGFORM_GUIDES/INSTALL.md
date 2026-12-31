# 롱폼 작업 폴더 최초 셋업

## 목적
Claude Code를 실행한 폴더를 루트 폴더로 보고, HyperFrames 기반 유튜브 롱폼 제작에 필요한 기본 폴더 구조를 만든다.

## 생성할 구조

```
<루트 폴더>/
├─ 00_LONGFORM_GUIDES/
│  └─ 100_BACKGROUNDS/      ← 있으면 배경음/효과음으로 활용
├─ 01_HYPERFRAMES/
│  ├─ templates/
│  └─ projects/
├─ 02_CAPTIONS_VOICES/
└─ 03_LONGFORM_OUTPUTS/
```

## 실행 규칙

- 현재 Claude Code를 실행한 폴더를 루트 폴더로 사용
- `00_LONGFORM_GUIDES/` 는 이미 있다고 가정
- `00_LONGFORM_GUIDES/` 안의 가이드 파일은 **사용자가 명시적으로 "가이드 수정/보강해줘" 라고 요청한 경우에만** 수정
- `00_LONGFORM_GUIDES/100_BACKGROUNDS/` 가 있으면 그대로 유지
- 없는 폴더만 생성
- 기존 폴더나 파일은 절대 삭제하거나 덮어쓰지 않기
- 빈 폴더 생성을 위해 필요하면 `.gitkeep` 파일 생성 가능
- `00_LONGFORM_GUIDES/01_HYPERFRAMES_TEMPLATES/` 가 있으면 그 내용을 `01_HYPERFRAMES/templates/` 로 복사
- 기존 같은 이름 폴더나 파일이 있으면 덮어쓰지 말고 건너뜀

## 자동 설치/다운로드

폴더를 만든 뒤 아래 도구가 없으면 자동 설치 또는 다운로드한다.

- Node.js 22 이상: `node -v`
- npm: `npm -v`
- FFmpeg: `ffmpeg -version`
- HyperFrames
- Whisper

## 설치 규칙

- macOS 기준으로 Homebrew가 필요하면 Homebrew도 설치
- 설치 중 비밀번호나 확인 입력이 필요하면, 무엇을 입력해야 하는지만 짧게 안내
- 이미 설치되어 있으면 다시 설치하지 않기
- 설치나 모델 다운로드가 필요하면 멈추지 말고 진행 상황을 짧게 알리고 계속 진행

## 완료 보고

마지막에 아래처럼 보고한다.

```
셋업 완료
- 01_HYPERFRAMES/templates/
- 01_HYPERFRAMES/projects/
- 02_CAPTIONS_VOICES/
- 03_LONGFORM_OUTPUTS/

환경 확인
- Node.js: OK 또는 설치 완료
- npm: OK 또는 설치 완료
- FFmpeg: OK 또는 설치 완료
- HyperFrames: OK 또는 설치 완료
- Whisper: OK 또는 다운로드 완료
```
