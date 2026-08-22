# PCSSAK

**Focused Windows tools built around preview, local processing, and user control.**

PCSSAK develops small, focused Windows applications that help users review a result before
committing to a change.

- [English product hub](https://pcssak.com/)
- [한국어 제품 허브](https://pcssak.co.kr/)

> [!IMPORTANT]
> PCssak Palette, PCssak Biuja, and PCssak Gongyu are currently **Free Early Access** releases below version 1.0.
> No account or payment is required for the current public builds. Features, interfaces,
> translations, and supported environments may change, and undiscovered defects may remain.

## Official products

### PCssak Palette

A Windows **OKLCH color palette generator and WCAG contrast checker**. It creates an 11-step
OKLCH ramp, reviews contrast and approximate color-vision confusion risks, and exports CSS.

- **Product:** [English](https://pcssak.com/palette) · [한국어](https://pcssak.co.kr/palette)
- **Download and verification:** [English](https://palette.pcssak.com/en/download) · [한국어](https://palette.pcssak.com/download)
- **User guide:** [English](https://pcssak.com/guide) · [한국어](https://pcssak.co.kr/guide)
- **Latest release:** [GitHub Releases](https://github.com/pcssakinc/pcssak-palette-releases/releases/latest)
- **Verify SHA-256:** [SHA256SUMS.txt](https://github.com/pcssakinc/pcssak-palette-releases/releases/latest/download/SHA256SUMS.txt)
- **Feedback:** [English](https://palette.pcssak.com/en/feedback) · [한국어](https://palette.pcssak.com/feedback)
- **Documents:** [Known limitations](https://github.com/pcssakinc/pcssak-palette-releases/blob/main/docs/KNOWN-LIMITATIONS.md) · [Support](https://github.com/pcssakinc/pcssak-palette-releases/blob/main/SUPPORT.md) · [Security](https://github.com/pcssakinc/pcssak-palette-releases/blob/main/SECURITY.md)
- **Policies:** [Privacy](https://palette.pcssak.com/en/privacy) · [EULA](https://palette.pcssak.com/en/eula)

### PCssak Biuja

A Windows **file organizer for Downloads and Desktop files**. It previews planned moves before
execution, records completed work in a local operation journal, and provides safety-checked
rollback when the current file state permits it.

- **Product:** [English](https://pcssak.com/biuja) · [한국어](https://pcssak.co.kr/biuja)
- **Download and verification:** [English](https://pcssak.com/biuja/download) · [한국어](https://pcssak.co.kr/biuja/download)
- **User guide:** [English](https://pcssak.com/biuja/guide) · [한국어](https://pcssak.co.kr/biuja/guide)
- **Latest release:** [GitHub Releases](https://github.com/pcssakinc/pcssak-biuja-releases/releases/latest)
- **Verify SHA-256:** [SHA256SUMS.txt](https://github.com/pcssakinc/pcssak-biuja-releases/releases/latest/download/SHA256SUMS.txt)
- **Feedback:** [English](https://pcssak.com/biuja/feedback) · [한국어](https://pcssak.co.kr/biuja/feedback)
- **Documents:** [Known limitations](https://github.com/pcssakinc/pcssak-biuja-releases/blob/main/docs/KNOWN-LIMITATIONS.md) · [Support](https://github.com/pcssakinc/pcssak-biuja-releases/blob/main/SUPPORT.md) · [Security](https://github.com/pcssakinc/pcssak-biuja-releases/blob/main/SECURITY.md)
- **Policies:** [Privacy](https://pcssak.com/biuja/privacy) · [EULA](https://pcssak.com/biuja/eula)

### PCssak Gongyu

A free Windows x64 tool for guided **same-LAN folder sharing, network-drive mapping, SSH remote
commands, and SFTP**. SSH preparation is limited to the real Windows OpenSSH Server process
(`sshd.exe`) on TCP 22 within the active local IPv4 on-link CIDR on Private or Domain profiles.
Public networks, VPNs or tunnels, direct Internet access, and router port forwarding are not
supported.

- **Product:** [English](https://pcssak.com/gongyu) · [한국어](https://pcssak.co.kr/gongyu)
- **Download and verification:** [English](https://pcssak.com/gongyu/download) · [한국어](https://pcssak.co.kr/gongyu/download)
- **User guide:** [English](https://pcssak.com/gongyu/guide) · [한국어](https://pcssak.co.kr/gongyu/guide)
- **Release 0.1.0:** [GitHub Release](https://github.com/pcssakinc/pcssak-gongyu-releases/releases/tag/v0.1.0)
- **Verify SHA-256:** [SHA256SUMS.txt](https://github.com/pcssakinc/pcssak-gongyu-releases/releases/download/v0.1.0/SHA256SUMS.txt)
- **Feedback:** [English](https://pcssak.com/gongyu/feedback) · [한국어](https://pcssak.co.kr/gongyu/feedback)
- **Documents:** [Known limitations](https://github.com/pcssakinc/pcssak-gongyu-releases/blob/v0.1.0/docs/KNOWN-LIMITATIONS.md) · [Support](https://github.com/pcssakinc/pcssak-gongyu-releases/blob/v0.1.0/SUPPORT.md) · [Security](https://github.com/pcssakinc/pcssak-gongyu-releases/blob/v0.1.0/SECURITY.md)
- **Third-party compliance:** [Notices](https://github.com/pcssakinc/pcssak-gongyu-releases/releases/download/v0.1.0/THIRD-PARTY-NOTICES.txt) · [MPL-2.0 sources](https://github.com/pcssakinc/pcssak-gongyu-releases/releases/download/v0.1.0/PCssak-Gongyu-0.1.0-MPL-Sources.zip)
- **Policies:** [Privacy](https://pcssak.com/gongyu/privacy) · [EULA](https://pcssak.com/gongyu/eula)

## Install safely

> [!WARNING]
> The current Windows installers are not yet Authenticode-signed. Windows may display
> **Unknown publisher** or a **Microsoft Defender SmartScreen** warning. The warning itself
> does not establish whether a file is safe.

1. Download only through a PCSSAK product page or the corresponding official `pcssakinc`
   GitHub release.
2. Confirm the exact installer filename.
3. Compare its SHA-256 with `SHA256SUMS.txt` from the same release.
4. Do not run the installer if the source, filename, or hash does not match.
5. Do not disable SmartScreen, Microsoft Defender, or another security product to install it.

Check a downloaded installer in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 '.\DOWNLOADED-INSTALLER.exe'
```

Replace the example filename with the exact downloaded filename and compare the complete `Hash`
value with the corresponding line in `SHA256SUMS.txt`.

A SHA-256 value and the PCSSAK updater signature do not replace Windows Authenticode publisher
signing.

## Privacy and network scope

In the current public builds:

- Palette color and image analysis, Biuja file-organization operations, and Gongyu sharing and SSH
  configuration run locally. Gongyu sends SMB and SSH/SFTP traffic only when the user connects PCs
  on the same trusted LAN.
- There is no PCSSAK account, advertising, usage analytics, tracking, or automatic crash upload.
- User images, palettes, and file contents are not uploaded to a PCSSAK cloud service for processing.
- Some apps may contact the official GitHub release service for update checks and user-approved
  downloads. Gongyu 0.1.0 has no automatic updater; its product page links to the fixed GitHub
  release instead.
- Setup may contact Microsoft if the Edge WebView2 Runtime is missing or requires repair.

Read each product's Privacy Policy for the exact current behavior and local-data locations.

## Repository and license scope

This profile is PCSSAK's public release and verification index.

The product release repositories are public so users can obtain official binaries, checksums,
documentation, release notes, and feedback routes. They are **not application source-code
repositories**, and their public visibility does not make the applications open source.

PCssak Palette, PCssak Biuja, and PCssak Gongyu binaries are proprietary software licensed under
their respective EULAs. Third-party open-source components remain governed by their own licenses,
copyrights, source obligations, and notices included with each distribution. Gongyu publishes the
exact MPL-2.0 source archive required for its version together with the installer and notices.

## Feedback and security

Reproducible bug reports and user-focused feature requests are welcome through each product's
feedback page or GitHub issue forms.

Before posting publicly, remove personal paths, real filenames, directory listings, customer
data, confidential documents, credentials, tokens, and licensed source material. Use the
smallest synthetic example possible.

Do not disclose exploitable security details in a public issue. Follow the applicable product
Security Policy or contact `support@pcssak.com`. For access, correction, deletion, or other
privacy-rights requests, contact `privacy@pcssak.com`.

---

## 한국어 안내

PCSSAK은 사용자가 변경을 실행하기 전에 결과를 확인하고, 가능한 작업을 기기 안에서 처리하며,
계속 통제권을 유지할 수 있도록 작고 목적이 분명한 Windows 도구를 만듭니다.

- [한국어 제품 허브](https://pcssak.co.kr/)
- [영문 제품 허브](https://pcssak.com/)

PCssak Palette, PCssak Biuja와 PCssak Gongyu는 현재 모두 정식 1.0 이전의 **무료 Early Access**입니다.
현재 공개 버전은 계정이나 결제를 요구하지 않습니다. 기능·화면·번역·지원 환경이 변경될 수
있으며 아직 발견되지 않은 오류가 남아 있을 수 있습니다.

### PCssak Palette

Windows용 **OKLCH 색상 팔레트 생성·WCAG 명암 대비 검사 도구**입니다. 11단계 OKLCH 램프를
만들고 명암 대비와 근사 색각 혼동 위험을 확인한 뒤 CSS로 저장할 수 있습니다.

- [제품 소개](https://pcssak.co.kr/palette)
- [다운로드·검증](https://palette.pcssak.com/download)
- [사용 설명서](https://pcssak.co.kr/guide)
- [최신 공식 릴리스](https://github.com/pcssakinc/pcssak-palette-releases/releases/latest)
- [SHA256SUMS.txt](https://github.com/pcssakinc/pcssak-palette-releases/releases/latest/download/SHA256SUMS.txt)
- [피드백](https://palette.pcssak.com/feedback)
- [알려진 한계](https://github.com/pcssakinc/pcssak-palette-releases/blob/main/docs/KNOWN-LIMITATIONS.ko.md)
- [개인정보처리방침](https://palette.pcssak.com/privacy) · [EULA](https://palette.pcssak.com/eula)

### PCssak Biuja

다운로드·바탕화면 파일의 정리 계획을 실행 전에 미리 보고, 로컬 작업 저널과 현재 파일 상태의
안전 조건을 확인하는 되돌리기로 관리하는 **Windows 파일 정리 프로그램**입니다.

- [제품 소개](https://pcssak.co.kr/biuja)
- [다운로드·검증](https://pcssak.co.kr/biuja/download)
- [사용 설명서](https://pcssak.co.kr/biuja/guide)
- [최신 공식 릴리스](https://github.com/pcssakinc/pcssak-biuja-releases/releases/latest)
- [SHA256SUMS.txt](https://github.com/pcssakinc/pcssak-biuja-releases/releases/latest/download/SHA256SUMS.txt)
- [피드백](https://pcssak.co.kr/biuja/feedback)
- [알려진 한계](https://github.com/pcssakinc/pcssak-biuja-releases/blob/main/docs/KNOWN-LIMITATIONS.ko.md)
- [개인정보처리방침](https://pcssak.co.kr/biuja/privacy) · [EULA](https://pcssak.co.kr/biuja/eula)

### PCssak Gongyu

같은 신뢰 LAN에서 **폴더 공유, 네트워크 드라이브, SSH 원격 명령과 SFTP** 준비를 단계별로 돕는
Windows x64 도구입니다. SSH는 Private·Domain 네트워크에서 실제 Windows OpenSSH Server
프로세스(`sshd.exe`) TCP 22를 활성 로컬 IPv4 온링크 CIDR에만 허용합니다. Public 네트워크,
VPN·터널, 인터넷 직접 접속과 라우터 포트포워딩은 지원하지 않습니다.
0.1.0에는 자동 업데이트 기능이 없으며 제품 페이지는 고정된 `v0.1.0` GitHub 릴리스로
연결됩니다.

- [제품 소개](https://pcssak.co.kr/gongyu)
- [다운로드·검증](https://pcssak.co.kr/gongyu/download)
- [사용 설명서](https://pcssak.co.kr/gongyu/guide)
- [0.1.0 공식 릴리스](https://github.com/pcssakinc/pcssak-gongyu-releases/releases/tag/v0.1.0)
- [SHA256SUMS.txt](https://github.com/pcssakinc/pcssak-gongyu-releases/releases/download/v0.1.0/SHA256SUMS.txt)
- [피드백](https://pcssak.co.kr/gongyu/feedback)
- [알려진 한계](https://github.com/pcssakinc/pcssak-gongyu-releases/blob/v0.1.0/docs/KNOWN-LIMITATIONS.ko.md)
- [지원](https://github.com/pcssakinc/pcssak-gongyu-releases/blob/v0.1.0/SUPPORT.md) · [보안 정책](https://github.com/pcssakinc/pcssak-gongyu-releases/blob/v0.1.0/SECURITY.md)
- [제3자 고지](https://github.com/pcssakinc/pcssak-gongyu-releases/releases/download/v0.1.0/THIRD-PARTY-NOTICES.txt) · [MPL-2.0 원본](https://github.com/pcssakinc/pcssak-gongyu-releases/releases/download/v0.1.0/PCssak-Gongyu-0.1.0-MPL-Sources.zip)
- [개인정보처리방침](https://pcssak.co.kr/gongyu/privacy) · [EULA](https://pcssak.co.kr/gongyu/eula)

### 설치 전 확인

현재 Windows 설치 파일은 Authenticode 미서명 상태이므로 알 수 없는 게시자나 SmartScreen
안내가 표시될 수 있습니다.

공식 PCSSAK 제품 페이지 또는 `pcssakinc` GitHub 릴리스에서만 다운로드하고, 출처·정확한
파일명·같은 릴리스의 SHA-256을 함께 확인하세요. 하나라도 다르면 실행하지 말고 해당 파일을
삭제하세요. 설치를 위해 SmartScreen, Microsoft Defender 또는 다른 보안 제품을 끄면 안 됩니다.

공개 릴리스 저장소는 공식 설치 파일·해시·문서·릴리스 노트·피드백 경로를 제공하기 위한
저장소입니다. 애플리케이션 소스 저장소가 아니며, 저장소가 공개되어 있다는 이유로 앱이
오픈소스가 되는 것은 아닙니다.

세 프로그램의 바이너리는 각 제품 EULA에 따라 제공되는 독점 소프트웨어입니다. 제3자 오픈소스
구성요소에는 해당 구성요소의 라이선스와 고지문이 그대로 적용됩니다. Gongyu는 해당 버전의
MPL-2.0 원본 묶음과 고지문을 설치 파일과 함께 제공합니다.

오류 제보에서는 개인정보, 실제 파일명과 전체 경로, 고객 자료, 회사 비밀, 자격증명과 토큰을
제거하고 가장 작은 합성 예제를 사용하세요. 악용 가능한 보안 문제는 공개 Issue에 올리지 말고
각 제품의 보안 정책을 따르거나 `support@pcssak.com`으로 알려주세요. 개인정보 열람·정정·삭제
등의 권리 요청은 `privacy@pcssak.com`으로 보내주세요.
