# 김주승 · 게임 클라이언트 프로그래머

C++와 DirectX 11 자체 엔진으로 전투, 애니메이션, 네트워크, 툴을 직접 만들어 왔습니다.
추측하지 않고 측정해서 확인하고, 만든 것은 테스트와 기록으로 남깁니다.

---

## 프로젝트

<table>
<tr>
<td width="33%" valign="top">

<a href="https://github.com/juseungkim20230501/DNF_DX11"><img src="https://img.youtube.com/vi/KMZyctbU96w/hqdefault.jpg" alt="던전앤파이터 모작"></a>

### [던전앤파이터 모작](https://github.com/juseungkim20230501/DNF_DX11)

1인 · 2026.12 · C++17, DirectX 11, Winsock TCP

- 3축 판정과 바닥 타원 판정, 캔슬·히트 구간을 JSON으로 분리해 실행 중 편집
- 라이브러리 없이 TCP 서버와 2인 파티 동기화, 방장 인계
- 파티원 합류 순간 프레임 시간 216ms → 16ms
- 콘솔 테스트 69개 항목, 30분 반복 테스트

[영상](https://youtu.be/KMZyctbU96w)

</td>
<td width="33%" valign="top">

<a href="https://github.com/juseungkim20230501/LostArk"><img src="https://img.youtube.com/vi/Y82l5NCeTlQ/hqdefault.jpg" alt="로스트아크 모작"></a>

### [로스트아크 모작](https://github.com/juseungkim20230501/LostArk)

4인 팀 · 2026.07 ~ 10 · C++, DirectX 11, HLSL

- 클라이언트 전투·애니메이션·이펙트 툴 담당, 본인 커밋 270개
- 천 시뮬레이션 버그를 다섯 원인으로 나눠 추적하고 솔버 재작성
- 클라이언트 표시와 서버 판정이 같은 히트 데이터를 쓰도록 통일
- 돌진이 벽을 넘지 않도록 경로 샘플링 후 이분 탐색

[영상](https://youtu.be/Y82l5NCeTlQ)

</td>
<td width="33%" valign="top">

<a href="https://github.com/juseungkim20230501/DarkSouls_DX11"><img src="https://img.youtube.com/vi/iW4vkSJ2XQU/hqdefault.jpg" alt="다크소울 모작"></a>

### [다크소울 모작](https://github.com/juseungkim20230501/DarkSouls_DX11)

1인 · 2026.04 ~ 07 · C++, DirectX 11, HLSL

- 상태 77개의 플레이어 FSM, 내적 기반 패리·백스탭
- 상태 패턴 보스 AI, 거리에 맞춰 공격 11종 선택
- 공간 그리드 해시 충돌과 레이캐스트
- 디퍼드 렌더링, 포인트 라이트 절두체 컬링

[영상](https://www.youtube.com/watch?v=iW4vkSJ2XQU)

</td>
</tr>
</table>

**메이플스토리 모작** · 1인 · 2026.01 · C++, WinAPI, GDI+ · [영상](https://www.youtube.com/watch?v=AAn9qLsQruE)
선분 지형 이동, 스킬 6종과 보스 패턴, 인벤토리·상점·장비·퀘스트 UI

---

## 기술

- **언어**: C++ (C++17)
- **그래픽스**: DirectX 11, HLSL, 디퍼드 렌더링
- **네트워크**: Winsock TCP, 스레드와 메시지 큐 구조
- **툴**: ImGui 기반 애니메이션·이펙트·배치 편집기

모든 모작은 학습과 포트폴리오 목적이며, 원작 리소스의 저작권은 각 원저작권자에게 있습니다.
