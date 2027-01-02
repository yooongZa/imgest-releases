# IMgest

IMgest backs up photos and videos when you connect an SD card and verifies each copy. Optional AI analysis adds searchable tags to filenames and groups related files into event folders.

SD 카드를 연결하면 IMgest가 사진과 영상을 백업하고 복사본을 검증합니다. AI 정리를 켜면 파일명에 검색용 태그를 붙이고 같은 일정의 촬영물을 폴더별로 모아 줍니다.

[한국어](https://actioncam.dev/ko/) · [English](https://actioncam.dev/) · [日本語](https://actioncam.dev/ja/) · [简体中文](https://actioncam.dev/zh/)

## IMgest 3.2.9 for macOS and Windows

[Download the signed and notarized DMG](https://github.com/yooongZa/imgest-releases/releases/download/v3.2.9-macos/IMgest-universal2.dmg) · [Release notes in four languages](https://github.com/yooongZa/imgest-releases/releases/tag/v3.2.9-macos) · [SHA-256 checksums](https://github.com/yooongZa/imgest-releases/releases/download/v3.2.9-macos/SHA256SUMS.txt)

[Windows 11 x64 · IMgest 3.2.9.0 on Microsoft Store](https://apps.microsoft.com/detail/9NTCD7W0TN4W)

### Pending folders and library search in 3.2.9 for Mac and Windows

- File counts and the pending classification label now follow the app language. In the library, you can search for pending folders by their displayed name or their name on disk.
- On first launch, folder names and tags default to the app language. Saved preferences and existing folder names stay unchanged.

### AI balance and purchase restoration in Mac 3.2.8 and Windows 3.2.9

- Settings, Plans and backup results now keep your latest AI balance when an earlier reply arrives late. You can retry a balance check if it times out.
- Repeated clicks on Restore no longer send duplicate requests. If you restore purchases from Settings and Plans at the same time, IMgest checks the balance again after both requests finish.

### Backup progress and empty videos in 3.2.7

- Overall progress keeps moving as IMgest compares existing copies, even after all new files have been saved. When copying and verification overlap and speeds change, the time remaining can appear as a range.
- Videos with no recorded data are listed separately from damaged or unreadable files. Choose **Review files** in the results to see what was skipped. Skipped originals stay on the card.
- If an additional backup location is unavailable, IMgest explains how to keep your originals safe and retry the backup.
- The estimated AI usage before import excludes files with reusable results. If the capture time of a previously analyzed iPhone video needs correcting, IMgest can reanalyze it once without using another credit.

### Location settings

- When photos or videos include GPS data, AI can use the location and scene together to separate events from the same day. Place names in folders and filename tags help you find shots by location.
- **Use GPS metadata for AI analysis** is selected during first-time setup. Clear it before choosing Done or turn it off later in AI settings. Updates keep your previous choice.
- With AI and GPS enabled, the OpenCage API converts selected coordinates to addresses when needed. OpenAI analyzes the coordinates and any available addresses. IMgest servers do not store the original coordinates or returned addresses separately. Your device can reuse addresses for up to a year. Place names can appear in saved results. [Privacy policy](https://actioncam.dev/privacy)

[Duplicate checks](https://actioncam.dev/guides/skip-duplicates) · [AI organization](https://actioncam.dev/guides/ai-photo-video-organizer)

Backup and verification are free. Free includes 20 AI file analyses per month. A one-time $9.99 Starter purchase adds 20 per month for 12 months, bringing the monthly total to 40. Starter does not renew automatically. [Plans and usage](https://actioncam.dev/pricing)

## Mac과 Windows용 IMgest 3.2.9의 대기 폴더 표시와 검색

- 가져오기 완료 화면에서 파일 수와 ‘분류 대기’를 앱 언어로 표시합니다. 라이브러리에서는 대기 폴더를 실제 이름과 화면에 보이는 이름으로 모두 찾을 수 있습니다.
- 처음 실행할 때 폴더 이름과 태그 언어를 앱 언어에 맞춥니다. 이미 저장된 설정과 기존 폴더 이름은 유지합니다.

## Mac 3.2.8과 Windows 3.2.9의 AI 잔량 확인과 구매 복원

- 설정, 요금제, 백업 결과에서 남은 AI 분석량을 확인할 때 이전 응답이 늦게 도착해도 최신 잔량을 유지합니다. 조회 시간이 초과되면 다시 시도할 수 있습니다.
- 구매 복원 버튼을 여러 번 눌러도 같은 요청을 중복으로 보내지 않습니다. 설정과 요금제에서 복원을 동시에 요청하면 두 요청이 끝난 뒤 잔량을 다시 확인합니다.

### Mac과 Windows용 IMgest 3.2.7 주요 변경 사항

- 새 파일을 모두 복사한 뒤에도 기존 사본을 얼마나 대조했는지 전체 진행률에 반영합니다. 복사와 검증이 겹쳐 속도가 달라지면 남은 시간을 범위로 안내합니다.
- 녹화 데이터가 없는 빈 영상을 손상되거나 읽을 수 없는 파일과 구분합니다. 완료 화면에서 **파일 확인**을 누르면 제외된 파일을 볼 수 있습니다. 제외한 원본은 카드에 남겨 둡니다.
- 추가 백업 위치에 접근할 수 없을 때 원본을 보관하고 백업을 다시 진행하는 방법을 안내합니다.
- 이전 AI 분석 결과를 재사용할 수 있는 파일은 가져오기 전 예상 차감량에서 뺍니다. 이미 분석한 iPhone 영상의 촬영 시각을 바로잡을 때 해당 영상은 한 번만 다시 분석하고 추가로 차감하지 않습니다.

### 촬영 위치 설정

- 촬영 장소가 기록된 사진과 영상은 AI가 장면과 장소를 함께 분석합니다. 같은 날 찍은 일정도 구분하고, 폴더명이나 파일명 태그에 지명을 넣어 나중에 장소로 찾을 수 있습니다.
- 처음 설정할 때 **메타데이터 GPS 정보를 분석에 활용하기**가 선택되어 있습니다. ‘완료’를 누르기 전에 해제하거나 나중에 ‘AI 정리 설정’에서 끌 수 있습니다. 업데이트해도 기존 선택은 유지됩니다.
- AI와 GPS 활용을 모두 켜면 필요한 경우 OpenCage API로 일부 좌표를 주소로 변환합니다. OpenAI는 좌표와 확인된 주소를 분석에 사용합니다. IMgest 서버는 원본 좌표와 조회한 주소를 별도로 저장하지 않습니다. 기기에서는 주소를 최대 1년간 재사용하며, 지명은 분석 결과에 남을 수 있습니다. [개인정보 처리방침](https://actioncam.dev/ko/privacy)

[중복 파일 확인](https://actioncam.dev/ko/guides/skip-duplicates) · [AI로 사진과 영상 정리](https://actioncam.dev/ko/guides/ai-photo-video-organizer)

백업과 검증은 무료입니다. AI 분석은 매월 파일 20개까지 무료입니다. Starter는 $9.99를 한 번 결제하면 12개월 동안 매월 20개를 추가로 제공해 월 총 40개를 분석할 수 있습니다. 자동으로 갱신되지 않습니다. [요금과 이용량](https://actioncam.dev/ko/pricing)

## Downloads and updates

On macOS 12 or later, open the DMG and drag IMgest to Applications. If IMgest is already installed, open Preferences → Updates → Check now, then choose Install Update to keep your registration, settings and backup history.

macOS 12 이상에서 DMG를 열고 IMgest를 응용 프로그램 폴더로 옮기세요. 이미 설치했다면 앱에서 ‘환경 설정 → 업데이트 → 지금 확인’을 누른 다음 ‘업데이트 설치’를 선택하세요. 등록 정보, 설정과 백업 기록이 유지됩니다.

This repository hosts macOS installers and [Sparkle updates](https://updates.actioncam.dev/appcast.xml). The app source is private.
