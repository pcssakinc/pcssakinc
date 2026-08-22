# 2026-08-22 21:48 KST - GitHub 공개 명칭·언어 진입 표준화

- 상태: 원격 브랜치·Draft PR 인계 완료, 병합·출시 대기
- 작업 브랜치: `codex/github-public-naming-20260822`
- 외부 공개·릴리스·병합: 실행하지 않음
- 문서 브랜치 푸시·Draft PR: 완료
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

감사 당시 여섯 저장소 중 `pcssak-pc-optimizer-releases`의 description만 한국어였으며,
`pcssak-gongyu-releases`는 다른 제품과 문장 구조가 달랐다. 관리자의 공개 GitHub 영어
정리 요청에 따라 다음 문구를 각 저장소 description에 한 번씩 적용하고 다시 조회해
일치함을 확인했다.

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

1. 아래 Draft PR을 사람이 최종 검토한다.
2. 공개 반영 승인을 받은 뒤 제품 저장소 PR을 먼저 병합하고 제품 허브 PR을 마지막에
   병합해 임시 404를 만들지 않는다.
3. 공개 반영 뒤 익명 브라우저에서 허브·언어 링크·릴리스 링크를 최소 요청으로 확인한다.

## 22:09 KST 원격 인계 완료

- 여섯 로컬 커밋과 원격 작업 브랜치 SHA 일치 확인
- 여섯 작업 트리 깨끗함 확인
- 여섯 Draft PR 모두 `CLEAN` 확인
- 자동 실행 워크플로 파일이 없어 GitHub Actions 사용 0건
- Biuja `main`의 별도 개인정보처리방침 커밋과 이번 README 변경이 겹치지 않으며 Draft PR
  병합 상태가 `CLEAN`임을 확인
- 인계 기록 커밋에서 Git 작성자 로컬 설정 누락을 발견했다. 전역 설정은 변경하지 않고
  기존 이력과 같은 `PCSSAK <support@pcssak.com>`을 이 저장소에만 설정해 해결했다.

### Draft PR

- 제품 허브: <https://github.com/pcssakinc/pcssakinc/pull/4>
- Palette: <https://github.com/pcssakinc/pcssak-palette-releases/pull/5>
- Biuja: <https://github.com/pcssakinc/pcssak-biuja-releases/pull/6>
- Gongyu: <https://github.com/pcssakinc/pcssak-gongyu-releases/pull/2>
- Jamak: <https://github.com/pcssakinc/pcssak-jamak-releases/pull/1>
- PCssak 배포 준비: <https://github.com/pcssakinc/pcssak-pc-optimizer-releases/pull/4>

### 승인 경계

- PR 병합, 공개 릴리스, 태그, 설치 파일, 서명, 홈페이지 공개 게이트는 변경하지 않았다.
- GitHub에는 영어 정본과 실제 존재하는 한국어 문서만 연결했다. 검증되지 않은 번역은
  검색 유입을 위해 임의 생성하지 않는다.
