# 2026-08-22 21:48 KST - GitHub 공개 명칭·언어 진입 표준화

- 상태: 로컬 검증 완료, 공개 반영 대기
- 작업 브랜치: `codex/github-public-naming-20260822`
- 외부 공개·릴리스·병합·푸시: 실행하지 않음
- GitHub Actions: 실행하지 않음

## 작업 목적

PCSSAK GitHub 공개 제품 허브와 다섯 제품 릴리스 저장소의 첫 화면을 글로벌 사용자가
일관되게 이해하도록 정리한다. 기본 `README.md`는 영어 정본 진입점으로 사용하고, 실제
번역 파일이 있는 경우에만 해당 언어 링크를 노출한다. 브랜드는 `PCSSAK`, 제품명은
`PCssak` 및 `PCssak 제품명` 표기를 사용한다.

## 대상 저장소

- `pcssakinc/pcssakinc`
- `pcssakinc/pcssak-palette-releases`
- `pcssakinc/pcssak-biuja-releases`
- `pcssakinc/pcssak-gongyu-releases`
- `pcssakinc/pcssak-jamak-releases`
- `pcssakinc/pcssak-pc-optimizer-releases`

## 수행 내용

- 공개 제품 허브의 기본 README를 영어 전용으로 정리하고 한국어를 `README.ko.md`로
  분리했다.
- 제품 허브에 실제 공개된 Jamak을 추가하고, 아직 설치 파일이 없는 PCssak은 `배포 준비 중`
  영역으로 분리했다.
- 다섯 릴리스 저장소 모두 첫 줄에 영어 공개 명칭을 사용하고, 언어 진입은
  `English · 한국어` 두 문서가 실제 존재할 때만 표시하도록 통일했다.
- PCssak 준비 저장소의 과거 공개 명칭 `PCSSAK PC Optimizer`를 제품명 `PCssak`으로
  교정하고, 기본 README 영어·한국어 문서를 분리했다.
- 이미 공개된 Jamak v0.1.0을 `준비 중`이라고 표시하던 오래된 문구를 현재 공개 상태에
  맞게 수정했다.

## GitHub 공개 메타데이터 감사

현재 여섯 저장소 중 `pcssak-pc-optimizer-releases`의 description만 한국어이며,
`pcssak-gongyu-releases`는 다른 제품과 문장 구조가 다르다. description은 Git 파일이
아니므로 이번 로컬 브랜치에서 바꿀 수 없고, 공개 변경 승인 시 다음 영어 문구를 별도로
적용해야 한다.

- `pcssak-gongyu-releases`: `Official PCssak Gongyu Free Early Access downloads, documentation, verification, and feedback.`
- `pcssak-pc-optimizer-releases`: `Official PCssak Free Early Access release preparation, documentation, verification, and feedback.`

기존 저장소 슬러그는 릴리스·업데이터·홈페이지 링크 호환성을 위해 변경하지 않는다.

## 검증 결과

- 여섯 저장소 모두 `README.md`와 `README.ko.md` 존재 확인
- 여섯 저장소 모두 영어·한국어 상호 링크 형식 확인
- 전체 Markdown 상대 파일 링크 존재 확인
- 과거 `#한국어`, `#english` 내부 앵커 언어 링크 0건
- 과거 공개 명칭 `PCSSAK PC Optimizer` 잔존 0건
- 여섯 저장소 `git diff --check` 통과
- Palette, Biuja, Gongyu, Jamak의 실제 GitHub Release와 `SHA256SUMS.txt` 자산 존재 확인
- GitHub Actions 실행 0건

## 남은 작업

1. 각 저장소의 로컬 차이를 사람이 검토한다.
2. 승인 후 저장소별 독립 PR로 나누고, PCssak 준비 저장소의 `README.ko.md`를 먼저
   반영한 뒤 제품 허브를 반영해 임시 404를 만들지 않는다.
3. PR 병합과 별도로 위 두 description을 GitHub 저장소 설정에서 한 번씩 변경한다.
4. 공개 반영 뒤 익명 브라우저에서 허브·언어 링크·릴리스 링크를 최소 요청으로 확인한다.
