Fedora-specific setup lives in [`fedora.md`](./fedora.md).

Last reviewed on Plasma 6.8.

> [!WARNING]
> Always safely remove USB drives. Linux caches writes to them, and Dolphin's copy progress only follows the real write since [KDE Frameworks 6.32](https://blogs.kde.org/2026/10/27/fixing-kio-copy-to-usb-stick-and-network-filesystems/).

## Panel (Taskbar)

### 시스템 트레이 설정

일반 / 항목 / 전원과 배터리 / 항상 표시

### Minimize All Windows

See https://www.reddit.com/r/kde/comments/5sel7m/comment/n8t1qe6

'바탕화면 엿보기'가 기본값이나 '모든 창 최소화'로 작동하도록 변경할 수 있음

모든 창 최소화 설정 / 키보드 단축키 / 클릭한 것처럼 위젯 활성화: `Meta + D`

## Touchpad Gestures

Enabled by default. Not customizable. See https://kde.org/ko/announcements/plasma/5/5.25.0/

## Virtual Desktops

시스템 설정 / 창 관리 / 가상 바탕 화면 / 전환 시 사용할 애니메이션: 없음

Applies to both `Ctrl + Meta + Left/Right` and four-finger horizontal swipes.

## Screen Reader

시스템 설정 / 키보드 / 단축키 / 접근성 / 스크린 리더 켜고 끄기: `Meta + Alt + S` 단축키 비활성화

## KRunner

See https://www.reddit.com/r/kde/comments/v9snu6/comment/ne5anfl

> I just managed it. For some reason some (but not all) applications do have a `.desktop` file in `~/.local/share/applications/`, while some others don't. I can only guess that their \*`.desktop` file is in some other path, but not in the home directory, because I can't find them there with FSearch.
>
> So move the \*`.desktop` file in `~/.local/share/applications/` of the applications that appear twice in KRunner to some other path. Then check if it still appears multiple times in the KRunner menu. If it only appears once, start it to make sure it's working. Then you can safely remove the `*.desktop` file that you just moved.
