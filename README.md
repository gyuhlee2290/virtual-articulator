# 가상 교합기 (Virtual Articulator) — Dental Articulator Software

**한국어** · [English](#english) · [日本語](#日本語)

상·하악 스캔(STL·PLY)을 평균치 교합기에 올려, 하악을 움직이며 어디가 닿고 어디가 떨어지는지 보는 Windows용 프로그램입니다. 현재 판은 **2.0 beta 6(시험판)** 입니다.

> [!WARNING]
> **시험용입니다.** 평균치 교합기로 계산한 운동이라 환자의 실제 운동과 다를 수 있습니다. 이 프로그램의 결과만으로 진단하거나 치료를 결정하지 마시고, 프로그램이 만든 참고 STL로 바로 보철을 제작하지 마세요.

## 할 수 있는 일

- 전방·측방 운동을 재현하며 부위별 간극과 접촉 확인
- 가상 교합지로 운동별 접촉 기록, 구치 이개 그래프 보기
- 단면 보기, 거리 재기, 화면 캡처
- 교두감합위 접촉은 남기고 구치부 운동 간섭만 지운 참고 STL 만들기(시험 기능)
- 한국어·영어·일본어 화면

## 받기와 실행

1. 이 저장소의 **Releases**에서 실행 파일(`.exe`)을 받습니다. 설치는 필요 없습니다.
2. 상·하악 스캔 파일이 든 폴더를 실행 파일 아이콘 위에 끌어다 놓으면 브라우저에 증례가 열립니다.
3. 자세한 사용법은 [사용설명서](https://gyuhlee2290.github.io/virtual-articulator/%EC%82%AC%EC%9A%A9%EC%84%A4%EB%AA%85%EC%84%9C.html)를 보세요. 프로그램 안의 [사용설명서] 단추로도 볼 수 있습니다.

처음 실행할 때 Windows가 "PC를 보호했습니다"라는 창을 띄울 수 있습니다. 서명되지 않은 프로그램이기 때문입니다. Releases에 적힌 SHA-256 값과 받은 파일의 값이 같은지 확인한 뒤 실행하세요.

## 환자 정보

- 환자 파일은 사용자의 PC 안에서만 읽으며 밖으로 보내지 않습니다.
- 인터넷이 연결되어 있으면 시작할 때 새 판이 있는지 확인하려고 판 번호만 읽어 옵니다.
- **이 저장소에 환자 스캔, 화면 캡처, 환자 이름이 든 파일 이름을 올리지 마세요.** 구강 스캔도 환자 자료입니다.

## 사용 조건

진료·교육 목적으로 무료로 쓰고, 원본 그대로 나누어 줄 수 있습니다. 허락 없이 판매하거나 고쳐서 배포할 수 없습니다. 오픈소스 프로그램이 아니며 소스는 공개하지 않습니다. 전문은 [LICENSE.md](LICENSE.md), 함께 쓰인 부품은 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다.

© 2026 이규형 (Gyuhyong Lee)

---

## English

A virtual **dental articulator** for Windows. It mounts upper and lower scans (STL or PLY) on an average-value articulator, moves the mandible, and shows where the teeth touch and where they separate. Current version: **2.0 beta 6 (test version)**.

**For testing only.** Movements are calculated from average values and may differ from the patient's actual movements. Do not diagnose or decide treatment from this program alone, and do not manufacture a restoration directly from the reference STL it creates.

Download the `.exe` from **Releases** (no installation needed), then drag a case folder onto its icon. See the [user manual](https://gyuhlee2290.github.io/virtual-articulator/UserManual_en.html).

Patient files are read only on your PC and are never sent anywhere. When online, the program reads only the latest version number at startup. **Do not upload patient scans, screenshots or patient names to this repository.**

Free for clinical and educational use; you may share it unmodified. Selling it or distributing modified versions requires permission. This is not open-source software. See [LICENSE.md](LICENSE.md).

---

## 日本語

上下顎のスキャン(STL・PLY)を平均値咬合器に装着し、下顎を動かしながら、どこが接触しどこが離れるかを見る Windows 用プログラムです。現在の版は **2.0 beta 6(試験版)** です。

**試験用です。** 平均値で計算した運動のため、患者さんの実際の運動とは異なることがあります。このプログラムの結果だけで診断や治療方針の決定をしないでください。作成した参考 STL からそのまま補綴物を製作しないでください。

**Releases** から `.exe` をダウンロードし(インストール不要)、症例フォルダーをアイコンの上にドラッグしてください。詳しくは[取扱説明書](https://gyuhlee2290.github.io/virtual-articulator/UserManual_jp.html)をご覧ください。

患者ファイルはお使いの PC の中だけで読み込み、外部へは送信しません。インターネット接続時は、起動時に最新の版番号だけを読み取ります。**患者さんのスキャン、画面キャプチャ、氏名をこのリポジトリに載せないでください。**

診療・教育目的で無料で使え、改変しなければ配布もできます。許可なく販売したり、改変して配布したりすることはできません。オープンソースではありません。[LICENSE.md](LICENSE.md) をご覧ください。
