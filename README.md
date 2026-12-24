### **ESK · Design Engineer & Product Builder**

디자인 시스템과 인터랙션을 설계하고, 실제 작동하는 소프트웨어로 구현합니다.\
화면의 만듦새와 시스템의 동작 원리를 함께 보며, 설계와 구현 사이의 간극을 줄이는 데 집중합니다.

#### Selected Interactive Work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://johneybi.github.io/flowthing/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/flowthing-dark.png"><img src="./assets/flowthing.png" width="100%" alt="Flowthing 홈페이지 열기 · 조명 스위치와 원형 온도 조절기"></picture></a>
      <p><strong><a href="https://github.com/johneybi/flowthing">Flowthing</a></strong><br><a href="https://johneybi.github.io/flowthing/">Demo ↗</a> · <a href="https://johneybi.github.io/flowthing/?page=lab">Assembly Lab ↗</a></p>
      React로 기기 명세(JSON)를 검증하고 IoT 제어 화면을 조립합니다. 읽기 전용 센서에는 조작 버튼 대신 측정값만 표시합니다.
    </td>
    <td width="50%" valign="top">
      <a href="https://johneybi.github.io/quilt-ui-kit/design-system/examples/design-lab/?view=motion&amp;lab=tokens"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/quilt-dark.png"><img src="./assets/quilt.png" width="100%" alt="Quilt 모션 실험실 열기 · 목록이 220ms와 360ms에 걸쳐 나타나는 두 장면과 시간 곡선"></picture></a>
      <p><strong><a href="https://github.com/johneybi/quilt-ui-kit">Quilt</a></strong><br><a href="https://johneybi.github.io/quilt-ui-kit/design-system/examples/design-lab/?view=motion&amp;lab=tokens">Motion Lab ↗</a> · <a href="https://johneybi.github.io/quilt-ui-kit/design-system/examples/overview-lab/?variant=quilt&amp;view=overview">Overview ↗</a></p>
      Svelte 5로 만든 디자인 시스템입니다. 대시보드의 색상·밀도를 바꾸고, 목록 모션의 지속 시간·가속 곡선·항목별 시차를 A/B로 비교합니다.
    </td>
  </tr>
</table>

#### Products & Systems

| Project &amp; stack | What it is &amp; key engineering decision |
| :--- | :--- |
| [**SOROK**](https://github.com/johneybi/whisper-batch-tool)<br><sub>Electron · React<br>Rust · WASAPI</sub> | Windows용 로컬 전사 앱입니다. 파일 대기열과 실시간 채널 자동 전사를 구분하고, TXT·SRT 미리보기를 Rust 전사 엔진 및 앱 오디오 캡처와 연결했습니다. |
| [**InvestKitchen**](https://github.com/johneybi/InvestKitchen#the-product-experience)<br><sub>Python · MCP<br>[Svelte · Tauri](https://github.com/johneybi/InvestKitchen/pull/97)<br>Draft PR #97</sub> | 직접 호스팅하는 투자 의사결정 도구입니다. 시장 자료와 계좌 상태를 함께 보되, AI 제안과 사용자 승인을 분리했습니다. 승인한 변경은 저장 후 다시 읽어 확인합니다. |
| [**KeyStitch Native**](https://github.com/johneybi/keystitch-native/blob/keystitch-native/README.ko.md)<br><sub>Rust · Virtual HID</sub> | Windows와 Mac에서 키보드·마우스·클립보드를 공유합니다. 한영 전환 직후 첫 글자가 잘못 입력되는 문제를 재현하고 Mac에서 첫 키 입력을 20ms 늦췄습니다. [두 기기 간 25회 검증](https://github.com/johneybi/keystitch-native/blob/341e5cffb54cec1eba599e10b2d84f2996db72d5/macos-vhid/README.md#actual-windows-to-mac-wire-and-browser-result) |

<details>
<summary>English overview</summary>

I design systems and interactions, and build them into working software.\
Working across visual craft and underlying system behavior, I focus on closing the gap between design and implementation.

- [**Flowthing**](https://github.com/johneybi/flowthing) — A React design system and command runtime that validate JSON device specifications and turn them into interactive IoT controls. [Demo](https://johneybi.github.io/flowthing/) · [Assembly Lab](https://johneybi.github.io/flowthing/?page=lab)
- [**Quilt**](https://github.com/johneybi/quilt-ui-kit) — A Svelte 5 design system for exploring color and density on a dashboard and comparing motion duration, easing, and stagger side by side. [Motion Lab](https://johneybi.github.io/quilt-ui-kit/design-system/examples/design-lab/?view=motion&lab=tokens) · [Overview](https://johneybi.github.io/quilt-ui-kit/design-system/examples/overview-lab/?variant=quilt&view=overview)
- [**SOROK**](https://github.com/johneybi/whisper-batch-tool) — A local-first Windows transcription app that connects an Electron and React workspace to a Rust transcription engine and WASAPI audio capture.
- [**InvestKitchen**](https://github.com/johneybi/InvestKitchen#the-product-experience) — A self-hosted investment workspace that separates AI suggestions from user approval and reads back saved changes to verify them. [Web and desktop preview](https://github.com/johneybi/InvestKitchen/pull/97)
- [**KeyStitch Native**](https://github.com/johneybi/keystitch-native) — A Rust beta for sharing input and an authenticated clipboard between Windows and Mac. In the Fn+F19 profile, a 20 ms delay protects the first keystroke after switching between Korean and English. [Test results](https://github.com/johneybi/keystitch-native/blob/341e5cffb54cec1eba599e10b2d84f2996db72d5/macos-vhid/README.md#actual-windows-to-mac-wire-and-browser-result)

</details>

---

<sub>Design Systems · Interaction &amp; Motion · Local-first Product Engineering</sub>
