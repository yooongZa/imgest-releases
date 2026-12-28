# IMgest

IMgest backs up photos and videos when you connect an SD card and verifies each copy. Optional AI analysis adds searchable tags to filenames and groups related files into event folders.

SD 카드를 연결하면 IMgest가 사진과 영상을 백업하고 복사본을 검증합니다. AI 정리를 켜면 파일명에 검색용 태그를 붙이고 같은 일정의 촬영물을 폴더별로 모아 줍니다.

[한국어](https://actioncam.dev/ko/) · [English](https://actioncam.dev/) · [日本語](https://actioncam.dev/ja/) · [简体中文](https://actioncam.dev/zh/)

## IMgest 3.2.4 for macOS and Windows

[Download the signed and notarized DMG](https://github.com/yooongZa/imgest-releases/releases/download/v3.2.4-macos/IMgest-universal2.dmg) · [Release notes in four languages](https://github.com/yooongZa/imgest-releases/releases/tag/v3.2.4-macos) · [SHA-256 checksums](https://github.com/yooongZa/imgest-releases/releases/download/v3.2.4-macos/SHA256SUMS.txt)

[Windows 11 x64 · IMgest 3.2.4.0 on Microsoft Store](https://apps.microsoft.com/detail/9NTCD7W0TN4W)

- When you reinsert a card, IMgest checks file sizes and samples the beginning, middle and end if the source and copy match a previous full verification record. It compares the full contents of other duplicate candidates. The backup report distinguishes the two checks.
- Sampling can miss changes outside the checked sections. Originals skipped as duplicates stay on the card. If you enable source deletion, IMgest compares the full SHA-256 of each newly backed-up original and all its copies immediately before deletion.
- Check your backup path, copy options and remaining AI allowance before importing. New files go first. IMgest skips AI frame preparation for videos beyond your allowance. See progress by date alongside the current task.
- Merge consecutive folders from the same import or resume pending analysis from the results. IMgest removes pending folders left empty by reclassification, including on exFAT drives. Folders with other files are kept.

[Duplicate checks](https://actioncam.dev/guides/skip-duplicates) · [AI organization](https://actioncam.dev/guides/ai-photo-video-organizer)

Backup and verification are free. Free includes 20 AI file analyses per month. A one-time $9.99 Starter purchase adds 20 per month for 12 months, bringing the monthly total to 40. Starter does not renew automatically. [Plans and usage](https://actioncam.dev/pricing)

## IMgest 3.2.4 주요 변경 사항

- 카드를 다시 가져올 때 이전 전체 검증 기록이 원본과 사본 정보에 맞으면 파일 크기와 앞·가운데·끝을 비교합니다. 기록이 없는 중복 후보는 전체를 대조합니다. 저장 내역에서 두 결과를 구분해 볼 수 있습니다.
- 부분 검사로는 확인하지 않은 구간의 변경을 놓칠 수 있습니다. 중복으로 건너뛴 원본은 카드에 남습니다. 원본 삭제를 선택하면 새로 복사한 파일은 삭제 직전에 원본과 모든 사본의 SHA-256을 다시 대조합니다.
- 가져오기 전에 백업 경로, 복사 옵션, 남은 AI 분석량을 확인하세요. 새 파일을 먼저 복사하고, 분석량을 초과한 영상에서는 AI에 보낼 장면을 미리 추출하지 않습니다. 복사 중에는 날짜별 진행 상황과 현재 작업을 함께 볼 수 있습니다.
- 백업 결과에서 같은 작업의 연속된 폴더를 선택해 합치거나 남은 파일을 이어서 분석하세요. 재분류로 비워진 ‘분류 대기’ 폴더는 exFAT에서도 자동으로 정리됩니다. 다른 파일이 남아 있는 폴더는 유지합니다.

[중복 파일 확인](https://actioncam.dev/ko/guides/skip-duplicates) · [AI로 사진과 영상 정리](https://actioncam.dev/ko/guides/ai-photo-video-organizer)

백업과 검증은 무료입니다. AI 분석은 매월 파일 20개까지 무료입니다. Starter는 $9.99를 한 번 결제하면 12개월 동안 매월 20개를 추가로 제공해 월 총 40개를 분석할 수 있습니다. 자동으로 갱신되지 않습니다. [요금과 이용량](https://actioncam.dev/ko/pricing)

## Downloads and updates

On macOS 12 or later, open the DMG and drag IMgest to Applications. If IMgest is already installed, open Preferences → Updates → Check now, then choose Install Update to keep your registration, settings and backup history.

macOS 12 이상에서 DMG를 열고 IMgest를 응용 프로그램 폴더로 옮기세요. 이미 설치했다면 앱에서 ‘환경 설정 → 업데이트 → 지금 확인’을 누른 다음 ‘업데이트 설치’를 선택하세요. 등록 정보, 설정과 백업 기록이 유지됩니다.

This repository hosts macOS installers and [Sparkle updates](https://updates.actioncam.dev/appcast.xml). The app source is private.
