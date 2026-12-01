# 검증 기록

최초 작성일: 2026-11-12. 최신 기록: 2026-11-16 (Asia/Seoul). 이 문서는 초기 로컬 검사와 후속 GitHub Actions에서 관측한 결과, 미검증 범위를 구분합니다. 제품의 일반적인 성공률이나 실제 출력 품질의 인증이 아닙니다.

## 2026-11-16 v0.10 미리보기·형상 점검 (미출시, 로컬 검증)

로컬 앱 서버와 앱 브라우저에서 직접 확인했습니다. 실제 CAD를 생성했고, 프린터·슬라이서 결과는 아닙니다.

1. 벽 0.8 mm, 칸막이 2개 수납함: “확인할 점이 있어요”와 “가장 얇은 부분 0.80 mm (바깥 벽) · 1.9줄” 주의가 표시됐습니다.
2. **이 치수 고치기** → 벽 두께 입력으로 이동·선택 → 1.2 입력 시 이전 결과가 숨겨짐 → 다시 생성 → “형상 점검 통과”.
3. 입체·정면·측면·윗면 전환과 치수선 확인. 첫 구현에서 정면 시점의 세로(깊이) 치수가 점으로 겹쳐 보이던 문제,
   어두운 음영, 수납함에도 끼움 여유가 표시되던 문제, 미리보기 영역이 카드 밖으로 넘쳐 확대 도구가 잘리던 문제를
   찾아 고쳤습니다.
4. 모바일 폭(375 px)에서 가로 넘침 0.
5. 120 × 80 × 35 mm 다음 100 × 80 × 55 mm로 다시 생성: 이전 모델이 회색 점선으로 겹쳐 보이고 칩에
   “이전 120 × 80 × 35 mm”가 표시됐습니다. 첫 구현에서 칩 문구가 세 줄로 줄바꿈되던 문제를 고쳤습니다.
6. 합성 프린터(`--nozzle 0.6`)의 상태를 읽은 뒤 모델 화면으로 돌아가자 “프린터가 보고한 0.6 mm 노즐로 점검”
   버튼이 나타났고, 누르면 0.6 mm(압출 폭 0.63 mm) 기준으로 다시 계산됐습니다. 저장된 작업은 0.4 mm 점검을 유지합니다.
7. PR #4의 설치 패키지 CI가 세 OS 모두 `KeyError: 'review_sha256'`로 실패했습니다. 추가한 설치 검사 변수 이름이
   이후 Studio 검토 변수를 덮어쓴 원인을 찾아 고쳤고, 로컬에서 wheel을 설치해 설치 검증 **294 / 294개**가 통과했습니다.

자동 검사는 형상 점검 단위 테스트(T자 형상으로 돌출부 3.00 cm² 검출 포함), UI 상태 검사, 데스크톱·모바일 브라우저
사례로 반복합니다. 수치는 이 문서 갱신 시점의 로컬 실행 결과를 PR 설명에 기록합니다.

### 프로덕션 준비 점검 (같은 PR, 로컬)

별도의 독립 리뷰가 `main...HEAD` 변경을 읽고 9건을 보고했습니다. 모두 재현·확인한 뒤 고치고 회귀 테스트(`tests/test_review_regressions.py`, 브라우저 사례)를 남겼습니다.

| 심각도 | 문제 | 조치 |
|---|---|---|
| 높음 | “노트북 거치대”, “모니터 거치대”가 휴대폰 거치대로 생성됨 | 하중 받침대는 거절, 다른 물건 거치대(헤드폰·카메라 등)는 질문 |
| 중간 | “수납함 2x3칸”, “케이블 받침 6mm x 5개”가 두 숫자 치수로 잘못 읽혀 실패. “이어폰 케이블…”이 수납함으로 감 | 뒤에 칸·개·줄이 오거나 단위가 없으면 치수로 보지 않음. 템플릿 단어가 일상 물건 이름보다 우선 |
| 중간 | 막히거나 실패한 슬라이스를 기록·진행 단계가 “준비됨”으로 표시 | 준비된 프로젝트 파일 또는 성공한 슬라이스만 인정, 계획 검토·막힘을 따로 표시 |
| 중간 | 케이블 받침·프레임에서 제약값일 뿐인 “바깥 벽”으로 잘못된 실패 | 실제 형상의 두께(홈 사이 벽·홈 아래 바닥·포켓 둘레·포켓 아래 바닥)만 판정 |
| 중간 | 면적 0 삼각형이 있으면 점검 예외가 생성 자체를 막을 수 있음 | 0 면적 건너뜀, 점검 실패 시 모델은 유지하고 점검만 없음 |
| 중간 | 구매 비교 재료비 열이 이전 모델 값으로 남음 | 화면을 열 때 현재 모델로 다시 계산 |
| 낮음 | “등판 두께”가 기기 두께로 해석 | 벽 두께로 해석 |
| 낮음 | 관계없는 모델이 이전 윤곽으로 표시 | 같은 템플릿만 비교, 저장 위치 변경 시 초기화 |
| 낮음 | STL 등 아무 링크나 “3MF 내려받음”으로 기록 | 3MF 링크만 인정 |

추가 점검: 최대 크기 모델의 생성 0.05~0.84초, 형상 점검 6 ms 이하, 미리보기 데이터 0.19 MB 이하. 새 UI 색 대비를 WCAG AA(4.5:1)
이상으로 조정했습니다(진행 단계 보조 글자 2.96 → 4.69, 상태 표시 흰 글자 2.26·3.09 → 5.2 이상). `SECURITY.md`에 프린터 LAN
연결의 보안 경계(발급 기관 미검증·세션 인증서 고정 포함)를 기록했습니다. PR CI의 macOS 설치 검사 1회는 실행 취소로 끝나 재실행에서 통과했습니다.

자동 검사: Python **694개**, UI 상태 **203개**, Chromium **80개**, 로컬 wheel 설치 검증 **309 / 309개** 통과.

### 건축주 시점 점검 5차: 재료 설정 (같은 PR, 로컬)

| 관찰 | 조치 |
|---|---|
| 재료 설정 화면 맨 위가 아직 할 일이 없는 “작업 저장” 카드 | 프로필·사용 조건 카드를 먼저, 저장 카드를 그 아래로 |
| 프로필 파일이 없는 초보자가 무엇을 가져와야 할지 모름 | Bambu Studio 프리셋 묶음 내보내기 안내(버전에 따라 메뉴 이름이 다를 수 있음을 명시) |
| 프린터 상태에서 이미 읽은 노즐·재료 정보를 8개 입력에 다시 손으로 입력 | 빈 칸에만 프린터 모델·노즐 지름을 채우고, AMS 슬롯별 재료 식별자를 직접 골라 채움. 확인 안내 표시 |

합성 프린터 상태를 읽은 뒤 재료 설정에서 “프린터 모델·노즐 채우기” → 모델·0.4 mm 입력, “AMS 1·슬롯 1: PLA Basic (GFA00)” →
재료 식별자 GFA00 입력을 확인했습니다. 처음에는 결과 안내가 화면 아래쪽 알림에 나와 보이지 않아 버튼 바로 아래로 옮겼습니다.

자동 검사: Python **687개**, UI 상태 **203개**, Chromium **78개** 통과.

### 건축주 시점 점검 4차: 구매 비교와 모델 연결 (같은 PR, 로컬)

구매 비교는 kg당 단가만 계산해 “이 모델을 뽑는 데 재료비가 얼마인가”에 답하지 못했습니다. 형상 점검의 재료 상한(g)을
숫자로 함께 저장하고, 구매 비교에 현재 모델 재료비 상한 열과 설명을 추가했습니다. 결과 카드의 재료 항목에서 바로 이동합니다.

실제 앱에서 120 × 80 × 35 mm 수납함(약 55.9 g) 생성 → “구매 비교에서 재료비 보기” → 상단 안내 → 세 상품 비교:
5 kg ₩95,000 상품 약 ₩1,062, 1 kg ₩32,000(배송 포함) 약 ₩1,789, 배송비 미확인 상품은 “배송비 제외 금액”으로 표시했습니다.
이 회차에서 바로 앞 브라우저 사례가 모바일에서 계획 응답 전에 확인 대화를 검사하던 경쟁 조건을 찾아, 응답을 기다린 뒤
확인하도록 고쳤습니다(연속 2회 통과).

자동 검사: Python **687개**, UI 상태 **202개**, Chromium **76개** 통과.

### 건축주 시점 점검 3차: 요청 문장 이해 (같은 PR, 로컬)

사용자가 처음 입력할 만한 15개 문장을 규칙 해석기에 넣어 확인했습니다.

| 문장 | 이전 | 이후 |
|---|---|---|
| 서랍 정리함 3칸, 서랍 안쪽이 30x20cm 높이 6cm | **30x20cm를 말없이 무시**하고 120 × 80 × 60 mm | 300 × 200 × 60 mm, 칸막이 2, 안쪽 치수 사용 안내 |
| USB 케이블 3개 받침 | 홈 5개 | 홈 3개 |
| 휴대폰 거치대 두께 9mm 케이스 포함 | 기기 두께 12 mm(무시) | 9 mm, 벽 두께는 그대로 |
| 태블릿 받침대 | 휴대폰 크기 70 × 80 × 90 | 160 × 80 × 120, 기기 두께 10 mm, 시작 크기 안내 |
| 펜꽂이 / 명함 꽂이 / 이어폰 정리 | “무엇을 만들까요?” | 각각 시작 크기를 밝힌 수납함 |
| 사진 넣는 액자 10cm 원형 | “무엇을 만들까요?” | 지름 100 mm 포켓, 프레임 113 × 113 mm로 키움 안내 |
| 모니터 받침대 / 모니터 스탠드 | 질문 / 휴대폰 거치대로 오인 | 하중 구조라 만들지 않는다고 안내 |

기본값 안내도 “기본값: width = 80 mm”처럼 영문 필드 이름이 줄마다 나오던 것을 “입력하지 않아 기본값을 쓴 치수: 가로 80 mm, …”
한 줄로 바꿨습니다. 앱 브라우저에서 액자 요청 → 제작안 → 생성(113 × 113 × 7 mm, 형상 점검 통과)을 확인했습니다.

자동 검사: Python **687개**, UI 상태 **201개**, Chromium **74개** 통과.

### 건축주 시점 점검 2차: 기록·연결·프린터 보고 (같은 PR, 로컬)

| 관찰 | 조치 |
|---|---|
| 작업 기록의 제목이 모두 “칸막이 수납함 · 120 × 80 × 35 mm”로 같아 벽 0.8 mm 작업과 잘 나온 작업을 구분할 수 없음 | 기록마다 핵심 치수·형상 점검·슬라이스 상태·메모 앞부분 표시 |
| 성공한 출력만 다시 찾을 방법이 없음 | 출력 성공·실패·미기록 필터(불러온 기록 기준이며 몇 개 중 몇 개인지 표시) |
| 정상 연결일 때도 연결 카드가 첫 화면 위쪽을 차지함 | 정상이고 복구할 기록이 없으면 한 줄로 축소, 문제가 있으면 전체 설명 유지 |
| 프린터가 완료를 보고해도 결과 기록과 이어지지 않음 | 결과 카드에 프린터 보고를 안내만 하고 결과는 자동 선택하지 않음 |

실제 앱에서 합성 프린터(`--state FINISH`) 상태를 읽은 뒤 기록에서 작업을 열자 안내가 나타나고 결과 선택은 “아직 출력하지
않음”을 유지했습니다. 첫 구현의 어색한 문구(“…보고함”를 보고했습니다)를 고쳤습니다. 기록을 연 뒤 왼쪽 메뉴 강조가
‘작업 기록’에 남은 듯 보인 화면은 다시 확인한 결과 캡처 지연이었고 실제 상태는 ‘모델 만들기’였습니다.

자동 검사: Python **681개**, UI 상태 **201개**, Chromium **72개** 통과.

### 건축주 시점 점검과 진행 단계 (같은 PR, 로컬)

빈 데이터 폴더로 처음 여는 사용자의 여정을 따라가며 확인한 문제와 조치입니다.

| 관찰 | 조치 |
|---|---|
| 한 화면이 약 4,800 px로 길고 현재 위치·다음 할 일이 보이지 않음 | 모델 화면 위에 진행 단계(치수 → 만들기·점검 → 출력 준비 → 결과 기록)와 다음 행동 버튼 하나 |
| 출력 준비 영역이 Studio 버전·설정 묶음 설명부터 시작해 초보자가 할 일을 찾기 어려움 | 결과 카드에 “가장 쉬운 출력 방법”(3MF 내려받기 → Studio에서 열기 → 결과 기록) |
| 다음 행동 버튼으로 이동하면 고정된 진행 단계에 대상이 가려짐 | 데스크톱 이동 대상에 상단 여백, 모바일은 고정하지 않음 |
| 점검 주의가 있으면 내려받은 뒤에도 다음 행동이 계속 “점검 결과 보기”에 머묾 | 사용자가 다음 단계로 진행하면 그 단계를 따라감 |

실제 앱에서: 생성 → “출력 방법 보기” → 3MF 클릭 시 “3MF 내려받음” → “결과 기록하기”가 결과 입력에 초점 → 성공 저장 시 네 단계 완료 →
치수를 바꾸면 처음 단계로 돌아감. 모바일 375 px에서 2×2 배치, 가로 넘침 0. 연결 상태 카드가 첫 화면 위를 차지하는 점은
복구 흐름 회귀 위험이 있어 이번 범위에서 제외했습니다.

자동 검사: Python **680개**, UI 상태 **199개**, Chromium **70개** 통과.

### 휴대폰 거치대 템플릿 (같은 PR, 로컬)

1. 시작안 목록의 **책상 휴대폰 거치대** → 치수 준비 → 생성: 70 × 80 × 90 mm, 형상 점검 통과. 입력 이름이
   “등판 각도 · °”, “홈 여유 · mm”로 표시됩니다(첫 구현의 “지름 여유” 표기를 고쳤습니다).
2. “각도를 75도로 바꿔줘” → 변경 검토 “등판 각도: 65 → 75 °” → 적용 → 다시 생성. 첫 구현에서 브라우저의 수정
   응답 검사가 12개 항목 고정 목록이라 거치대 제안을 거부했고, 단위가 mm로 표시되던 문제를 고쳤습니다.
3. 같은 크기에서 각도만 바꾸면 이전 모델 윤곽이 나타나지 않던 문제(외곽 상자만 비교)를 정점 서명 비교로 고쳤고,
   “이전 모델 · 같은 크기”로 표시됩니다.
4. 기존 세 템플릿의 저장 파라미터는 같은 12개 항목을 유지하며, 기존 시작안 해시·수정 기록 테스트가 그대로 통과합니다.
5. 설치 패키지 검증(로컬 wheel)에 거치대 모델을 추가해 **309 / 309개** 통과. 추가 작업 수에 맞게 재시작 색인·기록
   페이지·복원 다운로드 기대값을 갱신했습니다.

자동 검사: Python **680개**, UI 상태 **198개**, Chromium **68개**(데스크톱·모바일) 통과.

## 2026-12-01 v0.47.0 공개 릴리스

[v0.47.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.47.0)을 2026-12-01 07:39:23 UTC에 `3e3e541`에서 게시했습니다(PR #47, 3D 뷰 치수 태그 제자리 편집).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/46598109391) Python **880개**·컨트롤러 **232개**·Chromium **158개**(태그 편집 적용·Esc 취소·범위 밖 값 유지·되돌리기 연동·필드가 아닌 길이는 편집 불가 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/46598109319) 세 OS 각 **414개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/46598109488)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/46600056229)도 차수 1에
게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(417,277바이트, `1e1c662d7a7fe031…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이
내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 화면 동작 변경이며 슬라이스 결과와 실물 출력 검증이 아닙니다.

## 2026-11-27 v0.46.0 공개 릴리스

[v0.46.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.46.0)을 2026-11-27 05:55:34 UTC에 `7a892bb`에서 게시했습니다(PR #46, 스튜디오 초안 되돌리기·다시 하기).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/45947074909) Python **880개**·컨트롤러 **232개**·Chromium **156개**(버튼·단축키 되돌리기와 다시 하기, 새 수정 시 다시 하기 기록 삭제, 입력칸 안 단축키 비가로채기, 템플릿 변경 시 새 기록 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/45947075365) 세 OS 각 **414개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/45947074920)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/45948600310)도 차수 1에
게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(415,490바이트, `6cf7064151d442d2…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이
내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 화면 동작 변경이며 슬라이스 결과와 실물 출력 검증이 아닙니다.

## 2026-11-26 v0.45.0 공개 릴리스

[v0.45.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.45.0)을 2026-11-26 00:13:58 UTC에 `d864073`에서 게시했습니다(PR #45, 뷰포트 정리·프린터와 첫 안내를 설정 패널로 이동·한 줄 칩).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/45725674534) Python **880개**·컨트롤러 **232개**·Chromium **154개**(패널 안 프린터·첫 안내 카드, 적합 칩 한 줄·툴팁, 모바일 칩 배치 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/45725674579) 세 OS 각 **414개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/45725674482)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/45727155123)도 차수 1에
게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(413,829바이트, `dc96dd758c9ce929…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이
내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 화면 배치 변경이며 슬라이스 결과와 실물 출력 검증이 아닙니다.

## 2026-11-25 v0.44.0 공개 릴리스

[v0.44.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.44.0)을 2026-11-25 02:26:53 UTC에 `b795391`에서 게시했습니다(PR #44, 데스크톱형 스튜디오 앱·플레이트·예시 세트·모서리 둥글기·어두운 테마).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/45531469363) Python **880개**(모서리 둥글기 규칙·0일 때 기존 해시 유지 포함)·컨트롤러 **232개**·Chromium **152개**(탭 전환, 플레이트 추가·삭제·전환, 예시 세트, 화면별 작업대 배치 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/45531469033) 세 OS 각 **414개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/45531469167)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/45532907277)도 차수 1에
게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(412,970바이트, `0776bf9cf74d2611…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이
내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 화면·형상 변경이며 슬라이스 결과와 실물 출력 검증이 아닙니다.

## 2026-11-23 v0.43.0 공개 릴리스

[v0.43.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.43.0)을 2026-11-23 04:18:11 UTC에 `0ab1ef4`에서 게시했습니다(PR #43, 모델링 스튜디오 배치·실시간 미리보기).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/45109732717) Python **875개**(미리보기와 생성 결과 일치, 작업 미저장, CAD 잠금 사용 중 409 포함)·컨트롤러 **232개**·Chromium **140개**(스튜디오 세 열 배치, 치수 변경 시 실시간 갱신, 잘못된 치수 표시, 끄기 기억, 템플릿 변경 사례 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/45109732712) 세 OS 각 **414개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/45109732633)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/45110978044)도 차수 1에
게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(396,160바이트, `8648bf2c352ae2e9…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이
내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 실시간 미리보기는 형상 표시이며 파일·슬라이스·실물 출력 검증이 아닙니다.

## 2026-11-23 v0.42.0 공개 릴리스

[v0.42.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.42.0)을 2026-11-23 02:33:09 UTC에 `55272b8`에서 게시했습니다(PR #42, 기울인 키캡 옆벽 두께·매끈한 옆벽·스템 입구 모따기).
수정 전후를 같은 방법(x=0 단면, 안쪽 공간 높이까지 12개 높이)으로 재면 1.3 mm 옆벽의 최소 두께가 6°에서 1.12→1.31 mm, −10°에서 0.90→1.31 mm, ±12°에서 0.78→1.31 mm이며 평평한 키는 1.37 mm로 같습니다.
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/45099916657) Python **871개**(낮은 쪽 벽 두께·단조로운 옆벽, 기울인 2.25u·6.25u 단일 솔리드 사례 포함)·컨트롤러 **232개**·Chromium **136개**,
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/45099916655) 세 OS 각 **414개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/45099916683)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/45100815102)도 차수 1에
게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(393,423바이트, `b3048ea394665a60…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이
내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 실물 출력과 스위치 맞춤(모따기한 입구 포함)은 검증하지 않았습니다.

## 2026-11-22 v0.41.0 공개 릴리스

[v0.41.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.41.0)을 2026-11-22 13:57:00 UTC에 `2414b33`에서 게시했습니다(PR #41, 다듬은 키캡 몸통·열별 윗면 기울기·부드러운 음영).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/45029355722) Python **869개**·컨트롤러 **232개**·Chromium **136개**(요청으로 6° 기울인 키캡 생성→“기울기 2도 줄여줘” 수정→0°로 되돌려 이전 형태 확인 사례 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/45029355577) 세 OS 각 **414개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/45029355559)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/45030119243)도 차수 1에
게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(393,113바이트, `35cc2ec07c7e9911…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이
내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 다듬은 키캡과 기울인 키캡의 실물 출력·스위치 맞춤은 검증하지 않았습니다.

## 2026-11-22 v0.40.0 공개 릴리스

[v0.40.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.40.0)을 2026-11-22 12:23:08 UTC에 `2a5c170`에서 게시했습니다(PR #40, 출력판에 놓아 보기·PNG 저장).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/45021251923) Python **864개**·컨트롤러 **232개**·Chromium **134개**(실제 CAD를 U1·A1 mini 출력판에 놓아 판정·다시 불러온 뒤 선택 유지·PNG 저장·불러온 STL의 X2D 판정·합성 프린터 보고로 출력판 자동 선택을 보는 데스크톱·모바일 사례 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/45021251956) 세 OS 각 **414개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/45021251931)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/45021964721)도 차수 1에
게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(390,010바이트, `b2eba0262c229b7a…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이
내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 출력판 크기는 Bambu Studio 02.09.01.70 기종 정의와 Snapmaker U1 공식 사양에서
가져왔고, 실제 출력으로 맞는지 확인한 값은 아닙니다.

## 2026-11-22 v0.39.0 공개 릴리스

[v0.39.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.39.0)을 2026-11-22 11:11:35 UTC에 `020f6bc`에서 게시했습니다(PR #39, Klipper·Moonraker 읽기 전용 상태).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/45015387839) Python **859개**·컨트롤러 **229개**·Chromium **128개**(합성 Moonraker 서버로 API 키 거부·툴헤드 4개·입력 변경 후 재확인을 보는 데스크톱·모바일 사례 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/45015387903) 세 OS 각 **413개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/45015387834)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/45016060741)도
차수 1에 게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(383,778바이트, `b422431cf1f4a6c1…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스
커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 같은 날 로컬 네트워크(192.168.0.0/24)에 7125 포트가 열린 기기가 없어 실제
Klipper 프린터(Snapmaker U1 포함)는 아직 읽지 않았습니다.

## 2026-11-22 v0.38.0 공개 릴리스

[v0.38.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.38.0)을 2026-11-22 10:23:31 UTC에 `65ece68`에서 게시했습니다(PR #38, Studio 실행 중 프린터 찾기·15개 기종 코드·필드 점검 도구).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/45011536256) Python **850개**·컨트롤러 **228개**·Chromium **126개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/45011536230) 세 OS 각 **410개**,
[Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/45011536410)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/45012177191)도 차수 1에 게시했습니다. 공개 자산 7개를 인증 없이
내려받아 wheel(376,704바이트, `9ba8a74a0766d60f…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며 보고서가
모두 통과 상태임을 확인했습니다. 실제 프린터에서는 아래 찾기 단계만 확인했고 상태 읽기는 아직입니다.

## 2026-11-22 실제 프린터 찾기(읽기 전용)

같은 Wi-Fi(192.168.0.x)에 있는 실제 Bambu 프린터 한 대로 **찾기 단계만** 확인했습니다. 연결(8883), 액세스 코드,
상태 읽기, 파일 전송, 출력은 하지 않았습니다.

| 항목 | 관측 |
|---|---|
| 응답 | 검색 요청(`M-SEARCH`, 239.255.255.250:1990)에 `HTTP/1.1 200 OK`로 이 PC에 직접 응답 |
| 기종 코드 | `N6` — 설치된 Bambu Studio 02.09.01.70의 기종 정의에서 **X2D** |
| 펌웨어 보고 | `01.02.00.00` |
| 연결 방식 보고 | `cloud`(`DevBind: occupied`, `Devseclink: secure`) |
| 시리얼 | 15자리, 공개 기록에는 남기지 않음 |

발견한 결함과 수정(v0.38.0):

- 이 Mac에서 Bambu Studio가 UDP 2021을 공유 없이 점유해, 기존 찾기는 `listen_unavailable`로 끝났습니다.
  수정 후 같은 상태(2021을 Studio가 점유)에서 4초 찾기 한 번으로 이 프린터를 찾았습니다(`receivers`:
  알림 수신 불가, 검색 응답 사용).
- `N6`을 모르는 코드로 표시했습니다. Studio 02.09.01.70의 15개 `model_id`로 대응표를 넓혔습니다.

이 관측은 이 프린터·펌웨어·네트워크에 한정됩니다. 클라우드 연결 방식의 프린터가 LAN 상태 읽기와 전송을 허용하는지는
아직 확인하지 않았습니다.

## 2026-11-21 v0.37.3 공개 릴리스

[v0.37.3](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.37.3)을 2026-11-21 14:00:23 UTC에 `ba3e2c2`에서 게시했습니다(PR #37, 브라우저 테스트의 빈 데이터 폴더 시작).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44910971347) Python **844개**·컨트롤러 **227개**·Chromium **126개**,
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44910971325) 세 OS 각 **410개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44910971528)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44911613127)도
차수 1에 게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(375,632바이트, `02e0080d4e9e1049…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스
커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 로컬에서는 예전 데이터 폴더에 넣어 둔 표시 파일이 실행 시작 때 지워지고, 다음
실행이 작업 0개에서 시작함을 확인했습니다. v0.37.2 기록에 적은 로컬 실패 원인은 이 릴리스로 해소됐습니다.

## 2026-11-21 v0.37.2 공개 릴리스

[v0.37.2](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.37.2)를 2026-11-21 12:30:57 UTC에 `41d2879`에서 게시했습니다(PR #36, 모델 파일 끌어 놓기).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44903535299) Python **844개**·컨트롤러 **227개**·Chromium **126개**(실제 STL을 끌어 놓아 불러오는 데스크톱·모바일 사례 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44903535364) 세 OS 각 **410개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44903535333)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44904223031)도
차수 1에 게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(375,632바이트, `1201d508049e0c41…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스
커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 로컬에서는 브라우저 테스트용 데이터 폴더(`qa-output/playwright/data`)가 실행 사이에
지워지지 않아 중단된 작업 기록이 쌓이면 연결 표시 검사가 실패할 수 있음을 확인했습니다. CI는 매번 새 폴더를 씁니다.

## 2026-11-21 v0.37.1 공개 릴리스

[v0.37.1](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.37.1)을 2026-11-21 11:12:58 UTC에 `4417769`에서 게시했습니다(PR #35, 스풀 색 채우기·재고 부족 안내·칸 선택 초점 유지).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44897374154) Python **844개**·컨트롤러 **227개**·Chromium **124개**(색 이름으로 색이 채워지고 칸 선택 뒤 초점이 남는지 확인하는 브라우저 사례 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44897374092) 세 OS 각 **410개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44897374093)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44897993375)도
차수 1에 게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(374,865바이트, `750364b8f38ca338…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스
커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다.

## 2026-11-21 v0.37.0 공개 릴리스

[v0.37.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.37.0)을 2026-11-21 10:24:01 UTC에 `5e0c6d2`에서 게시했습니다(PR #34, AMS 칸과 재고 스풀 연결).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44893426063) Python **844개**·컨트롤러 **226개**·Chromium **124개**(합성 프린터 응답으로 칸 연결·재료 경고·이동·해제를 확인하는 브라우저 사례 포함),
[설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44893426031) 세 OS 각 **410개**(스풀을 칸에 연결해 “프린터에 장착”이 되고 실제 재시작·백업 복원 뒤에도 연결이 남는지 확인 포함),
[Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44893426061)가 모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44894136594)도 차수 1에 게시했습니다. PR을 연 직후 GitHub가 몇 분 동안 PR 검사를
시작하지 않았지만 다시 올리지 않고 기다려 정상 실행됐습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(374,082바이트, `556e1607dd00e080…`)이 `SHA256SUMS`·영수증과
같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 실제 프린터가 보고하는 칸 번호·재료 값과의
일치는 확인하지 않았습니다.

## 2026-11-21 v0.36.0 공개 릴리스

[v0.36.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.36.0)을 2026-11-21 08:40:55 UTC에 `7206058`에서 게시했습니다(PR #33, 용어 사전과 첫 사용 안내).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44885293196) Python **841개**·컨트롤러 **225개**·Chromium **122개**(새 용어·안내 브라우저 사례 포함), [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44885293209)
세 OS 각 **408개**(첫 연결 응답에 연결이 맞는 용어 30개 이상과 안내 다섯 단계 확인 포함), [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44885293192)가 모두 실행 차수 1로
통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44885981817)도 차수 1에 게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(370,960바이트, `6675f2221152e956…`)이
`SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 용어 설명이
처음 쓰는 사람에게 실제로 도움이 되는지는 사용자 평가로 확인하지 않았습니다.

## 2026-11-21 v0.35.0 공개 릴리스

[v0.35.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.35.0)을 2026-11-21 06:55:25 UTC에 `1d85d25`에서 게시했습니다(PR #32, 필라멘트 재고와 슬라이스 예상치 수정).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44877201141) Python **836개**·컨트롤러 **224개**·Chromium **120개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44877201115)
세 OS 각 **406개**(스풀 무게 반영·작업만큼 차감, 실제 재시작 뒤 유지, 백업 복원 뒤 유지 포함), [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44877201121)가 모두
실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44877775929)도 차수 1에 게시했습니다. 이번에는 main 실행 로그를 다시 읽을 수 있었습니다. 공개 자산 7개를
인증 없이 내려받아 wheel(360,740바이트, `88c70188a4a55534…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와
같으며 보고서가 모두 통과 상태임을 확인했습니다. 재고 차감 값은 슬라이서 예상치이며 실제 사용량·AMS 슬롯 연결·실물 출력은 확인하지 않았습니다.

## 2026-11-21 v0.34.0 공개 릴리스

[v0.34.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.34.0)을 2026-11-21 03:44:14 UTC에 `1ce91b1`에서 게시했습니다(PR #31, 품질별 슬라이스 4가지 비교).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44861993160), [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44861993176)(세 OS 각 **397개**), [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44861993202)가
모두 실행 차수 1로 성공했고 [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44862598604)도 차수 1에 게시했습니다. 이번에는 GitHub가 실행 로그 내려받기에 저장소 관리자 권한을
요구해(HTTP 403) main 실행의 테스트 개수를 로그에서 다시 읽지 못했습니다. 같은 코드의 [PR 실행](https://github.com/uulab-official/3d-printer-agent/pull/31)에서는 Python **828개**·컨트롤러 **222개**·
Chromium **118개**가 통과했고, Native의 새 비교 단계는 네 설정 모두 슬라이스되고 레이어 순서·재료 증가 검사를 통과했습니다. 공개 자산 7개를 인증 없이
내려받아 wheel(351,623바이트, `b28402093bb7095f…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 비교 값은 슬라이서 예상치이며 실물 출력은 확인하지 않았습니다.

## 2026-11-21 v0.33.0 공개 릴리스

[v0.33.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.33.0)을 2026-11-21 03:09:09 UTC에 `4b5bcea`에서 게시했습니다(PR #30, 불러온 모델을 작업으로 만들어 슬라이스·전송).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44858957287) Python **821개**·컨트롤러 **221개**·Chromium **116개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44858957303)
세 OS 각 **396개**(불러온 방향으로 작업을 만들고 작업 3MF가 슬라이스 경로가 받는 구조인지 확인 포함), [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44858957292)가 모두
실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44859573595)도 차수 1에 게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(347,213바이트,
`18a142bdcb890bf8…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을
확인했습니다. 불러온 모델의 실제 프린터 전송·실물 출력과 메시 벽 두께는 확인하지 않았습니다.

## 2026-11-20 v0.32.0 공개 릴리스

[v0.32.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.32.0)을 2026-11-20 07:37:02 UTC에 `ae6688b`에서 게시했습니다(PR #29, 가진 모델 파일 점검과 출력 방향 추천).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44695085771) Python **819개**·컨트롤러 **221개**·Chromium **114개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44695085682)
세 OS 각 **393개**(돌출부가 있는 STL을 불러와 원본 바이트·“위아래 뒤집기” 추천·돌출부 없는 3MF 확인 포함), [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44695085677)가
모두 실행 차수 1로 통과했고, [승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44696201233)도 차수 1에 게시했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(344,800바이트, `4cf6402754392b2d…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 불러온 모델의 슬라이스·전송, 벽 두께와 실물 출력은 확인하지 않았습니다.

## 2026-11-20 v0.31.0 공개 릴리스

[v0.31.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.31.0)을 2026-11-20 06:52:36 UTC에 `703e69e`에서 게시했습니다(PR #28, 원통 수납컵 템플릿).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44689753988) Python **809개**·컨트롤러 **220개**·Chromium **110개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44689754006)
세 OS 각 **389개**(화분 생성·배수 구멍·내부 공간·제목 포함), [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44689753969)가 모두 실행 차수 1로 통과했습니다.
[승격 실행](https://github.com/uulab-official/3d-printer-agent/actions/runs/44690630533) 차수 1은 태그를 만든 직후 다시 읽은 GitHub API가 아직 새 태그를 돌려주지 않아
“Version tag differs before publication”으로 멈추고 검증된 초안을 보존했습니다(태그는 처음부터 `703e69e`를 가리켰습니다). main이 바뀌지 않은 상태에서
같은 실행을 다시 실행한 차수 2가 초안·자산·태그·게이트를 재검증하고 게시했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(330,111바이트,
`724d2a1fbc0cda28…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을
확인했습니다. 방수·식품 안전과 실물 출력은 확인하지 않았습니다.

## 2026-11-20 v0.30.0 공개 릴리스

[v0.30.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.30.0)을 2026-11-20 06:01:39 UTC에 `ebdc45e`에서 게시했습니다(PR #27, 이름 키링·키캡 시작안과 CI 다운로드 캐시).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44683833313) Python **800개**·컨트롤러 **220개**·Chromium **108개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44683833172)
세 OS 각 **373개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44683833197)가 모두 실행 차수 1로 통과했습니다. 이름 키링 시작안이 Linux 글꼴(DejaVu Sans Bold)로도
최대 치수 안에 드는 것을 CI의 실제 CAD 생성으로 확인했습니다. main CI가 브라우저·패키지 캐시(89 MB 패키지 포함)를 처음 저장했고, 이후 실행부터 재사용합니다.
공개 자산 7개를 인증 없이 내려받아 wheel(327,471바이트, `42f105acdb0e403e…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이
내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 실물 출력과 실제 스위치 맞춤은 확인하지 않았습니다.

## 2026-11-20 v0.29.1 공개 릴리스

[v0.29.1](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.29.1)을 2026-11-20 01:14:07 UTC에 `f9bacff`에서 게시했습니다(PR #26, 프린터로 보내기 화면의 실제 브라우저 테스트).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44644109003)는 Ubuntu 미러 지연으로 Chromium·한글 폰트 설치 단계에서 차수 1·2가 20분 제한에 걸려 취소됐고(한 번은
security.ubuntu.com 연결 시간 초과, 한 번은 61 MB 폰트를 초당 158 kB로 받는 중), 코드 변경 없이 차수 3에서 Python **798개**·컨트롤러 **219개**·
Chromium **108개**로 통과했습니다. [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44644108891) 세 OS 각 **373개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44644108924)는 차수 1로
통과했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(326,042바이트, `25866d08cb3b9520…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서
해시·소스 커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 새 브라우저 사례의 슬라이스·프린터 응답은 합성이며 실제 프린터는 확인하지 않았습니다.

## 2026-11-19 v0.29.0 공개 릴리스

[v0.29.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.29.0)을 2026-11-19 13:27:25 UTC에 `6164466`에서 게시했습니다(PR #25, 전송 전 기종·노즐 재질·AMS 온도 범위 확인).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44531710101) Python **798개**·컨트롤러 **219개**·Chromium **106개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44531709361)
세 OS 각 **373개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44531709367)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(326,041바이트, `562d946e7809a7bf…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 새 확인은 합성 LAN 프린터로 검증했고, 온도 읽기는 이전 로컬 Bambu Studio 02.09.01.70 슬라이스 두 개로
확인했습니다. 실제 프린터가 보고하는 제품 이름 형식과 실물 출력은 확인하지 않았습니다.

## 2026-11-19 v0.28.0 공개 릴리스

[v0.28.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.28.0)을 2026-11-19 12:42:11 UTC에 `1c15c7b`에서 게시했습니다(PR #24, 시도 사이의 슬라이서 설정 비교).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44523839462) Python **793개**·컨트롤러 **219개**·Chromium **106개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44523839402)
세 OS 각 **373개**가 실행 차수 1로 통과했습니다. [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44523839971)는 차수 1에서 Ubuntu 패키지 저장소가 503을 반환해 런타임
라이브러리 설치가 실패했고, 코드 변경 없이 다시 실행한 차수 2에서 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(324,467바이트, `2af94928d2b8bbe6…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 실제 Studio 슬라이스 비교와 실물 출력은 확인하지 않았습니다.

## 2026-11-19 v0.27.0 공개 릴리스

[v0.27.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.27.0)을 2026-11-19 08:19:19 UTC에 `8374323`에서 게시했습니다(PR #23, 수정한 모델의 출력 시도 이력).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44484865695) Python **791개**·컨트롤러 **219개**·Chromium **104개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44484865785)
세 OS 각 **373개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44484865569)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(322,919바이트, `23e1f6e64400d986…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 시도 이력은 저장된 기록을 읽기만 하며 실물 출력과는 무관하게 검증했습니다.

## 2026-11-19 v0.26.0 공개 릴리스

[v0.26.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.26.0)을 2026-11-19 04:58:33 UTC에 `21ac9e1`에서 게시했습니다(PR #22, 프린터가 보고한 완료·실패를 작업에 연결).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44460842266) Python **789개**·컨트롤러 **218개**·Chromium **104개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44460842294)
세 OS 각 **373개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44460842221)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(320,898바이트, `7f1624dc52fc27f4…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 프린터 보고 연결은 합성 LAN 프린터로만 확인했고, 실제 프린터·펌웨어와 실물 출력은 확인하지 않았습니다.

## 2026-11-18 v0.25.0 공개 릴리스

[v0.25.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.25.0)을 2026-11-18 00:07:15 UTC에 `bf7c186`에서 게시했습니다(PR #21, 체리 MX 호환 키캡 템플릿).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44202886373) Python **784개**·컨트롤러 **217개**·Chromium **102개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44202886379)
세 OS 각 **372개**(키캡 생성·형상 점검·스템 위치와 제목 포함), [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44202886330)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(317,618바이트, `30e4585867878fc5…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 실물 출력, 스위치 맞춤, 실제 프린터는 확인하지 않았습니다.

## 2026-11-17 v0.24.0 공개 릴리스

[v0.24.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.24.0)을 2026-11-17 08:13:15 UTC에 `c800064`에서 게시했습니다(PR #20, 캘리퍼 실측 기록).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44043739144) Python **772개**·컨트롤러 **216개**·Chromium **100개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44043739272)
세 OS 각 **355개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44043739125)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(311,861바이트, `a45aa89b004ba0a9…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 실제 프린터와 실물 출력은 확인하지 않았습니다.

## 2026-11-17 v0.23.0 공개 릴리스

[v0.23.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.23.0)을 2026-11-17 07:32:38 UTC에 `95cfcf0`에서 게시했습니다(PR #17·#18·#19·#2).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44038597238) Python **769개**·컨트롤러 **216개**·Chromium **98개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44038597293)
세 OS 각 **354개**(벽걸이 후크 13개 검사 포함, `wall_hook_prints_without_overhang` 통과), [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44038597309)가
모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아 wheel(308,072바이트, `9b3cac3ff54777b5…`)이 `SHA256SUMS`·영수증과 같고,
근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며 보고서가 모두 통과 상태임을 확인했습니다. 실제 프린터와 실물 출력은 확인하지 않았습니다.

## 2026-11-17 v0.20.0 공개 릴리스

[v0.20.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.20.0)을 2026-11-17 06:35:19 UTC에 `0e3645b`에서 게시했습니다.
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44031399678) Python **762개**·컨트롤러 **214개**·Chromium **94개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44031399682)
세 OS 각 **337개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44031399774)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(304,612바이트, `0f5342fde630425c…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 출시 전 로컬에서 “헤드폰 걸이 만들어줘 검정색”으로 만든 후크(30 × 50 × 60 mm)가 형상 점검을
통과했고(오버행 없음), 앱 화면에서 등판의 나사 구멍 두 개·걸이·끝 턱을 확인했습니다. 하중과 실물 출력은 확인하지 않았습니다.

## 2026-11-17 v0.19.0 공개 릴리스

[v0.19.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.19.0)을 2026-11-17 06:03:05 UTC에 `554e120`에서 게시했습니다(PR #13·#14·#15 병합).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44027511632) Python **754개**·컨트롤러 **214개**·Chromium **92개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44027511573)
세 OS 각 **337개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44027511657)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(302,880바이트, `42bf000649ff12bb…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다.

출시 전 로컬 확인(이 Mac, 합성 프린터): 보내기 → 진행률 0%→60%→완료 보고 후 갱신 종료, 일시정지 → 재개 → 정지(확인) 순서의 명령과
작업 기록(`started, pause:applied, resume:applied, stop:applied`), 프린터 기억 후 새로고침에서 IP·시리얼 복원(액세스 코드 없음)을 확인했습니다.
독립 검토로 찾은 6건(잦은 전체 상태 요청, 일시정지 뒤 정지 지연, 대기 상태에서 끝나지 않는 갱신, 보관 메모의 원인 누락, 수정 제안의 LLM 전달,
프린터가 정한 저장 이름)을 고친 뒤 게시했습니다. 실제 프린터와 실물 출력은 확인하지 않았습니다.

## 2026-11-17 v0.16.0 공개 릴리스

[v0.16.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.16.0)을 2026-11-17 04:47:16 UTC에 `c45a33e`에서 게시했습니다.
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44018819257) Python **743개**·컨트롤러 **210개**·Chromium **88개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44018819259)
세 OS 각 **336개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44018819228)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(292,769바이트, `cdef32c3860b2a00…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 세 OS 보고서에 색상 3MF 두 부품 검사와 보내기 거절 경계 검사가 통과로 들어 있습니다.

구매처 안내 자료는 2026-11-17에 판매처 사이트, Naver 스토어 디렉터리, Naver 쇼핑의 현재 상품으로 운영 여부를 확인했습니다.
Naver 스마트스토어 페이지는 자동 접속이 막혀 검색 결과로 확인했습니다. 가격·재고는 저장하지 않습니다.

## 2026-11-17 v0.15.0 공개 릴리스

[v0.15.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.15.0)을 2026-11-17 03:33:51 UTC에 `35416f7`에서 게시했습니다(PR #8·#9·#10 병합).
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/44010260872) Python **738개**·컨트롤러 **209개**·Chromium **86개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/44010260911)
세 OS 각 **327개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/44010260897)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(284,700바이트, `919ef2f3edd5178b…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. wheel에 `printer_send.py`가 들어 있고 `result.json`은 없습니다.

로컬 확인(이 Mac, 출시 전): 실제 Studio 02.09.01.70으로 앱이 만든 두 색 키링 색상 3MF를 두 필라멘트로 슬라이싱해 레이어 1~10은
필라멘트 1, 11~20은 필라멘트 2를 쓰는 것을 확인했고, 실제 Studio로 슬라이싱한 키링을 브라우저에서 합성 프린터로 보내 `started`까지
확인했습니다. 실제 프린터 전송과 실물 출력은 확인하지 않았습니다.

앱 안 여러 필라멘트 슬라이싱은 시험 결과 보류했습니다([COLORS.md](COLORS.md)): 일부 필라멘트 배열이 1개뿐인 프로젝트에서 Studio가
성공을 보고하면서 글자 부품을 빼고 출력했고, 공식 전체 프리셋은 필라멘트별 배열을 압출 변형별로 펼쳐 저장합니다.

## 2026-11-17 Studio 확인이 남기던 result.json

macOS Studio CLI는 `--help`만 실행해도 실행 위치에 `result.json`을 씁니다(빈 폴더에서 재현). 앱의 슬라이서 확인이 실행 위치를 지정하지
않아, 앱을 시작한 폴더(위 검증에서는 저장소 루트)에 이 파일이 남았고 v0.12.1 병합 커밋에 함께 들어갔습니다. 배포 wheel은 `print_agent`
패키지만 담으므로 영향이 없습니다. 이제 확인은 임시 폴더에서 실행하고 끝나면 지웁니다. 빈 폴더에서 `doctor --probe-slicer`를 실행한 뒤
폴더가 비어 있음을 확인했고, 실행 위치를 확인하는 회귀 테스트를 추가했습니다.
## 2026-11-17 v0.12.1 공개 릴리스

[v0.12.1](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.12.1)을 2026-11-17 01:23:23 UTC에 `1ea9a0c`에서 게시했습니다.
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/43994307197) Python **703개**·컨트롤러 **207개**·Chromium **84개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/43994307046)
세 OS 각 **326개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/43994306976)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(262,422바이트, `cc87d1c849e0a70a…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다. 세 OS의 이름 키링 크기는 v0.12.0과 같습니다. wheel 안에 `result.json`은 없습니다.

## 2026-11-17 macOS 실제 Bambu Studio 슬라이싱 (로컬)

공개된 v0.12.0 wheel을 새 가상환경에 설치해 사용자처럼 실행했습니다(macOS 27, arm64, Python 3.11, 설치된 Bambu Studio 02.09.01.70).
`printer-agent doctor --probe-slicer`는 버전과 필요한 CLI 기능을 확인했습니다.

**발견한 결함:** Studio 프로젝트 경로의 슬라이싱 명령에 출력 폴더(`--outputdir`)가 없었습니다. macOS의 Studio CLI는 이때 결과 3MF를
작업 폴더가 아니라 앱 번들 안(`BambuStudio.app/Contents/Resources`)에 써서, 앱은 “출력 3MF를 확인하지 못했습니다”로 실패했습니다.
Linux는 작업 폴더가 곧 실행 위치라 드러나지 않았습니다. 시험 중 앱 번들에 생긴 파일 하나는 삭제했습니다. 이제 명령에 항상 작업 폴더를
지정하고, CLI 도움말에 이 기능이 없으면 실행하지 않습니다.

**설치된 Studio로 본 native 검증:** `scripts/qualify_bambu.py --studio-executable /Applications/BambuStudio.app/Contents/MacOS/BambuStudio`
(커밋 `894c041`)에서 기본 예제 슬라이싱(분리된 `--datadir`), 합성 설정의 STL·3MF 어댑터, Studio 프로젝트 경로, 여섯 항목을 바꾼 프로젝트 경로의
네 사례가 모두 통과했습니다. 수정 전에는 세 번째 사례가 위 결함으로 실패했습니다. 실행 후 앱 번들에 새로 쓰인 파일은 없었습니다.
제조사 프리셋과 실물 출력은 검증하지 않았습니다.

**실제 앱 흐름:** 수정한 소스로 띄운 앱에서 브라우저로 “"지우" 이름 키링 만들어줘” → CAD 생성(38.49 × 16.85 × 4 mm, 형상 점검 통과) →
위 검증이 만든 합성 Studio 프로젝트 가져오기 → 크기 확인 후 3MF 준비 → “이 프로젝트로 슬라이싱”을 실행했고, 실제 Studio가 1.4초 만에
`sliced` 상태로 끝나 모든 점검이 통과했습니다. 진행 단계는 “출력 준비 · 슬라이스 파일 있음”으로 바뀌고 슬라이스 3MF 내려받기 링크가 생겼습니다.
프린터 전송과 실물 출력은 하지 않았습니다.

**함께 고친 화면 문제:** 템플릿 카드에서 이름 키링 크기가 “undefined × undefined × undefined mm”로 보였고, 요청 해석의 기본값 안내가
키링에 “벽 두께·바닥 두께”라고 표시했습니다(패널 이름은 테두리 여백·받침 두께).

자동 검사: Python **703개**, UI 상태 **207개**, Chromium **84개** 통과.

## 2026-11-16 v0.12.0 공개 릴리스

[v0.12.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.12.0)을 2026-11-16 23:57:38 UTC에 `b96e657`에서 게시했습니다.
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/43982877129) Python **702개**·컨트롤러 **206개**·Chromium **84개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/43982877138)
세 OS 각 **326개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/43982877304)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(262,041바이트, `03090a4137df859f…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON의 보고서 해시·소스 커밋이 내려받은 보고서·tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다.

설치 검증의 “MINSU” 이름 키링 실측 크기(형상 점검·STEP·3MF 검사 포함 통과):

| 운영체제 | 글꼴 | 크기 (mm) |
|---|---|---|
| macOS 15 | Arial Bold | 52.86 × 14.89 × 4.0 |
| Windows 2025 | arialbd.ttf | 52.86 × 14.89 × 4.0 |
| Ubuntu 24.04 | DejaVu Sans Bold | 58.63 × 15.08 × 4.0 |

PR 단계 첫 CI에서 Linux 6 mm 글자 키링의 미리보기 메시가 닫히지 않아 실패했습니다. macOS에서 설치된 글꼴 45개로 재현해 필기체
2개의 글자 윤곽이 서로 겹쳐 유효하지 않은 형상이 됨을 확인했고, 운영체제별 검증된 굵은 글꼴로 고정하고 유효하지 않은 글자 형상은
이유를 밝혀 거부하도록 고쳤습니다. 실물 출력과 고리 강도는 검증하지 않았습니다.

## 2026-11-16 v0.11.0 공개 릴리스

[v0.11.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.11.0)을 2026-11-16 13:46:36 UTC에 `1882063`에서 게시했습니다.
[앱 CI](https://github.com/uulab-official/3d-printer-agent/actions/runs/43877881237) Python **694개**·컨트롤러 **205개**·Chromium **82개**, [설치 패키지](https://github.com/uulab-official/3d-printer-agent/actions/runs/43877881160)
세 OS 각 **309개**, [Native](https://github.com/uulab-official/3d-printer-agent/actions/runs/43877881380)가 모두 실행 차수 1로 통과했습니다. 공개 자산 7개를 인증 없이 내려받아
wheel(257,616바이트, `c7f20f810b512f16…`)이 `SHA256SUMS`·영수증과 같고, 근거 JSON·영수증·세 보고서의 소스 커밋이 tag와 같으며
보고서가 모두 통과 상태임을 확인했습니다.

### 반복된 CI 실패의 원인과 수정

재시작 복구 브라우저 사례가 PR #4와 PR #5의 데스크톱 실행에서 각각 한 번씩 “다시 연결” 버튼이 비활성화된 채 시간 초과로
실패했습니다. 실패 산출물(브라우저 trace·서버 로그)을 확인하니, 명시적 재연결 후 `bootstrap()`이 저장 작업 목록
(`/api/profile-workspaces`)과 Studio 보관함 목록을 모두 불러올 때까지 연결 확인 상태를 유지했고, 이어진 서버 재시작으로 그 목록
요청이 응답 없이 끊기면서(`-1`) 버튼이 “연결 확인 중”에 머물렀습니다. 연결은 `/api/bootstrap` 성공으로 이미 확인되므로 그 직후
대기 상태를 풀고 목록은 뒤이어 불러오도록 고쳤습니다. 목록 요청이 끝나지 않는 상황을 재현한 컨트롤러 검사가 수정 전에는 실패하고
수정 후 통과하며, 해당 브라우저 사례는 로컬 데스크톱 10회 반복과 PR·main CI에서 통과했습니다.

### 치수 편집 패널과 설정 복사·붙여넣기

앱 브라우저에서 크기·두께·모양 그룹, 항목 설명, −/+(가로 120 → 122)와 슬라이더(세로 150) 동기화를 확인했습니다. 이 창에서는
브라우저가 클립보드 쓰기를 막아 선택된 텍스트로 보여 주는 대체 경로가 동작했습니다. 붙여넣기로 휴대폰 거치대(가로 80, 각도 70°)가
적용되고, 범위 밖 값·JSON이 아닌 텍스트·다른 템플릿 항목은 한국어 오류로 거절됐습니다. 첫 구현에서 그룹이 좁은 열 밖으로 넘치고
숫자 칸이 보이지 않던 문제와, 제목 옆 버튼이 제목을 밀어내던 문제를 고쳤습니다.

## 2026-11-16 v0.10.0·v0.9.0 공개 릴리스

| 릴리스 | 게시 (UTC) | 소스·tag | 앱 CI | 설치 패키지 | Native |
|---|---|---|---|---|---|
| [v0.10.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.10.0) | 2026-11-16 13:01:27 | `a74a477` | [Python 694·컨트롤러 203·Chromium 80](https://github.com/uulab-official/3d-printer-agent/actions/runs/43870761890) | [세 OS 각 309개](https://github.com/uulab-official/3d-printer-agent/actions/runs/43870762021) | [통과](https://github.com/uulab-official/3d-printer-agent/actions/runs/43870761873) |
| [v0.9.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.9.0) | 2026-11-16 06:10:06 | `b48e540` | [Python 666·컨트롤러 195·Chromium 58](https://github.com/uulab-official/3d-printer-agent/actions/runs/43814155368) | [세 OS 각 290개](https://github.com/uulab-official/3d-printer-agent/actions/runs/43814155417) | [통과](https://github.com/uulab-official/3d-printer-agent/actions/runs/43814155586) |

두 릴리스의 공개 자산 7개씩을 인증 없이 내려받아 확인했습니다: wheel 바이트 수와 SHA-256이 `SHA256SUMS`·영수증과 같고
(v0.10.0 `cd7404ad820aca59…`, v0.9.0 `ae880f8b6d6840cf…`), 영수증·릴리스 근거·세 운영체제 보고서의 소스 커밋이 tag 커밋과 같으며, 보고서는 모두
통과 상태입니다. v0.9.0은 PR #3 병합 직후 자동 승격으로 게시됐는데 당시 이 기록을 남기지 못해 이번에 함께 대조했습니다.
PR #4의 앱 CI에서 재시작 복구 브라우저 사례 1건이 데스크톱에서 한 번 시간 초과로 실패했고, 재실행과 로컬 5회 반복에서 통과했습니다.
main에서는 실행 차수 1로 통과했습니다. 실제 프린터 연결과 실물 출력은 여전히 별도 검증 대상입니다.

## 2026-11-16 v0.9 읽기 전용 프린터 상태 (미출시, 로컬 검증)

아래는 [PR #3](https://github.com/uulab-official/3d-printer-agent/pull/3) 브랜치를 이 저장소 개발자의 macOS 로컬에서
확인한 결과입니다. 공개 릴리스·main CI 증거가 아니며, **실제 Bambu 프린터는 연결하지 않았습니다.**

| 로컬 검사 | 관측 결과 |
|---|---|
| Python 단위·API 테스트 (Python 3.11 가상환경, 실제 경로 TMPDIR) | **666개** 통과 |
| UI 상태 검사 (`node tests/test_ui_state.cjs`) | **195개** 통과 |
| 실제 Chromium (`npx playwright test`) | 데스크톱·모바일 **58개** 통과 (새 프린터 사례 4개 포함) |
| PR #3 설치 패키지 CI | Ubuntu 24.04·macOS 15·Windows 2025 설치 검사 통과 (새 프린터 검사 2개 포함) |

### 합성 프린터로 확인한 실제 화면 흐름

`scripts/fake_bambu_printer.py`(테스트 전용 인증서를 쓰는 **합성** 프린터)와 실제 앱 서버를
실행하고 앱 브라우저에서 직접 조작했습니다.

1. **4초 동안 찾기**: 합성 프린터의 SSDP 알림이 실제 서버의 수신 소켓으로 들어와 `P1S (C12) · 127.0.0.1 ·
   01S00SYNTH000001`로 표시되고, 선택 시 IP·시리얼이 채워졌습니다.
2. 틀린 코드: `access_rejected`로 표시되고 출력 값은 표시하지 않았습니다.
3. 맞는 코드: 출력 중, 진행률·남은 시간·레이어·노즐/베드 온도, HMS `0700_8000_0002_0001`, AMS 재료 2개가
   표시되고 인증서가 고정됐습니다.
4. 합성 프린터를 다른 인증서로 재시작한 뒤 다시 읽기: `certificate_changed`로 중단됐고, 합성 프린터 로그에
   CONNECT가 **기록되지 않아** 액세스 코드가 전송되지 않았음을 확인했습니다.
5. 서버 로그에 입력한 두 액세스 코드 문자열이 **0회** 나타났습니다.

이 흐름 검사에서 찾은 문제를 같은 PR에서 고쳤습니다. 인증서가 바뀐 경우 “처음 확인한 인증서”로 잘못
표시되던 문구, 입력 변경 시 결과가 사라지며 화면이 밀리던 문제(이제 흐리게 표시하고 이전 대상 결과임을
알림), 노즐 종류의 영문 원값 표시, 진행 막대·재료 색상 표시가 없던 점입니다.

이 네트워크에서 실제 찾기 결과는 **0대**였습니다. 실제 기종·펌웨어별 필드 구성과 연결은 장비를 연결해
따로 기록하기 전까지 미검증입니다.

## 2026-11-15 v0.8 출력 크기 검토와 공개 릴리스

**[v0.8.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.8.0)**을
2026-11-15 **13:50:01 UTC**에 공개했습니다. 릴리스와 tag는
[`ac35c089ee441190b381f7531e60c7d921616352`](https://github.com/uulab-official/3d-printer-agent/commit/ac35c089ee441190b381f7531e60c7d921616352)를 가리킵니다.
[PR #1](https://github.com/uulab-official/3d-printer-agent/pull/1)의 검토·검증을 마친 뒤 main에 병합했고,
main의 세 검증도 같은 소스에서 모두 실행 차수 1로 통과했습니다.
[승격 실행 43721011244](https://github.com/uulab-official/3d-printer-agent/actions/runs/43721011244)은
설치 검사에 사용한 wheel을 재빌드 없이 게시했습니다. 이후 문서 갱신은 앱 파일과
릴리스 tag·파일을 변경하지 않습니다.

| 실제 main 검증 | 관측 결과 |
|---|---|
| [앱 CI 43720570098](https://github.com/uulab-official/3d-printer-agent/actions/runs/43720570098) | Python **646개**, UI 상태 검사 **191개**, 실제 Chromium **54개** 통과 |
| 브라우저 세부 결과 | 데스크톱·모바일 화면 크기 각각 **27개**; 각 1회 실행, 재시도·건너뜀·flaky·예상 밖 결과·오류 **0개** |
| [설치 CI 43720570141](https://github.com/uulab-official/3d-printer-agent/actions/runs/43720570141) | 공통 wheel의 Ubuntu 24.04·macOS 15·Windows 2025 실제 설치, 각각 **287 / 287개** 통과 |
| [Native CI 43720570129](https://github.com/uulab-official/3d-printer-agent/actions/runs/43720570129) | Linux Studio **02.09.01.70**, 기존 네 합성 슬라이싱 경로 성공 |
| 공개 릴리스 | `446094387`, `draft: false`, `prerelease: false`; 정확한 소스 tag와 자산 **7개** |

### 준비 전에 확인하는 실제 CAD와 기록된 크기

실제 생성한 3MF의 정점을 읽어 CAD 외곽 상자를 구하고 선택한 설정의 출력 영역·높이와
비교합니다. 축에 평행한 직사각형, 이동된 원점과 지원하는 직사각형 제외 영역에서
0°·90° 배치를 검사합니다. 높이 초과 또는 해석·배치 미확인 결과는 준비 파일을 만들거나
native를 실행하기 전에 중단합니다. 다른 각도의 배치까지 불가능하다고 표시하지 않습니다.

Studio 프로젝트 경로와 앱의 수동 전체 설정 JSON 경로에 같은 검사를 적용했습니다.
검사 기록은 실제 모델·설정 해시와 연결되고 실행 전에 다시 계산합니다. 모델을 자동으로
줄이거나 회전·이동하지 않습니다. 자세한 계약은 [출력 크기 확인 안내](PRINT_VOLUME.md)에 있습니다.

새 브라우저 네 사례는 두 흐름을 데스크톱과 모바일에서 각각 실행합니다. **120 × 80 × 35 mm**
CAD가 **10 × 10 × 5 mm** 설정에서 차단되고, **160 × 100 × 60 mm** 설정을 선택하면
새 비교와 준비 파일이 생성됩니다. 다시 작은 설정을 선택하거나 CAD 치수를 바꾸면
현재 비교·준비 다운로드가 해제됩니다. 원본 CAD는 보존됩니다. API·CAD 결과는 실제
앱을 사용하며 테스트용 설정만 합성 fixture입니다.

또 다른 흐름은 보이는 알림이 실제 다운로드 링크를 덮는 위치에서 데스크톱 마우스 클릭과
모바일 터치를 수행합니다. 비대화형 알림의 포인터 가로채기를 제거한 동작을 확인했습니다.
현재 및 과거 크기 표의 **12 mm / 11.999 mm** 같은 값은 별도 정밀도로 표시하며,
기존 다른 숫자 표시 방식은 유지합니다.

[브라우저 산출물 14163933302](https://github.com/uulab-official/3d-printer-agent/actions/runs/43720570098/artifacts/14163933302)의
ZIP은 **24,428,378바이트**, SHA-256은
`7b01ab634fbeb0091f9493360e972101605092fd7ff7ee4107256bcf86ab4a4c`입니다.
내려받은 ZIP의 해시·무결성, 결과 JSON과 새 사례를 확인했고, 새 크기 비교의 데스크톱·모바일
부분 화면 두 장을 직접 확인했습니다. 표·설명·버튼이 잘리거나 가려지지 않았습니다.
이는 Chromium 모바일 화면 크기 에뮬레이션이며 실물 휴대폰 검사는 아닙니다.

### 기존 기록과 설치 수명 주기

v0.7의 원본 검사 기록은 바꾸지 않고 응답용 복사본에만 출력 크기를 덧붙입니다.
기존 형식의 원본·설정 변경 기록을 다시 열고 원본을 내려받아 현재 CAD를 새로 준비하는
회귀 검사를 추가했습니다. 저장한 원본 영수증과 변경 기록 바이트도 그대로인지 확인합니다.
기존 준비 파일의 다운로드는 유지하며 실행할 때에는 새 규칙으로 다시 준비해야 합니다.

각 운영체제에서 작은 높이 설정의 준비 차단, 모델·설정과 비교 기록의 연결, 실제 서버
재시작과 **47개 파일**의 전체 백업·새 위치 복원 후 검사 기록의 보존을 확인했습니다.
기존 CAD 생성·수정·이력·설정 보관함과 복원 후 새 준비 검사도 포함됩니다.
새 검사에 사용한 원본 하나가 추가된 뒤에도 기존 보관함 항목이 그대로 남는지 검사합니다.

개발 중 설치 검증 스크립트가 추가된 원본을 이전 두 항목 목록과 비교하는 문제를 발견했습니다.
추가 항목과 기존 항목의 보존을 먼저 확인하고 이후 재시작·복원의 기준 목록을 갱신했습니다.
수정 전 로컬 설치 검사는 이 비교에서 실패했고, 수정 후 **287 / 287개**가 통과했습니다.
최종 공개 판단은 위의 새 main 실행 결과를 사용했습니다.

### 배포 파일과 native 범위

공개 wheel은 `3d_printer_agent_local-0.8.0-py3-none-any.whl`, **220,100바이트**이며
SHA-256은 `c53ba02c0df733d3f73ccbb386c3d344c2610f8d96cd8ecce931325f3b155882`입니다.
세 운영체제는 같은 wheel과 같은 영수증을 사용했습니다. 실제 wheel 안의 앱 파일
**28개**가 검토한 소스와 바이트 단위로 일치합니다.

공개한 자산 **7개를 인증 없이 다시 내려받아** 대조했습니다. wheel·체크섬·영수증·세 운영체제
보고서의 여섯 파일은 설치 검증의 원본과 바이트 단위로 일치합니다. `release-evidence.json`은
위의 정확한 소스·세 workflow ID·실행 차수·성공 상태와 28개 앱 파일·각 287개 검사 결과를
기록합니다. 이 파일의 SHA-256은
`7cfb865853a0d5197685a8f6a2ba618db4474e0f15d2af66d62c4eec9d6fcd4e`입니다.
공개 tag도 위 소스 커밋을 정확히 가리키는 것을 독립 확인했습니다.

Native의 STL·3MF·원본 Studio 프로젝트·여섯 항목 편집 프로젝트가 모두 `sliced`로
완료됐습니다. 프로젝트 검사 **19 / 19개**, 편집 프로젝트 검사 **26 / 26개**가 통과했고,
두 경로의 전체 설정 비교는 각각 **610개 보존·기존에 검증한 정규화 3개**를 기록했습니다.
두 프로젝트의 비교 기록은 **80 × 18 × 12 mm** CAD와 **256 × 256 × 256 mm** 기록 영역을
보여 주며 모델·설정 해시가 영수증과 일치하고 `placement_applied`는 `false`입니다.
[Native 산출물 14164082485](https://github.com/uulab-official/3d-printer-agent/actions/runs/43720570129/artifacts/14164082485)의
SHA-256 `60c065a32f5acbf6c73020e2dec537f8ced94a492b674ff8700b7bea93bfe4e4`도 내려받은 ZIP과 대조했습니다.

이 검사는 제한된 외곽 상자와 기록된 설정의 비교입니다. 실제 장착 장비, 브림·서포트·퍼지
구조물·이동 공간, 임의 각도 배치와 실물 출력은 별도 검증 범위입니다. 실제 LLM 제공자,
임의 형상 CAD, 외부 모델 검색·쇼핑 수집과 다중 사용자 호스팅도 이번 릴리스 검증에 포함되지 않습니다.
Actions의 단기 보관 산출물과 공개 릴리스 자산은 보존 기간이 다릅니다.

## 2026-11-15 v0.7 현재 제작안 수정과 공개 릴리스

**[v0.7.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.7.0)**을
2026-11-15 08:49:17 UTC에 공개했습니다. 릴리스와 tag의 소스는
[`62317af8c71c95956db5194bf65934d8dea96c73`](https://github.com/uulab-official/3d-printer-agent/commit/62317af8c71c95956db5194bf65934d8dea96c73)입니다.
[승격 실행 43696240528](https://github.com/uulab-official/3d-printer-agent/actions/runs/43696240528)은
같은 main push의 세 검증이 성공한 뒤 설치 검사에 사용한 wheel을 재빌드 없이 게시했습니다.
이후 문서 갱신은 릴리스 tag와 앱 파일을 바꾸지 않습니다.

| 실제 CI | 관측 결과 |
|---|---|
| [일반 CI 43695898464](https://github.com/uulab-official/3d-printer-agent/actions/runs/43695898464) | Python 609개, JavaScript 컨트롤러 183개, 실제 Chromium 50개 통과 |
| 실제 브라우저 세부 결과 | 데스크톱 25개·모바일 화면 크기 25개; 실패·flaky·건너뜀·재시도 0개 |
| [설치 패키지 CI 43695898395](https://github.com/uulab-official/3d-printer-agent/actions/runs/43695898395) | 같은 wheel의 Ubuntu 24.04·macOS 15·Windows 2025 실제 설치, 각각 274 / 274개 통과 |
| [Native Bambu CI 43695898460](https://github.com/uulab-official/3d-printer-agent/actions/runs/43695898460) | 실제 Linux Studio `02.09.01.70`, 기존 네 합성 슬라이싱 경로 성공; 진단은 아래에 별도 기록 |
| 소스·패키지 기본 검사 | wheel 빌드·설치·소스 폴더 밖 실행·UI 자산·JavaScript 문법 통과 |
| 공개 릴리스 | `445921678`, `draft: false`, `prerelease: false`; 정확한 소스 tag와 자산 7개 |

최종 소스의 세 workflow는 모두 실행 차수 1에서 통과했습니다. 로컬 전체 Python 609개와
컨트롤러 183개도 통과했습니다. 로컬 개발 wheel의 274개 검사는 개발 중 확인이며,
공개 wheel과 세 운영체제의 근거는 위 최종 소스의 별도 CI입니다. 실제 브라우저와
native는 GitHub CI에서 실행했고 로컬 실행 제약을 재시도하거나 우회하지 않았습니다.

### 기존 치수와 시작안을 유지하는 수정 흐름

기존 23개 시나리오에 두 시나리오를 더해 두 화면 크기에서 실행했습니다.
첫 흐름은 세 칸 책상 정리함 시작안 선택 → 실제 CAD 생성 → 출력 메모 작성 →
“높이를 5mm 늘려줘” 검토 → 취소해 기존 값 유지 → 다시 검토하고 키보드로 적용 →
새 CAD 생성·다운로드 → 수동 편집으로 선택 해제 → 이력에서 기록 다시 열기입니다.
기존 **150 × 90 × 30 mm**에서 **150 × 90 × 35 mm**로 높이만 바뀝니다.
나머지 치수와 원본 시작안의 식별 정보는 유지합니다.

다운로드한 부모·자식 3MF와 원래 manifest의 실제 바이트에서 모델·manifest 해시,
전체 치수·변경값·검토 기록의 해시와 시작안 참조를 다시 계산했습니다.
기준 모델이 연결된 수정안에는 생성 직전 다시 확인할 원래 작업과 파일 해시가 들어갑니다.
자식 모델의 기록과 manifest가 검토한 변경안에 일치하고 실제 메시도 수정한 치수와 같습니다.
새 작업의 출력 결과와 메모는 비어 있으며, 이전 메모는 원래 작업의 식별 정보와 함께 남습니다.
이력에서 다시 열어도 과거 기록을 새로 적용할 수정안으로 취급하지 않습니다.

두 번째 흐름은 기존 CAD와 미저장 메모를 둔 상태에서 **140 × 85 × 32 mm** 새 제작안을
요청하고, 완료된 뒤 교체 확인을 취소·적용하는 과정입니다. 같은 치수로 다시 생성할 때에도
각 메모는 원래 작업에 연결해 보관합니다. 정확한 공백과 줄바꿈을 포함한 메모 보존,
취소·키보드 적용·수동 변경·이력 열기의 클릭 시점은 통과한 CI assertion으로 확인합니다.
저장된 JSON·메시와 스크린샷만으로 전체 입력 시점을 독립 재실행했다고 주장하지 않습니다.

새 브라우저 산출물 재검사는 **374개**를 통과했습니다.
외부 ZIP의 크기·해시·650개 항목과 정확한 추출 바이트, 완료된 main push
실행 정보, 소스의 25개 시나리오와 50개 단일 성공 결과를 대조했습니다.
기존 306개 산출물 대조 항목을 유지하고 새 수정·교체 흐름을 추가했습니다.
새 컴포넌트 스크린샷 **6개**를 직접 확인했습니다. 데스크톱·모바일 크기 각각에서
높이 **30 → 35 mm** 검토, **150 × 90 × 35 mm** 이력 카드의 기록·열기 버튼,
서로 다른 원래 작업에 연결된 미저장 메모 두 개가 보입니다. 모바일에서는 메모와 긴 저장
경로가 줄바꿈됩니다. 모바일 수정 검토 캡처는 하단 임시 알림이 적용 버튼 일부를 덮고 있어
버튼 전체가 드러난 상태의 근거로 사용하지 않습니다. 적용·이력 열기 동작은 통과한 CI
assertion과 별도로 구분합니다.

캡처 동안만 기존 HTML `hidden` 속성으로 상단 메뉴·본문 건너뛰기 링크를 숨겼다가 복원합니다.
CSP를 완화하거나 inline style을 추가하지 않습니다. 컴포넌트 캡처 여섯 개의 확인이며,
상단 메뉴를 포함한 전체 페이지·수치로 측정한 대비·실물 휴대전화 검증은 아닙니다.
새 PNG 12개의 파일 무결성 검사와, 그중 여섯 개를 직접 본 범위도 구분합니다.

출력 메모의 임시 보관은 현재 브라우저 화면의 메모리입니다. 브라우저 종료·새로고침 전에
원래 작업에 저장하거나 복사해야 하며, 전체 백업에 미저장 메모가 포함된다는 뜻은 아닙니다.
수정 기록은 가장 최근에 적용한 변경안이며 전체 대화 이력이 아닙니다.
[현재 제작안 수정 안내](MODEL_EDITS.md)에 사용 순서와 지원 범위를 기록했습니다.
이 브라우저 경로는 native Studio나 실물 출력을 실행하지 않습니다.

### 같은 wheel의 설치·재시작·백업·복원

배포 wheel은 **212,606바이트**, SHA-256은
`7f8d2a351259d921a7e11dde5ae73332b63f11ef87b487886284e0e9ed030724`입니다.
Ubuntu x86_64, macOS arm64, Windows AMD64가 같은 파일로 각각 274개 검사를 통과했습니다.
앱 파일 **27개**가 커밋된 바이트와 일치하고, wheel RECORD와 실제 파일 크기·해시도 같습니다.
독립 설치 산출물 재검사는 **596개**를 통과했습니다.

각 운영체제에서 실제 **92 × 60 × 18 mm** 트레이의 높이를 **23 mm**로 바꾸고,
부모 파일·수정 기록·원본 시작안·manifest·모델별 ZIP·재생산 소스를 대조했습니다.
자식 3MF의 모든 정점 **48개**, 삼각형 **28개**, 전체 치수와 위상은 저장된 생성 결과와 같습니다.
실제 서버 재시작, **45개 파일**의 전체 백업·새 위치 복원 뒤에도 같은 기록을 다시 엽니다.
복원된 자식 CAD에 저장한 Studio 변경 설정을 새로 준비하고, 그 자식을 다음 수정의
기준 모델로 다시 검증합니다. 준비한 현재 CAD와 설정·변경 기록·영수증의 연결도 확인했습니다.

기존 Studio 보관함의 세 이름, 저장 버전 1 / 2 / 1, 미완성 문자열 `" 1. "`과 33개의 `x`,
원본·변경 기록과 다시 열기 응답을 원본·백업·복원 SQLite에서 독립 대조했습니다.
백업 manifest의 모든 파일 크기·해시·바이트가 원본과 복원 전 목록에 일치합니다.
운영체제 사이에서는 ID·원본 줄바꿈 등이 달라 프로젝트 전체 바이트의 일치를 주장하지 않습니다.

설치 경로의 실제 실행·STEP solid 재읽기·거절 응답과 동시성 동작 중 보관되지 않은 본문은
CI 스크립트·보고서·HTTP 로그의 근거입니다. 저장된 바이트·JSON·SQLite·3MF XML의 독립 대조와
새 런타임 실행을 구분합니다. 이 산출물 재검사는 앱·CAD 엔진·브라우저·native를 실행하지 않습니다.

### 브라우저에서 발견해 수정한 수치 정규화 문제

첫 구현 [`f91aab4`](https://github.com/uulab-official/3d-printer-agent/commit/f91aab459a80e7bc22129d977d8c425fa651c5db)의
[CI 43694011874](https://github.com/uulab-official/3d-printer-agent/actions/runs/43694011874)은
기존 흐름 등을 포함한 48개가 통과했지만 새 수정 흐름 두 개에서 실패했습니다.
Python의 길이 변경값 `5.0`이 브라우저 JSON을 거쳐 `5`가 되면서 검토 해시가 바뀌었습니다.
이전 설치·native 성공을 조합해 릴리스하지 않았습니다.

모든 길이 값은 해시 계산 전에 같은 부동소수 표현으로, 음수 0은 양수 0으로 정규화합니다.
개수는 엄격한 정수로 유지하며 원래 숫자·형상 검사와 저장 기록의 정확한 재계산 검증을
완화하지 않습니다. 실제 Node JSON 직렬화와 음수 0 부모를 포함한 CAD API 회귀를 추가해
실패를 재현한 뒤 수정했습니다. 이후 브라우저에서는 수치·기록 일치와 다운로드 형상 검사가 통과했습니다.
개발용 전체 Python 테스트는 Node.js 22 이상이 필요하며 앱 실행에는 Node가 필요하지 않습니다.

### 이력 목록의 수정 기록 전달 보완

두 번째 소스 [`0975fa4`](https://github.com/uulab-official/3d-printer-agent/commit/0975fa4520b6511ec0fdbf7b6237b144999e8f9e)의
[CI 43694957950](https://github.com/uulab-official/3d-printer-agent/actions/runs/43694957950)에서도
48개가 통과하고 두 수정 흐름은 이후 이력 표시 단계에서 실패했습니다. 원래 작업·manifest에는
수정 기록이 있지만 SQLite의 목록 요약에는 없어 화면에 전달되지 않았습니다.
실제 trace의 목록 응답과 저장된 화면 상태에서 같은 누락을 확인했습니다.

목록은 현재 페이지에 표시할 작업만 같은 저장소 잠금 아래에서 읽고, 검증한 수정 기록만
덧붙입니다. 기존 여섯 요약 필드·정렬·커서는 유지하며, 손상·누락된 작업은 고정된 읽기 오류로
표시합니다. DB 변경·전체 이력 스캔·부모 재귀 조회·모델 파일 재읽기는 하지 않습니다.
페이지마다 추가 파일 읽기가 생기며 대규모 이력의 지연 시간을 인증한 것은 아닙니다.

실제 저장/API 회귀 5개로 실패를 재현해 수정하고, 설치 검사에는 생성 직후·재시작 후·복원 후
정확히 하나의 자식 기록과 전체 수정 기록이 일치하는 세 검사를 추가했습니다.
운영체제마다 생성 직후 4개·재시작 후 5개·복원 후 5개 목록 항목을 보관하며, 세 운영체제의
응답 본문 9개에서 기존 여섯 요약 필드와 선택적 수정 기록·정렬·기존 작업의 기록 생략을 대조했습니다.
이 세 검사 없이 게시하지 않는 조건도 회귀로 검증했습니다. 실제 목록 응답을 JSON으로
다시 직렬화해 보관하며, 그 구조·값을 독립 대조한 결과와 원래 HTTP wire 바이트를 구분합니다.
독립 검토를 거친 최종 `62317af`에서 세 workflow를 모두 다시 통과시켰습니다.

### 실제 native 회귀와 남은 진단

기존 네 합성 경로의 새 산출물 재검사는 **251개(독립 데이터 238개 + CI 기록 일관성 13개)**를
통과했습니다. 커밋된 입력·스크립트와 출력의 전체 설정·메시·파일 해시를 대조했습니다.
현재 케이블 CAD는 정점 1,384개·삼각형 1,332개, **80 × 18 × 12 mm**이며,
여섯 합성 설정 변경 외 원본 606개 값은 준비 단계에서 그대로입니다.
프로젝트의 native 출력은 유효 설정 610개가 같고, wipe-tower 좌표 두 개의 정규화와 빈
`upward_compatible_machine` 추가만 다릅니다. 실제 G-code motion 명령 수는 큐브 STL
**629개**, 케이블 3MF **14,988개**, 원본 프로젝트와 편집 프로젝트 각각 **14,923개**입니다.

일곱 stderr 파일은 비어 있지만 stdout에는 `FillFloatingConcentric` ZFiller 오류
**4개**(원본·편집 프로젝트 각각 인덱스 11·45), Wayland 연결 실패 **9개**, glfwInit 실패
**9개**, bootstrap의 invalid `T65535` 명령 **1개**가 남습니다. 14개 로그 본문을 읽고
JSON에 중복된 stdout 사본은 다시 세지 않았습니다.
기록된 종료 코드 0과 파일·설정·형상 검사의 성공은 실제 도구 경로 품질을 입증하지 않습니다.
이번 로그의 진단 위치와 motion 수를 새로 읽었으며 이전 실행의 수치를 복사하지 않았습니다.

`first_layer_time`은 큐브에서 `325083569299397202906704379258077184.000000`,
케이블 3MF에서 `4730596.000000`, 두 프로젝트에서 `0.000000`으로 기록됐습니다.
이 값의 물리적 정확성은 검증하지 않았습니다. G-code의 필라멘트 체적 단위 표기도 검증하지 않았습니다. 이를 출력 시간·재료
예측으로 인정하지 않으며 앱의 관련 통계는 계속 미확정입니다. AppImage는 산출물에 없어
이 대조에서 바이너리 해시를 다시 계산하지 않았습니다. 네 native 경로는 기존 회귀이며 새
제작안 수정 흐름의 브라우저·설치 검증과 구분합니다. 실제 사용자 GUI 프로젝트·프린터·실물
출력과 다른 native 운영체제·버전은 검증하지 않았습니다.

### 공개 파일과 보관 산출물

공개된 wheel, `SHA256SUMS`, `wheel-receipt.json`, `release-evidence.json`과 세 운영체제
보고서, 총 **일곱 파일**을 인증 없이 다시 내려받았습니다. 독립 공개 검사는
**67개**를 통과했습니다. wheel·체크섬·영수증·세 보고서는 실제 설치 검사 원본과
정확히 같고, 릴리스 근거 JSON은 독립 구성한 내용과 같습니다. tag는 검증한 소스에 고정되며,
tag 생성 전·공개 전의 두 게이트 재확인도 같은 세 실행 ID와 실행 차수를 유지했습니다.

| 보관 산출물 | 실행 | Artifact ID | ZIP 바이트 | ZIP SHA-256 |
|---|---|---|---:|---|
| 공통 wheel | [43695898395](https://github.com/uulab-official/3d-printer-agent/actions/runs/43695898395) | `14154277820` | 211,186 | `3df51a8d3e197065411caa9151515474536b4100ae2a36f0b939402d858e561c` |
| Ubuntu 설치 | [43695898395](https://github.com/uulab-official/3d-printer-agent/actions/runs/43695898395) | `14154790285` | 1,198,278 | `549b8ef1d677fe99ea4a88f67ff125bb58966e66370b64669141b0a09e225bdc` |
| macOS 설치 | [43695898395](https://github.com/uulab-official/3d-printer-agent/actions/runs/43695898395) | `14154510890` | 1,200,313 | `2273483218d3d50ce2d82a1b3285fe5b10123e99be2ee96cc99b51e64a355394` |
| Windows 설치 | [43695898395](https://github.com/uulab-official/3d-printer-agent/actions/runs/43695898395) | `14154019945` | 1,193,141 | `e1a89e8b5107032f1cb3d4f6e638f23c08132ac6596fe2d38ea8a3f22250e673` |
| 브라우저 | [43695898464](https://github.com/uulab-official/3d-printer-agent/actions/runs/43695898464) | `14154646017` | 24,109,586 | `9985c181cb3f4cea3ff526813b282d80ebb244d594f6cd88d25c1a06eb3ba8e2` |
| Native | [43695898460](https://github.com/uulab-official/3d-printer-agent/actions/runs/43695898460) | `14153753629` | 779,163 | `3ec59a7879462d40eb6944d3df4b1846fe7419e11cc18a143f4a337871ad2cdc` |
| 릴리스 승격 | [43696240528](https://github.com/uulab-official/3d-printer-agent/actions/runs/43696240528) | `14154835656` | 1,373 | `643efac4a35f91b5b40998cddb6d40661711a2bb2a2f24e860c3e8997d5a6463` |

Actions ZIP과 내부 wheel, 단기 보관 산출물과 공개 릴리스 자산은 서로 다른 파일입니다.
이 릴리스의 검증 범위는 **로컬 단일 사용자 Python 앱**, 명시한 브라우저 흐름, 특정 Linux
Studio 버전의 합성 native 회귀입니다. 임의 자유형 모델링, MakerWorld 검색·리믹스,
실시간 쇼핑 수집, 실제 LLM 제공자, 공개 다중 사용자 서비스와 물리 프린터 제어는 포함하지 않습니다.

## 2026-11-15 v0.6 Studio 설정 보관함과 공개 릴리스

**[v0.6.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.6.0)**을
2026-11-15 07:35:04 UTC에 공개했습니다. 릴리스와 tag는
[`020b5520e90e450b401ae4a912ef8b8ad1dc8228`](https://github.com/uulab-official/3d-printer-agent/commit/020b5520e90e450b401ae4a912ef8b8ad1dc8228)에 고정합니다.
[승격 실행 43690554701](https://github.com/uulab-official/3d-printer-agent/actions/runs/43690554701)은
같은 main push의 세 검증을 확인하고 설치 검사에 쓴 wheel을 재빌드 없이 게시했습니다.
이후 문서 갱신은 릴리스 tag와 앱 파일을 바꾸지 않습니다.

| 실제 CI | 관측 결과 |
|---|---|
| [일반 CI 43690192580](https://github.com/uulab-official/3d-printer-agent/actions/runs/43690192580) | Python 554개, JavaScript 컨트롤러 167개, 실제 Chromium 46개 통과 |
| 실제 브라우저 세부 결과 | 데스크톱 23개·모바일 화면 크기 23개; 실패·flaky·건너뜀·재시도 0개 |
| [설치 패키지 CI 43690192608](https://github.com/uulab-official/3d-printer-agent/actions/runs/43690192608) | 같은 wheel의 Ubuntu 24.04·macOS 15·Windows 2025 실제 설치, 각각 235 / 235개 통과 |
| [Native Bambu CI 43690192597](https://github.com/uulab-official/3d-printer-agent/actions/runs/43690192597) | 실제 Linux Studio `02.09.01.70`, 네 합성 슬라이싱 경로 성공; stdout 진단은 아래에 별도 기록 |
| 소스·패키지 기본 검사 | wheel 빌드·설치·소스 폴더 밖 실행·UI 자산·JavaScript 문법 통과 |
| 공개 릴리스 | `445886425`, `draft: false`, `prerelease: false`; 정확한 소스 tag와 자산 7개 |

최종 소스의 세 workflow는 모두 실행 차수 1에서 통과했습니다. 로컬 Python 554개와
컨트롤러 167개 검사, 개발 wheel의 설치 검사 235개도 통과했지만 개발 wheel과 재사용한
의존성은 공개 wheel 또는 세 운영체제의 근거로 사용하지 않습니다. 실제 브라우저와 native는
GitHub CI에서 실행했으며 로컬 실행 제약을 재시도하거나 우회하지 않았습니다.

### CAD 없이 저장하고 실제 재시작 뒤 이어서 사용하기

기존 21개 시나리오에 두 보관함 시나리오를 더해 두 화면 크기에서 실행했습니다.
첫 흐름은 원본 프로젝트 가져오기 → 원본 이름 저장 → 노즐 211 변경 기록 저장 →
유량 입력 `" 1. "`을 그대로 둔 미완성 초안 저장 → 실제 서버 종료·재시작 → 세 저장본을
각각 열고 후보를 직접 선택 → 미완성 초안의 422 검토 오류 → 유량 1.02로 수정·검토·적용
→ 현재 CAD 생성·프로젝트 준비입니다. 세 저장은 CAD 생성 전에 이루어집니다.

새 산출물 재검사는 **306개**를 통과했습니다. 외부 ZIP의 크기·해시·624개 항목과 추출된
실제 바이트, 별도로 보관한 완료된 main push 실행 정보, 46개 단일 성공 결과를 대조했습니다.
기존 176개 산출물 대조 항목도 유지했습니다. 실제 SQLite의 세 이름과 저장 버전, 원본·변경
기록 참조, 여섯 초안 문자열이 보관한 생성 응답과 정확히 같습니다. 다시 편집·준비한 뒤에도
이 저장본 자체는 바뀌지 않습니다. 원본과 변경 기록을 읽어 검토·설정 해시를 다시 계산했습니다.

이어 만든 설정은 전체 612개 값에서 노즐 211과 유량 1.02 **두 개만 바뀌고 610개가 유지**됩니다.
현재 CAD는 **143 × 80 × 35 mm**이며 준비된 프로젝트의 모든 정점·삼각형·resource/build 구조와
실제 CAD가 같습니다. 원본의 7 mm 큐브와는 다른 형상입니다. 원본/CAD/설정/프로젝트 해시,
manifest, 변경 기록, 3MF 메타데이터와 준비 입력·참조 파일을 실제 바이트와 대조했습니다.
이 브라우저 경로의 native 실행은 `null`, 실물 출력은 `not_tested`입니다.

두 번째 흐름은 실제 격리 데이터베이스에 Studio snapshot `{}`과 문서 없는 필라멘트 입력의
`target_index: 99`를 넣어 손상을 만듭니다. 두 저장본 GET은 409이며 기존 Studio 이름·미완성
입력과 별도 필라멘트 원문·가이드 입력 220을 유지합니다. 손상된 SQL과 정확한 요청 경로/상태는
파일·로그에서 재확인했습니다. **실시간 입력 보존, 클릭 순서와 정확한 오류 코드**는 통과한 CI
assertion의 근거이며, 별도 409 응답 본문이 없어 그 본문을 독립 재구성했다고 주장하지 않습니다.
서로 다른 서버 PID와 종료·재시작, CAD 이전 세 번 저장, 재시작 뒤 의도한 요청 순서는 로그로
확인했습니다. 로그와 저장된 데이터가 브라우저 클릭 시점 전체를 재현하는 것은 아닙니다.

새 컴포넌트 스크린샷 **6개**를 직접 확인했습니다. 데스크톱의 두 열과 모바일 한 열 입력,
저장한 이름·상태·성공 안내, 미완성 숫자와 비활성화된 적용 버튼, 현재 이름을 유지한 손상
오류 안내가 보입니다. 긴 모바일 선택값은 닫힌 기본 select에서 일부 생략됩니다.
저장 직후 캡처의 목록은 갱신 전 상태입니다. 저장·삭제 뒤 **목록 새로고침**을 눌러 다시 읽는
현재 동작을 [사용 안내](STUDIO_LIBRARY.md)에 명시했습니다.

캡처 동안만 기존 HTML `hidden` 속성으로 상단 메뉴·본문 건너뛰기 링크를 숨기고 원래 속성을
복원합니다. CSP를 완화하거나 inline style을 추가하지 않습니다. 이는 해당 컴포넌트의 입력과
안내를 확인한 근거이며, 상단 메뉴를 포함한 전체 페이지·수치로 측정한 대비·실물 휴대전화 검증은
아닙니다. 이전 시나리오의 모든 스크린샷을 이번에 다시 시각 검토했다고 주장하지 않습니다.

### 같은 wheel의 세 운영체제 설치·백업·복원

배포 wheel은 **201,143바이트**, SHA-256은
`b7f47a55f3ddcd7592205ad0078b98d0cac458e1c2d628e11c1fd818374767e6`입니다.
Ubuntu x86_64, macOS arm64, Windows AMD64가 같은 wheel로 각각 235개 검사를 통과했습니다.
wheel 안의 앱 파일 **25개**가 커밋된 바이트와 같으며 독립 산출물 재검사는 **383개**를 통과했습니다.

설치된 앱은 CAD 없이 원본·편집본·미완성 초안을 먼저 저장합니다. 실제 SQL의 이름
`원본 설정`, `사용자 변경값 이름 수정`, `미완성 초안`, 버전 **1 / 2 / 1**, 정확한
`" 1. "`과 33개의 `x` 등 입력이 원본·백업·복원 데이터베이스에서 같습니다. 원본/변경 기록과
카탈로그의 식별 정보도 일치하고, 처음·재시작 뒤·복원 뒤의 보관된 열기 응답이 같습니다.

각 백업은 **39개 파일**입니다. 파일 크기·해시·실제 바이트를 manifest, 원본 폴더와 보관한
복원 전 목록에 대조했습니다. 복원한 새 폴더에서 편집본을 다시 열고 **현재 65 × 65 × 7 mm
인셋 프레임 CAD**를 새로 준비합니다. 모든 정점 530개·삼각형 516개와 여섯 변경값·전체 설정을
독립 대조했습니다. 각 운영체제 안에서 복원 뒤 새 준비 파일은 복원 전 편집 프로젝트와 같습니다.
운영체제 간에는 원본 줄바꿈·ID 등이 달라 전체 프로젝트 바이트가 같다고 주장하지 않습니다.

오래된 버전의 저장·삭제 거절과 이름 붙인 항목만 삭제하는 동작은 CI assertion, 실제 HTTP
200/409/204 로그와 최종 SQL로 뒷받침합니다. 과거 SQL 버전·요청 본문이 모두 보관되지는 않아
동시 쓰기 경쟁을 산출물에서 재실행했다고 표시하지 않습니다. CAD 생성 전 빈 작업 목록과
재시작/복원 뒤 카탈로그 응답 전체도 CI 스크립트의 assertion이며 해당 HTTP 본문은 별도 보관되지
않았습니다. 설치 환경의 `site-packages` 대조와 STEP solid 유효성은 CI에서 실행한 결과입니다.
wheel·커밋·SQLite·백업·3MF XML의 바이트 검증과 실제 런타임 재실행을 구분합니다.

### 실제 Linux native의 네 경로와 남은 진단

원래 큐브 STL과 현재 케이블 CAD 3MF는 각각 어댑터 32개·핵심 설정 30개·qualification 9개를,
원본 프로젝트 경로는 34개·30개·19개를, 여섯 설정 편집 경로는 34개·30개·26개를 통과했습니다.
새 native 산출물 재검사는 **247개(독립 데이터 238개 + CI 기록 일관성 9개)**를 통과했습니다.
84개 보관 항목의 CRC·바이트·해시와 커밋된 입력·스크립트, 현재 케이블 CAD의 1,384개 정점과
1,332개 삼각형·80 × 18 × 12 mm 크기, 전체 설정과 준비·출력 메타데이터를 대조했습니다.

여섯 합성 변경값 외 원본 606개 값은 준비 단계에서 그대로입니다. 실제 native 프로젝트 출력은
유효 설정 610개가 같고 `wipe_tower_x`, `wipe_tower_y` 두 좌표의 정규화와 빈
`upward_compatible_machine` 추가만 다릅니다. 원본/변경 설정·검토·현재 CAD 해시가 이어집니다.
실제 G-code motion 명령 수는 큐브 629개, 나머지 세 경로 각각 14,923개입니다.

**진단을 성공 결과와 함께 보존합니다.** 일곱 stderr 파일은 비어 있지만 stdout에는
`FillFloatingConcentric` ZFiller 오류 **4개**(원본 프로젝트와 편집 프로젝트 각각 인덱스 11·45),
Wayland 연결 실패 9개, glfwInit 실패 9개, bootstrap의 invalid `T65535` 명령 1개가 있습니다.
기록된 종료 코드는 0이며 검사한 출력·설정·형상은 조건을 통과했습니다. 이것이 실제 제조
도구 경로의 품질이나 실물 출력의 성공을 입증하지는 않습니다. 버전·프로세스·종료 코드는 CI의
관측이고, AppImage 자체는 산출물에 없어 이 재검토에서 바이너리 해시를 다시 계산하지 않았습니다.
앞선 `1cae4ba` 산출물에는 없었던 진단도 최종 소스의 실제 로그를 기준으로 다시 기록했습니다.

### 공개 전 발견해 수정한 문제

- 검증한 CAD의 경로를 다시 읽는 동안 다른 바이트가 들어갈 수 있는 경계를 고쳤습니다. 검증한 바이트를 준비 함수에 직접 넘기고 영수증의 모델 해시를 저장된 CAD와 대조합니다.
- 손상된 필라멘트 저장 입력을 정상 복원 응답으로 돌려주지 않도록 읽기 검증을 추가했습니다. UI도 전체 입력을 검증한 뒤 한 번에 복원합니다.
- 보관함의 항목 선택이 바뀐 뒤 늦은 열기 응답이 끝나도 대기 상태가 남는 문제를 재현·수정했습니다. 응답 적용 조건과 요청 자체의 대기 해제를 분리했습니다.
- [앞선 CI 43689167120](https://github.com/uulab-official/3d-printer-agent/actions/runs/43689167120)은 기존 42개만 통과하고 새 4개에서 캡처용 inline style이 CSP에 막혔습니다. 정확히 의도한 409·422 등록도 보완했습니다. 제품 CSP와 전체 오류 검사, 시나리오 assertion은 유지했습니다.
- 테스트만 바꾼 `34b5fd6`에서는 native push 경로 필터 때문에 세 검증을 같은 소스로 맞출 수 없었습니다. native의 main push 경로 필터만 제거해 세 workflow의 실행 조건을 맞췄습니다. PR 필터·브랜치 제한과 동일 소스·최신 실행 차수·성공 여부를 요구하는 게시 규칙은 유지했습니다.

앞선 성공/실패 산출물을 최종 소스의 결과로 섞지 않았습니다. 별도 코드 검토와 수정 검토를
거친 `020b552`에서 모든 실행과 파일 검증을 다시 수행했습니다.

### 공개 파일과 보관 산출물

[공개 릴리스](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.6.0)의 wheel,
`SHA256SUMS`, `wheel-receipt.json`, `release-evidence.json`과 세 운영체제 보고서,
총 **일곱 파일**을 인증 없이 다시 내려받았습니다. 독립 공개 검사는 **67개**를 통과했습니다.
wheel·체크섬·영수증·세 보고서는 설치 검사에 사용한 원본과 정확히 같으며 릴리스 근거 JSON은
독립 구성한 내용과 같습니다. tag는 검증한 커밋과 일치하고, tag 생성 전·공개 전의 두 게이트
재확인에서도 동일한 세 실행 ID와 실행 차수를 유지했습니다.

| Actions 산출물 | ID | 외부 ZIP 바이트 | SHA-256 |
|---|---:|---:|---|
| 공통 wheel | 14152131623 | 199,862 | `5900078a8bea3dbd118fb86634300acf8a812412af96fdcf3eb64f0c516e54dd` |
| Ubuntu 설치 | 14151662887 | 1,050,804 | `ec5b37b2ce06c988da0a3058bea3fc58988790e0c4861559f658e619de4838f7` |
| macOS 설치 | 14151744043 | 1,061,768 | `30e14125b8b321729a75852769fe715bf45015a86cb6817f4af3d909b4759fc1` |
| Windows 설치 | 14152106744 | 1,053,547 | `23987cb9d0f4769e69bff24439f14b8bb61e259628f28aae4920f8eb27a300d9` |
| 실제 브라우저 | 14152635480 | 23,371,818 | `375af28ce10040e8c3c75c56d1d563fedca443024674849d75bb63b99c958b5d` |
| 실제 native | 14151728993 | 778,482 | `17af7650c0dfd16bbe8dba22c99b865f02bc9fcef8f440a3c28ac72cbd5444ba` |
| 릴리스 승격 | 14152785200 | 1,374 | `74d9e3bc5bdd78e0a7e3c9310047db7baa43064f7c2bd9d6917d3a10de6e5135` |

Actions ZIP과 내부 wheel, 단기 보관 산출물과 공개 릴리스 자산은 서로 다른 파일입니다.
이 검증은 **로컬 단일 사용자 Python 패키지, 명시한 브라우저 흐름, 특정 Studio 버전의 합성
Linux native 경로**에 대한 것입니다. 실제 사용자 GUI 프로젝트·장비, 다른 native 운영체제/버전,
live LLM·외부 카탈로그·쇼핑 수집·호스팅 다중 사용자 서비스와 실물 출력은 별도 검증 대상입니다.

## 2026-11-15 v0.5 필라멘트 설정 변경과 공개 릴리스

**[v0.5.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.5.0)**을
2026-11-15 01:00:35 UTC에 공개했습니다. 릴리스와 tag의 소스는
[`c88b4eec5c35c3a44274388ec9d16846a3acb3b2`](https://github.com/uulab-official/3d-printer-agent/commit/c88b4eec5c35c3a44274388ec9d16846a3acb3b2)입니다.
[승격 실행 43660942959](https://github.com/uulab-official/3d-printer-agent/actions/runs/43660942959)은
동일 소스의 세 workflow가 성공한 뒤 설치 검증에 사용한 wheel을 재빌드 없이 게시했습니다.
후속 문서 커밋은 이 관측 결과를 기록하며 tag와 앱 파일을 바꾸지 않습니다.

| 실제 CI | 관측 결과 |
|---|---|
| [일반 CI 43660589695](https://github.com/uulab-official/3d-printer-agent/actions/runs/43660589695) | Python 510개, JavaScript 컨트롤러 149개, 실제 Chromium 42개 통과 |
| 실제 브라우저 세부 결과 | 데스크톱 21개·모바일 화면 크기 21개; 실패·flaky·건너뜀·재시도 0개 |
| [설치 패키지 CI 43660589594](https://github.com/uulab-official/3d-printer-agent/actions/runs/43660589594) | 같은 wheel의 Ubuntu·macOS·Windows 실제 설치, 각각 183 / 183개 통과 |
| [Native Bambu CI 43660589608](https://github.com/uulab-official/3d-printer-agent/actions/runs/43660589608) | 실제 Linux Studio `02.09.01.70`, 기존 세 경로와 새 여섯 설정 변경 경로 성공 |
| 소스·패키지 기본 검사 | wheel 빌드·설치·소스 폴더 밖 실행·UI 자산·JavaScript 문법 통과 |
| 공개 릴리스 | `445719279`, `draft: false`, `prerelease: false`; 정확한 소스 tag와 자산 7개 |

세 workflow 모두 실행 차수 1에서 통과했습니다. 최종 로컬 소스 검사도 Python
510개와 컨트롤러 149개를 통과했습니다. 소스 폴더 밖에서 미커밋 개발 wheel로 실제
HTTP·CAD·설정 검토·적용·재시작·백업·복원·새 준비 검사 183개를 수행했지만, 이 개발
파일과 재사용한 로컬 의존성은 배포 wheel이나 세 운영체제 검증의 근거로 사용하지
않습니다. 로컬 Chromium/native 실행 제약을 재시도하거나 우회하지 않았으며 실제
실행 근거는 위 GitHub CI와 내려받은 산출물입니다.

### 여섯 설정의 실제 브라우저 흐름

새 두 시나리오가 기존 19개 시나리오와 함께 두 화면 크기에서 실행됐습니다.
첫 흐름은 지원하는 합성 Studio 프로젝트 가져오기 → 여섯 항목 편집 → 원본과 차이
검토 → 명시적 변경 기록 생성 → 현재 CAD 준비 → 원본·CAD·변경 프로젝트 다운로드
→ 실제 서버 재시작 → 저장 이력 열기 → 변경 기록 재검증과 명시적 선택 → 새 준비입니다.
원본은 **7 × 7 × 7 mm 큐브**, 현재 CAD는 **127 × 80 × 35 mm**이며 준비 파일의
모든 정점·삼각형이 현재 CAD와 같습니다. 원본의 객체별 설정과 G-code는 옮기지 않습니다.

브라우저 산출물의 독립 검사는 **176개**를 통과했습니다. 외부 ZIP의 크기·해시와
554개 항목의 실제 바이트, 소스 커밋·실행 ID와 42개 단일 성공 결과를 대조했습니다.
두 화면 모두 실제 내려받은 설정 612개에서 **정확히 여섯 개만 바뀌고 606개는 유지**됩니다.
전체 설정을 원본과 입력값으로 다시 구성하고 검토 해시·원본/설정/CAD 해시·변경 기록
ID·3MF 메타데이터·모든 준비 파일 영수증을 재계산했습니다. 처음 준비한 파일과 이력
재검증 뒤 새로 준비한 파일은 바이트가 같고 준비 폴더는 다릅니다. 최초/재시작 후 이력
HTTP 본문, 저장/재검증한 변경 기록 본문과 새 준비·이력 본문도 함께 보관해 대조했습니다.

복구 흐름에는 실제 HTTP 200/422 검토 응답과 201 생성 응답을 보류한 뒤 새 입력·취소를
하는 경우, 정확한 공백·미완성 소수 입력, 새 원본 후보의 유지/교체 선택, 별도 수동 JSON과
재료 초안 보존이 포함됩니다. 취소 후 늦게 생성된 기록은 이전 적용 기록과 구분되며
선택되거나 자동 재전송되지 않습니다. 실제 로그는 두 서버 PID와 종료/재시작, 변경 기록
재검증 뒤 명시적인 새 준비를 보여 줍니다. **자동 재전송이 없다는 검사는 변경 기록 생성과
슬라이싱 요청에 대한 것**입니다. 이전 세션을 시험하는 discovery POST의 의도된 403과
나중에 직접 실행한 slice POST의 200까지 없었다고 주장하지 않습니다.

지연 응답의 실제 전달 시점, 취소 클릭과 후보 유지/교체 동작은 성공한 CI assertion과
보관한 HTTP 본문·로그로 뒷받침합니다. 전체 브라우저 프로토콜 trace가 없어 모든 클릭
시점을 산출물에서 독립 복원했다고 표시하지 않습니다. 기존 19개 시나리오는 두 화면에서
성공하고 첨부 바이트도 확인했지만 기존 의미 검사를 모두 새로 독립 감사한 것은 아닙니다.

검토·적용·이력 선택·잘못된 초안·재연결을 보여 주는 컴포넌트 스크린샷 **12개**를
직접 확인했습니다. 데스크톱 2열·모바일 1열 입력, 단위·원본 값, 비활성화한 잘못된 값의
적용 버튼과 변경 전후를 확인했습니다. 일부 데스크톱 제목과 모바일 차이 제목에는 고정
상단 메뉴가 겹치고, 긴 모바일 편집 캡처에는 초점이 있는 본문 건너뛰기 링크가 겹칩니다.
가림 없는 전체 페이지 캡처나 실제 휴대전화 검증으로 확대하지 않습니다. 이 브라우저
흐름의 native 실행 값은 `null`이며 실제 Studio 슬라이싱은 다음의 별도 근거입니다.

### 실제 설치 패키지의 재시작·백업·복원

배포 wheel은 **187,976바이트**, SHA-256은
`862ba6c21f7d7dcb24489a802d2fd3358002b727f166a34bee334cf56846afdf`입니다.
Ubuntu 24.04 x86_64, macOS 15 arm64, Windows 2025 AMD64가 같은 wheel을 설치하고,
각각 183개 실제 검사에 통과했습니다. wheel의 앱 파일 **24개**는 커밋된 소스 바이트와
모두 같습니다. 독립 산출물 검사는 **265개**를 통과했습니다.

기존 원본 설정을 사용하는 케이블 CAD 사례를 유지하면서 세 번째 모델에 여섯 합성
변경값을 검토·적용했습니다. 실제 다운로드에서 원본 전체 설정과 여섯 명시적인 변경값으로
적용 설정을 재구성하고, **65 × 65 × 7 mm의 현재 인셋 프레임 CAD**의 정점 530개와
삼각형 516개의 모든 좌표·연결을 대조했습니다. 준비/이력/묶음/영수증과 재시작 후 기록도
일치합니다. 원본 설정 JSON 값과 변경 후 canonical JSON은 세 운영체제에서 같습니다.
Windows 원문은 줄바꿈 표현이 달라 원문 해시가 다르며, 전체 준비 파일도 원본·기록 ID
등이 달라 운영체제 사이에 바이트가 같다고 표시하지 않습니다.

각 백업은 원본, 변경 기록, CAD, 기존 초안과 준비 파일을 포함한 **36개 파일**입니다.
모든 파일의 실제 바이트를 manifest·원본 폴더·기록된 복원 전 목록과 대조했습니다.
새 폴더에 복원한 서버에서 같은 변경 기록 ID를 읽고 **복원된 폴더의 경로로 새 준비**를
수행합니다. 각 운영체제 안에서는 이 새 준비 파일이 이전 변경 프로젝트와 바이트가
같습니다. 원본 폴더는 변하지 않으며, 복원된 폴더에만 이후 새 준비와 손상 파일 시험이
추가됩니다. 따라서 마지막 복원 폴더가 복원 직전 스냅샷과 영원히 같다고 주장하지 않습니다.

설치된 `site-packages`의 실제 바이트 비교와 STEP solid 유효성은 소스 해시를 확인한
CI 스크립트의 실행 결과입니다. 내려받은 wheel과 커밋, 저장된 3MF XML·해시·백업 바이트는
독립 재계산했지만 설치 환경이나 CAD 엔진을 이 검토에서 다시 실행하지 않았습니다.

### 실제 Linux native의 네 가지 사례

| 실제 경로 | 어댑터 검사 | 독립 핵심 설정 | qualification 검사 |
|---|---:|---:|---:|
| 원래 합성 큐브 STL | 32 | 30 | 9 |
| 원래 앱 케이블 CAD 3MF | 32 | 30 | 9 |
| 원본 프로젝트 설정을 현재 케이블 CAD에 적용 | 34 | 30 | 19 |
| 여섯 사용자 선택값을 바꾸어 현재 케이블 CAD에 적용 | 34 | 30 | 26 |

독립 실제 바이트 검사는 **229개**를 통과했습니다. 커밋된 스크립트·모듈 해시, 실제 ZIP과
G-code의 크기·해시·CRC, 원본과 새 메시·삼각형 연결, 전체 설정, 변경 기록과 메타데이터를
별도로 재계산했습니다. 새 사례는 원본 노즐 200/205를 231/233, 유량 1을 0.97, 체적 속도
10을 11.5, 선택한 베드 50/55를 61/63으로 바꿉니다. **이 값은 합성 테스트 입력이며
어떤 재료의 추천값도 아닙니다.** 612개 원본 값 중 나머지 606개가 그대로이고 준비 설정의
바이트가 독립 구성한 설정과 같습니다. 준비/출력 메시와 활성 build는 현재 케이블 CAD의
80 × 18 × 12 mm, 정점 1,384개·삼각형 1,332개를 유지합니다.

변경한 여섯 값은 실제 native 출력에 유지됩니다. 원본/변경 프로젝트 모두 적용된 전체
설정에서 610개가 그대로이며, 자동 배치의 `wipe_tower_x`, `wipe_tower_y` 두 좌표와
빈 `upward_compatible_machine` 항목 추가만 다릅니다. 삭제된 키나 다른 변경은 없습니다.
변경 기록·검토 해시·원본/적용 설정 해시·현재 CAD 해시가 준비와 native 메타데이터에서
일치합니다. 원본 설정 SHA-256은
`5893ee3082b97cd98ba8a23e0419fcfcf738acd7826d222e5fac3356af620c54`, 변경 후 설정은
`1baa967eed2a144f34c2d0b7353a183f46c840f2c47f7a3faea83acece7f53ea`입니다.

버전·프로세스 실행·종료 코드는 CI의 관측 기록이며 결과 파일 검증과 구분합니다. AppImage
자체는 산출물에 없어 독립 검토에서 바이너리 해시를 다시 계산하지 않았습니다. native 로그에
화면 초기화 및 `FillFloatingConcentric` 진단이 남아 있지만 기록된 종료 코드는 0이고 검사한
출력은 유효합니다. 이것이 실제 도구 경로의 제조 품질이나 실물 출력을 입증하지는 않습니다.

### 독립 검토에서 수정한 문제

공개 전 코드 검토에서 손상된 변경 이력이 원본만 선택하는 경로로 바뀔 수 있는 UI 문제를
재현했습니다. 수정 후 손상 이력 12가지에서 원본 조회·쓰기 없이 적용이 차단되고, 정상 원본/
변경 이력 두 가지가 올바른 읽기 경로와 명시적 선택을 사용하는 것을 확인했습니다. 설치
스크립트가 핵심 30개 설정과 전체 612개 설정을 잘못 비교하는 오류도 수정하고 두 독립
비교를 유지했습니다. 순수 편집 엔진은 여섯 항목의 모든 **64개 부분집합**에서 원본·미변경값·
변경 기록 재계산을 독립 대조했습니다. 모든 scoped 검토와 최종 전체 변경 검토를 통과한
소스를 게시했습니다.

### 공개 파일과 보관 산출물

[공개 릴리스](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.5.0)는
원본 wheel, `SHA256SUMS`, `wheel-receipt.json`, `release-evidence.json`과 세 운영체제
보고서의 정확히 일곱 파일입니다. tag 생성 전과 공개 전 두 차례 게이트를 다시 확인했고
동일한 세 workflow/실행 차수가 유지됐습니다. 독립 공개 검사는 **67개**를 통과했습니다.
API와 실제 공개 URL을 인증 없이 읽어 일곱 파일을 내려받고, wheel·체크섬·영수증·세 보고서는
설치 검증에 사용한 바이트와, 릴리스 근거 JSON은 독립 구성한 내용과 정확히 대조했습니다.

| Actions 산출물 | ID | 외부 ZIP 바이트 | SHA-256 |
|---|---:|---:|---|
| 공통 wheel | 14140345689 | 186,776 | `8f95ee1701d2aabe6624b91f766aee7e090af3c8fa51284ad7c2303347a34ccb` |
| Ubuntu 설치 | 14139783216 | 1,021,914 | `07c24e100e3c7de82bf9bb4e57f0b8aaf7a7594c8cb626fae08c3fe29046bf1d` |
| macOS 설치 | 14139558824 | 1,026,384 | `81064256362616363758ce55611f7cb51ea9a54a893b0e341fe099c73b39e6cd` |
| Windows 설치 | 14139856877 | 1,017,741 | `379d100d31a65196d414eb24ee6ae783e27c089a367b4cf2ad29c5034e36bc3d` |
| 실제 브라우저 | 14139584208 | 21,960,204 | `29237b77e9911eb19181febff70fcc4fdff12c0357f8e92b352cb031009dfce2` |
| 실제 native | 14139403823 | 778,989 | `8ca771f07a18641fd5dd56fd8248b4696f9ab281b25f82e9e525bfb20a84de2a` |
| 릴리스 승격 | 14139599135 | 1,362 | `d54361fc997ff6f3ab1545ec7793d756a7ef7bbbc7889ec9f62910e22dc991fe` |

Actions ZIP과 릴리스 wheel은 서로 다른 파일입니다. 자동 보관 기간이 있는 CI 산출물과
공개 릴리스 자산도 구분합니다. 이번 검증은 **로컬 단일 사용자 Python 패키지, 명시한
브라우저 흐름, 특정 Studio 버전의 합성 Linux native 경로**를 대상으로 합니다. 실제 사용자
GUI 프로젝트·장비 구성, 다른 native 운영체제/버전, live LLM, 외부 카탈로그·호스팅 다중
사용자 서비스와 실물 출력은 별도 검증이 필요합니다.

## 2026-11-14 v0.4 Studio 프로젝트 준비와 공개 릴리스

**[v0.4.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.4.0)**을
2026-11-14 13:26:45 UTC에 공개했습니다. 릴리스와 tag의 소스는
[`501a512c0352b5acc52ac8c8c17265418f9039ee`](https://github.com/uulab-official/3d-printer-agent/commit/501a512c0352b5acc52ac8c8c17265418f9039ee)입니다.
세 workflow가 이 커밋의 첫 실행에서 성공한 뒤
[승격 실행 43599756190](https://github.com/uulab-official/3d-printer-agent/actions/runs/43599756190)이
검증한 wheel을 재빌드 없이 게시했습니다. 이 기록을 추가하는 후속 커밋은 문서만
수정하며 릴리스 tag와 앱 파일을 바꾸지 않습니다.

| 실제 CI | 관측 결과 |
|---|---|
| [일반 CI 43599424484](https://github.com/uulab-official/3d-printer-agent/actions/runs/43599424484) | Python 467개, JavaScript 컨트롤러 137개, 실제 Chromium 38개 통과 |
| 실제 브라우저 세부 결과 | 데스크톱 19개·모바일 화면 크기 19개; 실패·flaky·건너뜀·재시도 0개 |
| [설치 패키지 CI 43599424473](https://github.com/uulab-official/3d-printer-agent/actions/runs/43599424473) | 같은 wheel의 Ubuntu·macOS·Windows 실제 설치, 각각 154 / 154개 통과 |
| [Native Bambu CI 43599424530](https://github.com/uulab-official/3d-printer-agent/actions/runs/43599424530) | 실제 Linux Studio `02.09.01.70`, 기존 두 경로와 새 프로젝트 준비 경로 성공 |
| 일반 패키지 검사 | wheel 빌드·설치·소스 폴더 밖 실행·UI 자산·JavaScript 문법 통과 |
| 공개 릴리스 | `445314195`, `draft: false`, `prerelease: false`; 정확한 소스 tag와 자산 7개 |

최종 로컬 소스 검사도 Python 467개와 컨트롤러 137개를 통과했습니다. 배포 전의
개발 wheel로 154개 설치 검사를 수행했지만 그 파일은 미커밋 개발 스냅샷이며
아래 배포 wheel의 근거로 사용하지 않습니다. 최종 CI wheel의 앱 파일 22개는
커밋된 소스와 모두 일치합니다. 로컬 Chromium/native 실행 제약은 다시 시도하거나
우회하지 않았으며, 실제 실행 근거는 위 GitHub CI와 그 산출물입니다.

### 실제 브라우저의 프로젝트 준비·복구

새 두 시나리오를 각 화면 크기에서 실행했습니다. 하나는 합성 Studio 프로젝트를
CAD 생성 전에 가져오기 → 기록된 설정 확인과 명시적 선택 → 서로 다른 현재 CAD
생성 → 원본·CAD·설정 포함 3MF 다운로드 → 이력 열기 → 원본 재확인과 새 준비입니다.
별도 준비 파일이 기존 원본 모델을 사용하지 않는지와 원본 전역 설정의 바이트를
실제 내려받은 세 압축 파일에서 검사합니다. 이 시나리오에는 native Studio가 없으며
준비 파일의 성공을 native 슬라이싱으로 표시하지 않습니다.

다른 시나리오는 미지원 버전과 잘못된 파일, 지연시킨 실제 성공·HTTP 422 응답,
취소와 새 파일 선택, 실제 서버 재시작을 거칩니다. 기존 수동 JSON과 재료 편집의
잘못된 미완성 문자열도 정확히 유지하고, 재연결 후 원본을 다시 검사합니다.
가져오기·CAD·슬라이싱 쓰기를 자동으로 재전송하지 않는지 확인합니다. 지연 응답은
실제 API 결과이며 임의 성공 응답으로 대체하지 않습니다.

내려받은 실제 브라우저 증거는 **203개 독립 검사**를 통과했습니다. 산출물의
21,025,099바이트·SHA-256·398개 ZIP 항목과 추출 파일 전부, 소스 커밋과 실행 차수,
38개 시나리오의 한 번씩 통과를 대조했습니다. 각 화면 크기의 원본은 7 mm 큐브이며,
준비 결과는 **123 × 80 × 35 mm, 정점 48개·삼각형 28개**의 현재 CAD와 메시·활성
build 연결이 같습니다. 원본 전역 설정 612개의 원문, 출처 메타데이터와 파일·영수증
해시가 모두 맞고, 원본 객체 설정과 G-code는 옮겨지지 않았습니다. 재연결 시나리오의
실제 로그는 서로 다른 두 서버 PID, 이전 토큰의 403과 새 읽기 요청을 기록하며
슬라이싱 POST가 없습니다. 원본 ID와 내려받은 원본 바이트도 유지됩니다.

이력 재열기·새 준비, 지연 후보와 정확한 초안 문자열 보존은 커밋된 실제 브라우저
시나리오의 성공한 assertion으로 확인합니다. 별도의 이력 HTTP 본문이나 초안 DOM
덤프는 이 산출물에 없으므로, 이 부분을 따로 보관한 본문에서 재계산했다고 표시하지
않습니다. 다운로드 파일·소스 검사·준비·재연결 JSON의 독립 비교와 구분합니다.

후보·준비 완료·이력·미지원 후보·재연결의 컴포넌트 스크린샷 **10개**를 보았습니다.
데스크톱과 모바일에서 준비·다운로드 버튼, 지원 조건과 원본 설정의 구분을 확인했습니다.
긴 영역을 캡처한 일부 화면에는 고정 내비게이션·포커스된 본문 건너뛰기 링크·토스트가
겹칩니다. 모바일 이력 화면의 하단 재확인 영역과 일부 요약 값은 가려지고, 일부
데스크톱 캡처의 도입부도 고정 내비게이션에 가립니다. 따라서 모든 내용이 가리지
않고 보인다고 주장하지 않습니다. 실제 동작은 별도 브라우저 시나리오에서 통과했으며,
전체 페이지·펼친 원본 상세·명도 대비의 측정·물리 휴대폰은 이 시각 검토 범위 밖입니다.

### 같은 배포 파일의 세 운영체제 설치·백업·복원

**배포 wheel:** `3d_printer_agent_local-0.4.0-py3-none-any.whl`, **177,443바이트**,
SHA-256 `8cc92f7fbb4453940394fa59b0ea46447741bbb28f439b6e093e4e6f4486157f`.
모든 보고서는 앱 0.4.0·CadQuery 2.7.0과 같은 wheel 영수증을 기록합니다.

| Runner | 실제 플랫폼 | Python | 실제 설치·CAD·HTTP·저장·복원 |
|---|---|---|---|
| Ubuntu 24.04 | Linux `x86_64` | 3.12.16 | 154 / 154 통과 |
| macOS 15 | Darwin `arm64` | 3.12.10 | 154 / 154 통과 |
| Windows 2025 | Windows `AMD64` | 3.12.10 | 154 / 154 통과 |

내려받은 패키지 증거는 **546개 독립 검사**를 통과했습니다. 실행과 산출물의
소스 식별, ZIP 해시·CRC·목록, wheel RECORD와 앱 파일 22개, 세 운영체제의
154개 검사 결과, 실제 원본·준비 파일·백업·복원 파일을 다시 대조했습니다.
각 OS에서 소스 파일 **29개**가 백업과 복원 후 서버 시작 전의 자료에 정확히
일치합니다. 기존 세 CAD와 부분 출력, 두 SQLite 저장소, 필라멘트 원본·미완성
초안에 더해 Studio 원본, 영수증과 준비 결과를 보존합니다. 실제 서버에서 원본 ID의
재조회·다운로드와 새 준비, 복원된 서버의 기존 기능도 검사했습니다.

첫 준비 파일의 HTTP 응답 본문은 따로 보관했고, 재시작·복원 뒤의 일부 다운로드와
작업 번들 본문은 별도 보관하지 않았습니다. 후자의 바이트 검사는 정확한 커밋의
qualification 스크립트, 성공한 실행 보고서·실제 HTTP 로그와 보관된 정규 파일·
백업·복원 파일을 근거로 합니다. 모든 HTTP 응답 본문이 독립 보관됐다는 의미는 아닙니다.

Windows checkout은 qualification 스크립트와 합성 설정 fixture에서 LF를 CRLF로
변환했습니다. 그 변환이 정확하고 설정 612개가 모두 같음을 확인했습니다. 원문 설정의
해시와 각 OS의 생성된 CAD·프로젝트 ZIP은 다를 수 있으며, 세 OS의 결과 전체가
동일 바이트라고 주장하지 않습니다. 모든 OS가 설치한 wheel 자체는 동일합니다.

### 새 경로의 실제 native 설정·형상 비교

고정한 Linux Studio `02.09.01.70`을 실행했습니다. 기존 두 fixture와 설정은 v0.3
기준에서 바꾸지 않았으며, 새 검사는 같은 실행에서 Studio가 만든 큐브 프로젝트를
읽고 별도의 현재 케이블 CAD에 전역 설정을 적용하는 실제 production adapter입니다.

| 실제 native 경로 | Adapter 검사 | 별도 핵심 설정 비교 | Qualification 검사 | G-code 이동 행 |
|---|---|---|---|---|
| 기존 원본 cube STL | 32 | 30 | 9 | 629 |
| 기존 원본 cable-comb 3MF | 32 | 30 | 9 | 14,988 |
| 새 Studio 프로젝트 설정 경로 | 34 | 30 | 18 | 14,842 |

세 경로 모두 native 종료 코드 0, 상태 `sliced`입니다. 내려받은 새 native 증거는
**174개 독립 검사**를 통과했습니다. 소스 커밋의 adapter·composer·qualification
스크립트, 공식 입력 고정값, ZIP·G-code·해시, 실제 설정과 형상을 다시 비교했습니다.
실행 바이너리 자체는 산출물에 들어 있지 않습니다. 해당 바이트의 검증은 커밋된
다운로드 검사, 기록한 고정값과 성공한 CI 실행으로 연결합니다.

원본은 같은 실행의 실제 cube 출력과 바이트 단위로 같으며 **정점 8개·삼각형 12개,
10 × 10 × 2 mm**입니다. 새 케이블은 **정점 1,384개·삼각형 1,332개,
80 × 18 × 12 mm**입니다. 준비 파일은 현재 케이블의 좌표와 삼각형 연결을 정확히
보존하며 원본 G-code를 옮기지 않습니다. Native 출력의 메시 비교는 병진 보정 후
최대 좌표 오차 **0.000003738 mm**이고 삼각형 연결이 같습니다. 활성 build/component
연결을 별도 XML 순회로 검사했으며, 실제 90° Z 회전과 병진으로 배치한 결과의
외곽 크기는 약 **18 × 80 × 12 mm**입니다. 스케일·전단·반사·기울임이나 추가 형상을
같은 CAD라고 받아들이지 않습니다.

준비 파일의 설정은 원본의 **612개 키와 UTF-8 바이트를 그대로 보존**합니다.
Native 출력은 613개 키이며, 610개 값이 같고 삭제된 값은 없습니다.

| 설정 | 원본 | Native 출력 |
|---|---|---|
| `wipe_tower_x` | `["15"]` | `["164.864"]` |
| `wipe_tower_y` | `["220"]` | `["238"]` |
| `upward_compatible_machine` | 없음 | `[]` |

이 세 차이만 관측됐습니다. Adapter의 전체 설정 비교와 qualification의 별도 비교가
일치하며 핵심 설정 30개도 모두 맞습니다. 준비·출력 파일은 실제 공급된
`BambuStudio-02.09.01.70` 표시와 별도의 `3D Printer Agent 0.4.0` 수정자,
원본·현재 CAD SHA-256을 보존합니다. 형식 호환 표시는 발행자 인증이 아닙니다.

### 앞선 실패와 수정의 기록

별도 진단 브랜치 `519f7b5fae9a23743b8e983a92aed3060765dcac`의
[실행 43597797224](https://github.com/uulab-official/3d-printer-agent/actions/runs/43597797224)는
전체적으로 **실패**했습니다. 새 Application 이름을 정직하게 기록한 probe가
native 종료 `-11`과 출력 없음으로 실패했고, 공급된 원본 표시를 유지한 probe만
설정·새 메시·G-code 검사를 통과했습니다. 이 진단을 성공한 workflow로 바꾸어
기록하지 않습니다. 결과에 따라 원본에 실제 있던 지원 표시만 유지하고 수정자와
원본·모델 해시를 따로 기록했습니다. 외부 형식에 Bambu 표시를 만들어 넣지 않습니다.
위의 최종 production CI는 이 진단과 별도로 실제 앱 경로를 통과한 실행입니다.

게시 전 독립 검토에서 다음 실제 반례를 수정하고 회귀 검사를 추가했습니다.

- native 설정의 값 표현과 `project_settings` 식별을 확인하지 않던 경계.
- 보관 원본 누락을 HTTP 500으로 반환하던 경로: 과거 결과를 해제하고 404를 반환.
- 미지원 ZIP 추출 버전이 예외로 빠지던 경로: 부분 원본을 남기지 않고 HTTP 422로 거절.
- 공유 artifact 처리에서 명시적 `null` 해시가 오래된 영수증 없음과 같게 취급되던 회귀.

컨트롤러의 미완료 Promise가 성공 종료로 보이지 않도록 검사 하네스에도 제한을
추가했습니다. 재료·구매 요청의 규칙 분기는 LLM 설정 확인과 호출보다 먼저 실행해
두 모드에서 같은 화면으로 안내합니다. 일반 CAD는 선택한 엔진을 유지하며,
실제 외부/로컬 LLM 서버를 호출한 검증은 아닙니다.

### 산출물 식별과 공개 바이트 재확인

다음은 Actions가 묶은 **외부 ZIP**의 SHA-256이며 내부 wheel 해시와 다릅니다.

| 증거 | Artifact ID | SHA-256 |
|---|---|---|
| 실제 브라우저 | `14116226597` | `e2d3b10740a8f0917646701c5bc861696e8c31ce6b33fcd3eb13984f235742ae` |
| 공통 wheel | `14116265712` | `98574e3216c7c677efd7d76781a7f4c5944826c901862a2ab1956fcfc128f9eb` |
| Ubuntu 설치 증거 | `14115566282` | `5d94ffcfcc06d5f54f0948783b4e398f46dca90498814d9a463f0f6873b8efa5` |
| macOS 설치 증거 | `14115294706` | `39733459837788d2c2dd1fea6689052c10838cf93653a70a280297810cf0307f` |
| Windows 설치 증거 | `14116155744` | `3dad65c95287fae9b53f4ec4529d3e3703a9f2acb8577dbcae1e222fd77c463a` |
| Native 증거 | `14116335184` | `05747097ba27cdc8427cec3e674aaf2dd9dc7034d59a587c450bf7bb6735f2c2` |
| 최종 승격 기록 | `14116201744` | `93a8bacb1cfb3eed215d386c578357c03a9c3022705f097a627033ec39769b45` |

승격은 tag 생성 전과 공개 직전에 같은 성공 run ID·attempt 1·현재 main을 재확인했습니다.
독립 공개 검토는 2026-11-14 13:29:45–13:30:09 UTC에 **67개 검사**를 통과했습니다.
그때 tag와 main 모두 `501a512`였으며 같은 tag의 공개 릴리스는 하나였습니다.
정확히 7개의 서로 다른 자산을 실제 `browser_download_url`에서 인증 헤더나 쿠키 없이
내려받았습니다. wheel·SHA256SUMS·영수증·세 OS 보고서는 검증한 CI 바이트와 정확히
같고, `release-evidence.json`은 소스·wheel·gate·artifact·보고서를 이용한 독립 재구성과
일치합니다. 모든 크기와 해시가 GitHub API 및 승격 보고서와도 맞습니다.
공개 `release-evidence.json`은 3,613바이트,
SHA-256 `2d8c6d46293aa3e21f2f7e67085c2a348fc945312302c53b5c11d5332fd0151d`입니다.

이 근거가 확인하는 범위는 **로컬 단일 사용자 Python 패키지와 합성 단일 필라멘트
설정의 고정 Linux native 경로**입니다. GUI에서 저장한 실제 사용자 프로젝트,
제조사 프리셋, 다른 Studio 버전·native 운영체제, 사용자 장비, 실물 출력, 실시간
외부 카탈로그·쇼핑·LLM과 공개 웹서비스는 별도 검증이 필요합니다. 실제 출력 상태는
`printer_status: not_checked`, `print_status: not_started`로 남습니다.

## 2026-11-14 v0.3 전체 작업 복원과 공개 릴리스

**[v0.3.0](https://github.com/uulab-official/3d-printer-agent/releases/tag/v0.3.0)**을
2026-11-14 12:38:19 UTC에 공개했습니다. 릴리스와 tag의 소스는
[`18e0af01a92e6204116836fc9cb8e09089340211`](https://github.com/uulab-official/3d-printer-agent/commit/18e0af01a92e6204116836fc9cb8e09089340211)이며,
아래 세 workflow가 모두 이 커밋의 첫 번째 실행에서 성공한 뒤
[승격 실행 43595774058](https://github.com/uulab-official/3d-printer-agent/actions/runs/43595774058)이
검사한 원본 wheel을 다시 빌드하지 않고 게시했습니다. 이 검증 기록을 추가하는
후속 커밋은 문서만 변경하며 릴리스 tag와 앱 파일을 바꾸지 않습니다.

| 실제 CI | 최종 결과 |
|---|---|
| [일반 CI 43595546992](https://github.com/uulab-official/3d-printer-agent/actions/runs/43595546992) | Python 406개, JavaScript 컨트롤러 122개, 실제 Chromium 34개 통과 |
| 실제 브라우저 세부 결과 | 데스크톱 17개·모바일 화면 크기 17개; 실패·flaky·건너뜀 0개, 각 시나리오 한 번에 통과 |
| [설치 패키지 CI 43595547010](https://github.com/uulab-official/3d-printer-agent/actions/runs/43595547010) | 동일 wheel의 Ubuntu·macOS·Windows 설치, 각 133 / 133개 통과 |
| [Native Bambu CI 43595546864](https://github.com/uulab-official/3d-printer-agent/actions/runs/43595546864) | 실제 Studio `02.09.01.70`으로 기존 두 합성 fixture 슬라이싱 성공 |
| 일반 패키지 검사 | wheel 빌드·설치·소스 폴더 밖 실행·UI 자산·JavaScript 문법 통과 |
| 공개 릴리스 | `draft: false`, `prerelease: false`; 정확한 소스 tag와 자산 7개 확인 |

최종 로컬 Python 검사도 406개를 통과했습니다. 로컬 상태 회귀 122개와 별도
가상환경의 설치·복원 검사 133개도 통과했습니다. 해당 로컬 환경은 기존 CAD
의존성을 사용했으며 새 CI 운영체제 환경의 의존성 설치 결과와 구분합니다.
로컬 Chromium IPC와 native 실행 제약은 다시 시도하거나 우회하지 않았습니다.

### 같은 배포 파일의 세 운영체제 백업·복원

**배포 wheel:** `3d_printer_agent_local-0.3.0-py3-none-any.whl`, 153,564바이트,
SHA-256 `c19f456dea74dfa47dedeeb4726c67c2556ce6655c1a1aed72ff8a2e3bbcb35d`.
모든 설치 보고서가 같은 wheel·영수증과 앱 0.3.0·CadQuery 2.7.0을 기록합니다.
wheel의 앱 파일 20개는 정확한 소스 커밋과 일치합니다.

내려받은 최종 패키지 산출물은 별도 독립 검사 **435개**를 통과했습니다.
GitHub 실행·산출물 출처, 압축 파일 크기·해시·CRC, wheel의 소스와 세 OS 보고서,
원본·백업·복원된 자료와 다운로드 근거를 다시 비교했습니다. 이전 성공 커밋의
패키지와 최종 배포 wheel은 해시가 다르므로 섞어서 계산하지 않았습니다.

| Runner | 실제 플랫폼 | Python | 설치·CAD·HTTP·저장·복원 |
|---|---|---|---|
| Ubuntu 24.04 | Linux `x86_64` | 3.12.16 | 133 / 133 통과 |
| macOS 15 | Darwin 24.6.0 `arm64` | 3.12.10 | 133 / 133 통과 |
| Windows 2025 | Windows 2025Server `AMD64` | 3.12.10 | 133 / 133 통과 |

각 운영체제에서 실제 서버와 CAD를 실행한 뒤, 실행 중인 자료의 백업 거절 → 서버
종료 → CLI 백업·검사 → 한글·공백이 있는 새 폴더 복원 → 복원된 서버 실행을
검사했습니다. 원본 파일 22개의 해시가 복원 후 서버 시작 전의 파일과 모두
일치합니다. 정상 CAD 세 작업, 중단된 작업과 부분 파일, 두 SQLite 저장소,
필라멘트 원본과 끝의 공백 두 개를 포함한 미완성 JSON을 보존했습니다.

이미 존재하는 목적지와 잘린 백업은 거절했고, 원본 파일은 그대로 유지됐습니다.
복원된 서버의 세 모델 다운로드는 실제 HTTP 응답 바이트를 해시로 비교했습니다.
그 응답 본문을 별도 산출물로 다시 보관하지 않았으므로 다운로드 재검증은 커밋된
qualification 스크립트의 실제 검사·보고서·서버 로그를 근거로 합니다. 원본 다운로드
파일, 백업 ZIP과 복원 전후 파일 해시는 별도로 보관된 산출물에서 확인합니다.
후속 변조 거절 검사는 복원본 하나에만 적용하며 원본과 백업을 바꾸지 않았습니다.

### 구매 입력과 실제 브라우저

새 흐름은 실제 비교 API의 응답을 지연하고 처리 중인 입력·외부 통화 선택이 잠긴
상태와 일치하는 결과를 확인합니다. 완료 후 입력을 바꾸면 이전 결과를 해제하고,
명시적인 합성 HTTP 503 뒤에는 사용자가 다시 비교해야 복구됩니다. 배송비 미입력과
0원을 구분하는 기존 계산도 유지합니다. 처음 조사한 프로그램 방식의 DOM 편집은
실제 잠긴 폼의 사용자 조작과 구분하며, 일반 사용자가 처리 중인 폼을 수정할 수
있었다고 주장하지 않습니다.

종료 보호 검사는 취소 가능한 `beforeunload` 이벤트의 처리 여부를 확인합니다.
브라우저의 실제 종료 확인 창이나 자동 초안 저장을 검증한 것은 아닙니다.
백업 안내는 저장 위치 영역 안에 접힌 도움말로 제공하며, 전체 작업 백업과 모델별
ZIP, 저장하지 않은 브라우저 입력의 차이를 설명합니다.

최종 브라우저 산출물의 독립 확인 **97개**에서 정확한 커밋·34개 시나리오의
첫 실행 성공, 비교 요청·응답, 배송비와 단가 계산을 다시 대조했습니다. 구매 편집·
재시도와 저장 위치·복구 영역의 구성 요소 캡처를 데스크톱·모바일 각 세 장씩
확인했습니다. 모바일 구매 캡처에서는 포커스된 본문 건너뛰기 링크와 고정 헤더가
카드 상단 일부에 겹치며, 가로 스크롤 표의 오른쪽 배송비·단가 열은 현재 캡처
밖에 있습니다. 주요 비교 버튼·통화·가격 입력은 보이지만 모든 영역이 가림 없이
담겼다고 주장하지 않습니다. 저장 경로와 접힌 백업 도움말 제목은 두 화면에서
확인했습니다. 펼친 도움말·링크 클릭·전체 페이지·실물 휴대폰 검증은 포함하지 않습니다.

### 실제 실패와 독립 검토에서 수정한 항목

최초 기능 커밋 `e15030fb7526ac2e75542be9d94579a1c2007291`의
[설치 실행 43594078275](https://github.com/uulab-official/3d-printer-agent/actions/runs/43594078275)는
Linux·macOS에서 성공하고 Windows 백업 생성에서 실패했습니다. Windows의 캐시된
디렉터리 정보, 경로와 열린 파일의 생성 시각·실행 권한 표현 차이가 정상 파일을
변경된 것으로 판단하는 원인이었습니다. `7c70cb6f0ce0d746150e486a2ed9196604950002`에서
같은 의미의 파일 식별 정보를 비교하도록 수정했고, 이후 세 OS에서 각각 133개를
통과했습니다. 읽는 도중의 실제 변경을 거절하는 별도 검사도 유지합니다.

그 커밋의 세 workflow는 성공했지만
[첫 실제 승격 43595184660](https://github.com/uulab-official/3d-printer-agent/actions/runs/43595184660)은
Actions 산출물 다운로드의 HTTP 415로 릴리스 쓰기 전에 중단됐습니다.
Actions의 리다이렉트 요청에는 GitHub JSON, 릴리스 파일 요청에는 binary media type을
명시하도록 수정했습니다. 해당 헤더 차이를 재현하는 회귀 검사와 독립 재검토를
통과한 최종 커밋에서 세 workflow를 다시 실행한 결과가 위 표입니다. 릴리스 관련
파일 변경도 native 검증을 시작하도록 경로 조건을 추가했으며 native job 내용은
그대로 유지했습니다.

독립 코드 검토에서는 WAL 검사 중 원본 보조 파일 변경, 순서·자료형이 다른 SQLite
열 구조 허용, 지원하지 않는 ZIP 버전의 CLI 예외 노출을 재현하고 수정했습니다.
WAL은 임시 복사본에서 커밋된 내용까지 읽고 원본을 보존하며, 시작 전에 지원되는
열 구조를 순서까지 확인합니다. 릴리스 검토에서 발견한 재실행 산출물 이름 충돌과
업로드 중 workflow 실행 차수 변경도 수정하고 실패 반례를 다시 통과시켰습니다.

### Native 회귀와 공개 자산의 확인 범위

실제 Linux Studio에서 원본 STL 큐브와 CadQuery 케이블 정리 3MF가 각각 어댑터
32개·독립 설정 비교 30개·qualification 9개를 통과했습니다. 내려받은 새 native
산출물의 독립 확인 **95개**에서도 소스·공식 입력·출력 ZIP·G-code·설정·해시가
일치했습니다. native 실행 설정과 기존 어댑터는 그대로이며, 같은 소스의 릴리스
검증을 보장하기 위한 workflow 경로 조건만 추가됐습니다.

릴리스 445286167에는 wheel, `SHA256SUMS`, `wheel-receipt.json`,
`release-evidence.json`, 운영체제별 `qualification-*.json` 세 개가 있습니다.
승격 작업은 올린 파일 7개를 각각 다시 내려받아 바이트를 확인한 뒤 공개했습니다.
tag 생성 직전과 공개 직전에 위 세 workflow ID·첫 실행·성공 상태가 유지됨을
다시 확인했습니다. 일부 검사가 끝나기 전의 앞선 완료 이벤트는 실제로 `skipped`를
기록하고 게시하지 않았습니다.

공개 후 별도 검토에서 자산 일곱 개를 인증 없이 다시 내려받고 **31개 독립 확인**을
통과했습니다. 모든 실제 파일의 크기·SHA-256이 공개 API와 승격 보고서에 일치합니다.
wheel·영수증·체크섬·세 플랫폼 보고서는 검사한 패키지 산출물의 원본 바이트와 같고,
릴리스 근거 JSON도 최종 소스·실행·산출물·플랫폼 보고서에서 재구성한 내용과
일치합니다. 같은 tag의 공개 릴리스는 하나이며 중복 자산은 없습니다.

상세 Actions 산출물의 보관 기간은 패키지·승격 보고서 14일, 브라우저·native 7일입니다.
공개 릴리스의 wheel과 보고서 일곱 개는 해당 단기 보관 기간과 별도로 유지됩니다.

이 공개 wheel은 서명된 DMG/MSI나 자동 업데이트 프로그램이 아닙니다. 검증은 로컬
단일 사용자 앱과 합성 단일 필라멘트의 Linux native 경로에 한정합니다. 사용자
PC의 native Studio, 제조사 전체 프리셋, 실제 LLM 연결, MakerWorld·실시간 상품
수집, 공개 다중 사용자 서비스와 실물 프린터 출력은 별도 구현·검증 범위입니다.
설치와 운영은 [RELEASES.md](RELEASES.md), 자료 보존은
[BACKUP_RESTORE.md](BACKUP_RESTORE.md)를 참고하세요.

## 2026-11-14 v0.2 로컬 운영 안정성과 세 운영체제 설치

기능 커밋 [`d6f3797f1299deb211d7d3078ef748dd17abce41`](https://github.com/uulab-official/3d-printer-agent/commit/d6f3797f1299deb211d7d3078ef748dd17abce41)에서
[일반 CI 43587365112](https://github.com/uulab-official/3d-printer-agent/actions/runs/43587365112),
[설치 패키지 CI 43587365076](https://github.com/uulab-official/3d-printer-agent/actions/runs/43587365076),
[native CI 43587365089](https://github.com/uulab-official/3d-printer-agent/actions/runs/43587365089)가
모두 첫 번째 실행에서 성공했습니다. 이어지는 검증 기록 커밋은 문서만 변경합니다.

| 일반 CI 검사 | 실제 결과 |
|---|---|
| Python CAD·API·저장소·설정·어댑터 | 331개 통과 |
| JavaScript 상태 회귀 | 112개 통과 |
| 실제 Chromium | 데스크톱 16개·모바일 화면 크기 16개, 총 32개 통과 |
| 실패·flaky·건너뜀 | 각각 0개; 모든 브라우저 시나리오 한 번에 통과 |
| JavaScript 문법·wheel 빌드·설치·소스 밖 실행·UI 자산 | 모두 통과 |

로컬에서도 전체 Python 331개, 상태 회귀 112개, 문법·diff 검사를 통과했습니다.
별도 가상환경에 최종 wheel을 설치하고 소스 폴더 밖에서 실제 서버를 실행한 검사는
110개를 통과했습니다. 이 로컬 가상환경은 기존 의존성을 사용했으며, 아래 CI의
새 운영체제 환경에 의존성을 설치한 결과와 구분합니다. 로컬 wheel은 141,165바이트,
SHA-256 `f435ba123b9c68c506de05f3baf7a058c60774417ac620470db4c142b024cee9`입니다.
앱 파일 19개가 기능 커밋과 바이트 단위로 일치합니다.

### 같은 wheel의 세 운영체제 설치

하나의 Linux 빌드에서 만든 wheel과 영수증을 세 job이 그대로 내려받아 검사했습니다.
세 보고서는 모두 앱 0.2.0, CadQuery 2.7.0과 동일한 wheel 해시를 기록합니다.

| Runner | 관측한 운영체제·아키텍처 | Python | 실제 설치·실행 검사 |
|---|---|---|---|
| Ubuntu 24.04 | Linux `x86_64` | 3.12.16 | 110 / 110 통과 |
| macOS 15 | Darwin 24.6.0 `arm64` | 3.12.10 | 110 / 110 통과 |
| Windows 2025 | Windows 2025Server `AMD64` | 3.12.10 | 110 / 110 통과 |

**검증된 CI wheel:** `3d_printer_agent_local-0.2.0-py3-none-any.whl`, 141,165바이트,
SHA-256 `af771465b681a93a561b91bf522e2adc62bc8f553b49d64efacdabfba491c690`.
세 운영체제의 영수증과 설치 파일이 일치하며, wheel의 앱 파일 19개는 정확한
기능 커밋과도 바이트 단위로 일치했습니다. 로컬 wheel과 CI wheel의 전체 ZIP 해시는
다르므로 서로 같은 산출물로 취급하지 않습니다.

내려받은 패키지 산출물에는 별도 독립 검사 **220개**를 적용했습니다. GitHub의
아카이브 해시·크기, ZIP CRC·경로, wheel 영수증과 실제 소스, 각 운영체제에서 생성한
모델 3종의 STEP·3MF·파일 해시를 다시 읽었습니다. STEP 9개 모두 유효한 단일
솔리드이며, 독립 3MF 좌표 계산으로 다음 치수를 확인했습니다.

| 모델 | 실제 치수 mm | 3MF 꼭짓점 |
|---|---|---:|
| 트레이 | 92 × 60 × 18 | 48 |
| 케이블 받침 | 80 × 18 × 12 | 1,384 |
| 인셋 프레임 | 65 × 65 × 7 | 530 |

트레이의 원본 레시피 폭 90 mm와 생성 폭 92 mm, `width` 하나의 변경 기록,
원본 설계 해시도 일치했습니다. 두 SQLite 저장소와 작업 파일을 직접 읽어
정상 CAD 세 작업과 중단된 작업 하나, 47 mm 입력·부분 파일 보존, 중단 이벤트
한 번, 불완전한 다운로드 부재, 필라멘트 원본·공백까지 포함한 미완성 초안의
복구를 확인했습니다. 실제 서버 로그에는 중복 프로세스의 시작 거절,
이전 세션의 HTTP 403, 변경된 파일·ZIP 다운로드의 HTTP 409가 남았습니다.

설치 검증 스크립트는 Linux/macOS에서 커밋된 LF 바이트와 일치합니다.
Windows의 스크립트 해시는 체크아웃 시 CRLF로 바뀐 동일한 소스 바이트에서
재계산한 값과 일치합니다. 플랫폼 스크립트 해시가 모두 같다고 주장하지 않습니다.

### 실제 브라우저의 중단·복구·이력

새 흐름은 실제 Python 서버를 재시작해 만료된 세션의 HTTP 403을 확인하고,
명시적인 재연결 후 숫자 입력 `-`, 요청 문장, 미완성 필라멘트 JSON을 보존합니다.
서버에서 실제 CAD 생성이 끝난 성공 응답을 지연시킨 상태에서 먼저 재연결하고,
늦은 응답이 현재 화면을 바꾸지 않으며 작업 기록에서 별도로 열 수 있음을 확인합니다.
CAD 생성은 대역으로 바꾸지 않았고, 재연결 중 변경 요청을 자동 재전송하지 않습니다.

다른 흐름은 실제 CAD 하나에 합성 실패 102개·중단 하나·읽을 수 없는 기록 하나를
추가한 뒤 서버를 재시작합니다. 유효 기록 104개, 중단 처리 1개, 읽기 확인 1개가
표시되고 페이지를 이어 읽어 총 105개 중 가장 오래된 실제 CAD를 엽니다.
목록 실패 복구 검사에는 지연한 실제 응답과 명시적인 합성 HTTP 503을 사용합니다.
오래된 실패가 새 목록을 덮지 않으며, 현재 새로고침 실패도 기존 목록을 지우지 않습니다.

새 브라우저 산출물의 독립 검사 **54개**에서 복구된 모델의 실제 3MF 해시와
90 × 60 × 18 mm 치수, 원본 출처, 부분 결과 부재, 이력 복구 기록을 확인했습니다.
브라우저가 저장한 job/manifest JSON 스냅샷은 재직렬화되어 `90.0`을 `90`으로
표현하므로 원본 바이트라고 취급하지 않았습니다. 스냅샷의 값은 원래 작업 파일과
비교하고, 설계 해시는 원래 JSON으로 재계산했으며 manifest 원본은 별도 저장된
바이트 영수증과 대조했습니다. 이 구분 없이 스냅샷에서 해시를 다시 계산하던 초기
검사기의 실패는 해당 검사기만 바로잡았습니다. 제품 코드를 변경한 실패는 아닙니다.
기존 추천·출처·다운로드 흐름에도 새 산출물로 **57개**의 독립 회귀 검사를 적용했습니다.

데스크톱·모바일에서 각각 연결 만료, 재연결, 시작 복구, 모델 교체 확인, 오래된
CAD 카드의 스크린샷을 확인했습니다. 총 10개 구성 요소 이미지에서 주요 버튼과
경로·설명 문구가 잘리지 않았습니다. 긴 저장 경로는 작은 화면에서 줄바꿈됩니다.
전체 페이지 시각 검사, 색상 대비 측정, 실물 휴대폰 검증으로 확대하지 않습니다.

### 검토에서 수정한 결함

첫 로컬 통합 검사에서는 328개 중 기존 API 응답 형식 검사 3개가 실패했습니다.
쿼리 없는 `/api/jobs`는 원래의 `{jobs}` 형식을 유지하도록 복구하고, 페이지를
요청했을 때만 `next_cursor`를 추가했습니다. 이후 전체 331개가 통과했습니다.

독립 코드 검토에서는 재연결 이전의 성공 응답 적용, 새 원본의 무결성 검사 실패
후 이전 슬라이스 노출, 압축 응답 해제 이후에야 적용되던 LLM 본문 제한,
알 수 없는 SQLite 스키마의 잘못된 자동 복구 안내를 재현했습니다. 실패를 재현하는
검사와 수정 후 재검사를 완료했습니다. 저장 위치가 달라지면 이전 결과·저장본
연결을 해제하면서 입력은 유지합니다. 이 과정의 미저장 출력 메모도 원래 작업과
경로를 표시한 별도 영역에 남기고, 다음 모델에 붙이지 않으며 페이지 종료를 보호합니다.
저장 위치 전환의 추가 경우는 컨트롤러 검사와 독립 함수 실행으로 확인했습니다.

### Native Bambu 회귀와 산출물 보관

실제 Studio `02.09.01.70`이 원본 STL 큐브와 커밋된 CadQuery 케이블 정리 3MF를
각각 슬라이싱했습니다. 각 모델은 어댑터 검사 32개, 독립 설정 비교 30개,
추가 qualification 검사 9개를 통과했습니다. 새 native 산출물의 독립 검사
**95개**도 통과했고 정확한 코드·입력·G-code·설정·해시를 대조했습니다.
이는 변경되지 않은 합성 단일 필라멘트의 Linux native 경로에 대한 회귀입니다.
macOS·Windows 앱 설치 성공을 해당 운영체제의 native Studio 실행 성공으로
확대하지 않습니다.

| 산출물 | 다운로드 | ZIP 바이트 | SHA-256 |
|---|---|---:|---|
| 공통 wheel | [14110514663](https://github.com/uulab-official/3d-printer-agent/actions/runs/43587365076/artifacts/14110514663) | 140,277 | `5a1da2047515f92f58cd1f2a7d89c36c483bbc589efab2869a14bd9179ade3c0` |
| Linux 설치 근거 | [14110981063](https://github.com/uulab-official/3d-printer-agent/actions/runs/43587365076/artifacts/14110981063) | 204,537 | `ac74b82179516aa748c2f3768d25a9c60c5f3b5231496df482d07c5ce7b977de` |
| macOS 설치 근거 | [14111265336](https://github.com/uulab-official/3d-printer-agent/actions/runs/43587365076/artifacts/14111265336) | 208,562 | `e078dca7cb9620681fd65c1c162894e436e536ef1c185a1d6dcef301c0a983d1` |
| Windows 설치 근거 | [14110789179](https://github.com/uulab-official/3d-printer-agent/actions/runs/43587365076/artifacts/14110789179) | 204,628 | `5acae017001e0310395df5c86bf5f318ece8cf7e7bdd7227f14192350d05417f` |
| 브라우저 | [14110844254](https://github.com/uulab-official/3d-printer-agent/actions/runs/43587365112/artifacts/14110844254) | 18,876,999 | `6d9001a28be4604cb70f76a9c99119373a47bfd4f5daef7daac74657c1a319df` |
| Native Bambu | [14110594417](https://github.com/uulab-official/3d-printer-agent/actions/runs/43587365089/artifacts/14110594417) | 329,295 | `8e64c17876b2a77c00a292fdf499d9242e83e82c394d81557f8e931818e9c6df` |

표의 해시는 다운로드용 ZIP 전체의 값이며 내부 wheel 파일 해시와 구분합니다.
패키지 산출물은 2026-11-28까지 14일, 브라우저·native 산출물은 2026-11-21까지
7일 보관됩니다. 영구 GitHub Release, 서명된 설치 프로그램, 자동 업데이트,
공개 다중 사용자 서비스 또는 사용자 PC 실측을 완료한 것으로 표시하지 않습니다.
실제 LLM 서버, MakerWorld, 실시간 상품 수집과 실물 프린터·출력도 이 검사의 범위에
포함되지 않습니다. 운영 방법은 [LOCAL_OPERATION.md](LOCAL_OPERATION.md)에 있습니다.

## 2026-11-13 만들거리 추천·원본 설계 기록

기능 커밋 [`b3e21154b06e587959a7118d83150c27fc1bcd83`](https://github.com/uulab-official/3d-printer-agent/commit/b3e21154b06e587959a7118d83150c27fc1bcd83)의
[일반 CI 43425172431](https://github.com/uulab-official/3d-printer-agent/actions/runs/43425172431)가
아래 검사를 모두 통과했습니다. 새 기능은 저장소에서 직접 작성한 시작점 6개를
기존 CAD 템플릿 3종에 연결합니다. 외부 모델 검색 결과나 제조사 추천값을 사용하지
않으며, 공간 필터는 놓을 장소의 바깥 치수를 비교합니다.

| 최종 검사 | 관측 결과 |
|---|---|
| 전체 Python | 255개 통과 |
| JavaScript 상태 회귀 | 81개 통과 |
| 실제 Chromium | 데스크톱 14개·모바일 화면 크기 14개, 총 28개 통과 |
| 실패·flaky·건너뜀 | 최종 브라우저 보고서에서 각각 0개; 모든 시나리오 한 번에 통과 |
| Wheel 빌드·설치·소스 밖 실행·정적 자산 | 모두 통과 |

로컬에서도 Python 255개와 상태 회귀 81개, JavaScript 문법과 diff 공백 검사를
통과했습니다. 시작점 6개를 모두 실제 CadQuery로 생성하고 STEP을 다시 읽어,
요청 치수와 유효한 단일 솔리드를 확인했습니다. 최종 로컬 wheel은 121,397바이트,
SHA-256 `63d0106cb8c37d77ad931e1c50c387a9aa722fdc23aed8640db5aa44e24113fe`이며,
앱 파일 18개가 검사한 소스와 바이트 단위로 일치했습니다. 실제 브라우저는 GitHub
Actions에서 실행했습니다. 기존 로컬 Chromium IPC 제한을 우회하지 않았습니다.

새 브라우저 흐름은 목적·공간 조건 입력 → 시작점 선택 → 치수 수정 → 실제 CAD
생성 → manifest·3MF 다운로드 → 다른 시작점 탐색·교체 취소 → 작업 다시 열기를
확인합니다. 별도 흐름은 미완성 숫자 `-` 보존, 결과 없음, 잘못된 공간 조건 거절,
늦게 도착한 추천 무시, 오류 뒤 복구, 명시적 교체와 일반 문장 계획의 출처 해제를
확인합니다. 복구 검사는 각 화면 크기에서 실제 서버 응답 하나를 지연하고, 별도로
명시한 합성 HTTP 503 응답 하나를 주입합니다. CAD 생성은 대역으로 바꾸지 않았습니다.

독립 코드 검토는 `120.0`처럼 수치가 같은 편집 문자열이 교체 확인을 건너뛰는
문제와, catalog를 새로 받아도 이전 추천을 적용할 수 있는 문제를 재현했습니다.
정확한 입력 문자열 비교와 보존된 추천의 stale 처리를 추가했고, 실패하던 반례가
통과하는 것을 확인했습니다. 취소 시 `120.0`·`0120`을 그대로 보존하며, 갱신 후에는
새 추천을 받아야 적용할 수 있습니다. 별도 재검토에서 두 수정과 사각 외곽·원형
홈을 표현하는 프레임 도식 수정에 남은 차단 문제를 발견하지 못했습니다.

### 브라우저 다운로드와 원본 기록

[최종 브라우저 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43425172431/artifacts/14037750317)은
17,754,986바이트, SHA-256
`e5ce901da1370589db981f0b314c600e31a23f9993723eaa7f9a1cbcff183857`입니다.
ZIP 해시·CRC·경로와 추출 크기를 확인하고, 최종 실행의 62개 멤버를 검사했습니다.
커밋·실행 횟수·추천 응답·다운로드·원본 기록에 대한 독립 확인 57개가 통과했습니다.

추천 카드·상세·생성 결과·빈 결과·교체 확인의 데스크톱 5개와 모바일 화면 크기
5개 캡처를 각각 확인했습니다. 주요 설명과 적용·취소·다운로드 버튼에 잘림이나
겹침은 보이지 않았고, 저장된 원본·변경 치수·CAD 검증·실물 미검증 상태가 구분돼
보였습니다. 모바일 생성 제목에서는 `mm`가 다음 줄로 넘어가며, 모바일 교체 확인
캡처의 상단 안내 일부에는 고정 헤더가 걸쳐 있습니다. 해당 캡처에서도 주요 제목과
확인 버튼은 보입니다. 이들은 구성요소 영역 캡처이며 목적·공간 입력, 펼친 출처
세부 정보, 전체 페이지, 프레임 카드 도식의 실제 렌더링이나 정량적인 색 대비를
검증하지 않습니다. 입력·다운로드·이력 동작은 위 실제 브라우저 흐름으로 확인했습니다.

브라우저가 제출한 조건은 정리 목적, 가로 150·세로 90·높이 30 mm입니다. 응답은
작은 물건 트레이와 세 칸 책상 정리함을 포함하고 더 큰 서랍 트레이는 제외합니다.
선택한 정리함의 원래 가로 150 mm를 152 mm로 바꿔 생성했으며, 저장된 원본 설계는
150 mm를 유지하고 변경 필드에는 `width`만 기록합니다. job과 manifest의 출처가
일치하며, recipe 해시는 Python JSON의 정수·실수 표현을 보존한 원문에서 다시
계산했습니다. JavaScript의 수치 재직렬화로 만든 다른 바이트를 기준으로 삼지 않았습니다.

| 브라우저 다운로드 | manifest 크기 / SHA-256 | 3MF 크기 / SHA-256 |
|---|---|---|
| 데스크톱 | 3,860바이트 / `aee9d88f01fa5f278f958c5b96cfe28c2087990407b358a3b93b5fa02812f0d6` | 1,740바이트 / `8f58225b6ce7d6cd7743b512372ee53f93fcd493e3f6100ecd96469ae7da299d` |
| 모바일 화면 크기 | 3,860바이트 / `d31a59b01240588ff915f9346aaffeaeb3aa21d75c5a5772b2ba4bec49e4917f` | 1,740바이트 / `20e6a6d8afd9e44c2ca85e00806d506351ef4956afc6a53d0e82d0df22ed23b3` |

두 3MF의 바이트 해시가 각 manifest와 일치합니다. 압축 내부 XML을 독립적으로
읽어 mm 단위, 정점 96개와 바깥 치수 **152 × 90 × 30 mm**를 확인했습니다.
원본 recipe 해시는 두 결과 모두
`08d0733bc1f547a38fdad4994f2088eb934fe8e884149a87aaa3429dbea4625c`입니다.
두 추천 응답은 바이트 단위로 같고 SHA-256은
`6540112b1b3e0afc888058fb89a47a6ccf6a05a4c868abd7640a8cb1a9ca34d6`입니다.
두 결과의 원본·변경 내역도 같지만, 별도 작업에서 생성한 manifest와 3MF 파일
자체는 서로 다른 바이트입니다. 생성 성공이나 원본 기록을 공간 적합성·슬라이싱·
실물 출력의 검증으로 취급하지 않습니다.

### 기존 Bambu native 경로의 회귀 확인

같은 기능 커밋의
[native 회귀 CI 43425172549](https://github.com/uulab-official/3d-printer-agent/actions/runs/43425172549)도
Ubuntu 24.04의 실제 Studio `02.09.01.70`으로 성공했습니다. 원본 STL 큐브와
CadQuery cable-comb 3MF는 각각 `sliced`, exit 0, 어댑터 검사 32개·독립 핵심
설정 비교 30개·qualification 검사 9개를 통과했습니다.

| 기존 native 경로 | 출력 3MF | G-code / 이동 명령 |
|---|---:|---:|
| 원본 10 × 10 × 2 mm 큐브 STL | 20,898바이트 | 41,247바이트 / 629줄 |
| 원본 cable-comb 3MF | 100,167바이트 | 454,005바이트 / 14,984줄 |

[최종 native 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43425172549/artifacts/14035652678)은
329,354바이트, SHA-256
`d9a7671c77d249ef56dbaaa5f392ec65388614e38fd00b072d2713fc70035d7f`입니다.
이번 파일에서 ZIP 무결성, 정확한 커밋의 소스·fixture, 원본 형상, 출력 3MF·G-code·
설정 read-back을 대조한 독립 확인 95개가 모두 통과했습니다. 기존 실행의 판정을
새 산출물의 결과로 재사용하지 않았습니다. AppImage 바이너리는 산출물에 없으므로
고정 digest와 이번 CI 다운로드 기록을 대조한 범위입니다.

두 산출물의 GitHub 보관 만료일은 2026-11-20입니다. native 검사는 변경되지 않은
합성 단일 필라멘트 경로의 회귀 증거이며, 추천에서 native 실행까지의 연결이나
사용자·제조사 프리셋, 실제 장비, 다른 운영체제, 실물 출력을 검증한 것은 아닙니다.
프린터 상태는 `not_checked`, 출력 상태는 `not_started`, 시간·중량은 `null`입니다.
이 후속 기록 커밋은 문서만 변경하며 위에서 검사한 앱·테스트·workflow를 유지합니다.

## 2026-11-13 필라멘트 적용 범위·출처 편집

최종 코드 커밋 `c1784c2e06df585016958f07c18717af447b2105`의
[일반 CI 43403222805](https://github.com/uulab-official/3d-printer-agent/actions/runs/43403222805)가
아래 검사를 모두 통과했습니다. 최초 기능 커밋은
`79388aa8f49f2ac9d3078229eeeba6454c7a6a21`이며, 실제 브라우저에서 발견한
표시 문제를 수정한 뒤 최종 커밋에서 전체 검사를 다시 실행했습니다.

| 최종 검사 | 관측 결과 |
|---|---|
| 전체 Python | 229개 통과 |
| JavaScript 상태 회귀 | 61개 통과 |
| 실제 Chromium | 데스크톱 12개·모바일 화면 크기 12개, 총 24개 통과 |
| 실패·flaky·건너뜀 | 최종 브라우저 보고서에서 각각 0개 |
| Wheel 빌드·설치·소스 밖 실행·정적 자산 | 모두 통과 |

로컬에서도 229개 Python 검사와 61개 상태 회귀, JavaScript 문법과 diff 공백
검사를 통과했습니다. 최종 wheel의 앱 파일 17개가 검사한 소스와 바이트 단위로
일치했습니다. 실제 브라우저 실행은 GitHub Actions에서 수행했으며, 기존 로컬
Chromium IPC 제한에 대한 권한 확장이나 우회는 시도하지 않았습니다.

새 브라우저 흐름은 raw 묶음 가져오기 → 적용 범위 7개·출처 4개 입력 → 미적용
입력을 포함한 작업 저장 → 새로고침·다시 열기 → 사용 조건 불일치 확인 → 사용
조건의 명시적 수정 → 검토·보고서 다운로드를 확인합니다. 별도 흐름은 숫자와
근거의 일괄 적용·취소, 미완성 `-`와 음수의 거절, 지원하지 않는 기존 자료형
보존, 출처만 수정한 경우와 적용 범위를 변경한 경우의 검증 상태 차이를 확인합니다.
프로필에 적힌 조건과 현재 사용 조건 8개를 서로 자동 복사하지 않습니다.

[최종 브라우저 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43403222805/artifacts/14026296475)은
16,640,536바이트, SHA-256
`e4ad8757ade4be3264e5e6e64a543edbafa8eb752f63c15cfedc4e27b6090e23`입니다.
ZIP 해시·CRC와 `results.json`의 24/0/0/0 통계를 직접 확인했습니다.

두 새 흐름의 데스크톱·모바일 화면 4개도 확인했습니다. 근거 입력 11개, 별도의
현재 사용 조건, 기존 특수 자료형의 읽기 전용 표시와 변경표가 보였고, 카드 밖으로
내용이 가로로 넘치는 모습은 관찰하지 못했습니다. 전체 페이지 캡처에는 고정
내비게이션과 포커스된 건너뛰기 링크가 일부 내용을 덮은 모습도 포함됩니다.
정지 화면만으로 지속적인 스크롤 가림인지 판정하지 않았으며, 매우 긴 모바일
이미지의 축소 표시만으로 작은 보조문구의 세부 대비까지 검증한 것은 아닙니다.
실제 입력·저장·다운로드 동작은 위 브라우저 흐름에서 별도로 통과했습니다.

다운로드 보고서 4개에 대한 독립 확인 84개를 통과했습니다. 원본·편집본의 모든
canonical JSON 해시를 다시 계산했고, 커밋된 helper로 707바이트 묶음과
244바이트 멤버를 재구성하여 `origin`의 바이트 해시도 대조했습니다. 원래 raw
프로필·부모 문서·검증 주장·알 수 없는 필드와 자료형은 보존됐습니다. raw 입력의
편집본에만 근거 envelope가 추가되며, 설정값 변경과 근거 변경은 별도로 기록됩니다.

| 다운로드 보고서 | 각 파일 크기 | SHA-256 |
|---|---:|---|
| 적용 범위·출처 추가 | 17,748바이트 | `0c7798525e9c9df786027d14b374f8e02eeaa257719b7c2d7bac2e988c4dbbfc` |
| 적용 범위 변경·출처 URL 삭제 | 16,465바이트 | `2e4a9c0c5f5ec38d5671d0471d1012c1a35de297771b67bc71f2fe30f9cd1bc1` |

각 보고서의 데스크톱·모바일 결과는 바이트 단위로 같습니다. 첫 보고서에는 정확히
7개 scope·4개 source 추가가 있으며, 실측 검증을 만들지 않습니다. 두 번째에는
재료 적용 범위 변경과 URL 삭제만 기록되고, 기존 설정과 노즐 배열 표현은 그대로입니다.
기존 긍정적 검증 주장은 원본으로 남지만 현재 상태는 `stale`이며, 더 강한 재료
불일치 차단도 유지됩니다. 빈 문자열·`null`·키 삭제를 같은 것으로 취급하지 않습니다.

독립 코드 검토에서 숫자 입력의 `value`가 빈 문자열이어도 `validity.badInput`이
참일 수 있음을 확인했습니다. 이 상태를 삭제로 처리하던 문제를 수정하여, 노즐
근거가 원래 없던 경우에도 잘못된 입력 전체가 적용되지 않도록 했습니다. 최종 실제
브라우저에서도 `-` 입력과 `badInput`을 확인했습니다.

최초 [일반 CI 43401274545](https://github.com/uulab-official/3d-printer-agent/actions/runs/43401274545)는
기존 브라우저 흐름 20개를 통과했으나 새 흐름 4개에서 근거 입력이 보이지 않아
실패했습니다. trace에는 열린 disclosure 안에 채워진 native fieldset DOM과
정상적인 스타일시트가 있었지만 fieldset 내용은 렌더링·접근성 트리에 나타나지
않았습니다. 정확한 브라우저 내부 원인은 확인하지 않았습니다. 이름이 있는
`role=group` 컨테이너와 보이는 제목으로 교체하고 실제 입력의 가시성을 검사한
뒤, 최종 CI의 24개가 모두 통과했습니다. 강제 클릭이나 가시성 조작은 사용하지
않았으며 입력 ID·레이블·편집 트랜잭션은 유지했습니다.

같은 최종 코드 커밋의
[native 회귀 CI 43403222786](https://github.com/uulab-official/3d-printer-agent/actions/runs/43403222786)도
Ubuntu 24.04의 실제 Studio `02.09.01.70`으로 성공했습니다. 두 경로 모두
`sliced`, exit 0, 어댑터 검사 32개·독립 핵심 설정 비교 30개·qualification
검사 9개를 통과했습니다.

| 기존 native 경로 | 출력 3MF | G-code / 이동 명령 |
|---|---:|---:|
| 원본 10 × 10 × 2 mm 큐브 STL | 20,944바이트 | 41,300바이트 / 629줄 |
| 원본 cable-comb 3MF | 99,784바이트 | 451,469바이트 / 14,923줄 |

[최종 native 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43403222786/artifacts/14025079194)은
328,732바이트, SHA-256
`ede283e0540f7a6fc3f8f583ce95744cf2f14af464ebec84c1664a4be9ba5002`입니다.
이번 파일의 ZIP 무결성, 커밋된 소스·fixture·독립 기대값, staged 설정·원본 형상,
출력 3MF·G-code·설정 read-back을 대조한 독립 확인 92개를 모두 통과했습니다.
이전 실행의 산출물을 최종 커밋의 결과로 재사용하지 않았습니다. AppImage 바이너리
자체는 산출물에 포함되지 않으므로 고정 digest와 이번 CI 다운로드 기록을 대조한
범위이며, 내려받은 산출물에서 런타임 바이너리를 재해시한 것은 아닙니다.

두 최종 산출물의 GitHub 보관 만료일은 2026-11-20입니다. 설정값은 합성 검사용이며
제조사 추천값이 아닙니다. 입력한 출처는 사용자 주장이고 게시자 인증이나 실측을
뜻하지 않습니다. native 검사는 기존 합성 슬라이싱 경로의 회귀 증거이며 새 근거
편집기를 통한 native 실행, 실제 사용자 장비, macOS/Windows, 실물 출력을 검증한
것은 아닙니다. 프린터 상태는 `not_checked`, 출력 상태는 `not_started`, 시간과
중량은 `null`을 유지했습니다. 이 후속 기록 커밋은 문서만 변경하며 위에서 검사한
앱·테스트·workflow 파일을 유지합니다.

## 2026-11-13 Studio 내보내기 가져오기

직접 작성한 source-derived `.bbsflmt`·`.bbscfg`·`.zip` 입력으로 파서, 로컬 API,
작업 저장과 상속 보고서의 연결을 검사했습니다. 제조사 설정 파일이나 실제 GUI
내보내기 캡처를 테스트 데이터로 사용한 것은 아닙니다.

기능 커밋 `516ff0340e4ce8a0ddb5afe6a70037e269a7c9b2`의
[일반 CI 43380405229](https://github.com/uulab-official/3d-printer-agent/actions/runs/43380405229)가 아래 검사를 통과했습니다.

| 검사 | 관측 결과 |
|---|---|
| 전체 Python | 215개 통과. 새 파서 27개와 API·origin 7개 포함 |
| JavaScript 상태 회귀 | 48개 통과 |
| 실제 Chromium | 데스크톱 10개·모바일 화면 크기 10개, 총 20개 통과 |
| 실패·flaky·건너뜀 | 브라우저 보고서에서 각각 0개 |
| Wheel 빌드·설치·소스 밖 실행·정적 자산 | 모두 통과 |

로컬에서도 전체 Python 215개와 상태 회귀 48개, JavaScript 문법과 diff 공백
검사, wheel 빌드를 통과했습니다. wheel의 새 파서·origin 모듈과 세 UI 파일이
검사한 소스와 바이트 단위로 일치하는지 확인했습니다.

[브라우저 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43380405229/artifacts/14016561607)은
12,334,585바이트, SHA-256
`b6f5d6b079ed3f37d8284577dba4d6a51119255cf082211a9bfa957dffd807e0`입니다.
ZIP 무결성과 `results.json`의 20/0/0/0 통계를 직접 확인했습니다. 저장·다시 열기,
혼합 묶음, 오류 복구의 데스크톱·모바일 화면 6개를 확인했습니다. 전체 페이지
캡처에는 스크롤 위치에 따른 고정 헤더와 키보드 포커스 표시가 포함되어 있습니다.

두 브라우저의 다운로드 보고서는 각각 13,992바이트이며 바이트 단위로 같습니다.
커밋된 테스트 helper와 원본 fixture로 698바이트 묶음과 244바이트 멤버를 다시
만들어 기록된 바이트 해시와 대조했고, 보고서의 모든 canonical JSON 해시도
독립적으로 재계산했습니다. 원본 215·편집본 220·부모 205 값과 사용 조건이
보존되고, 변경 필드는 `nozzle_temperature` 하나이며, `origin`은 설정 바깥에
남습니다. 이 수치는 합성 검사용이며 필라멘트 권장값이 아닙니다.

독립 코드 검토에서는 잘못된 manifest 종류가 예외를 일으키는 경우와 ZIP에
축소된 크기·부분 CRC를 써서 실제 압축 해제 데이터를 숨기는 경우를 재현했습니다.
종류의 자료형을 먼저 검사하고 완전한 압축 스트림의 종료·실제 크기·CRC를
확인하도록 수정했습니다. 조작한 DEFLATE/STORED 입력이 거절되는 것을 다시
확인했고 회귀 검사에 포함했습니다. 압축 파일을 디스크에 추출하지 않습니다.

묶음·원본 멤버의 바이트 해시는 설정 객체 바깥의 `origin`으로 유지합니다.
미완성 초안, 붙여 넣은 프로필, 중복 원본, 이름 충돌, 늦게 도착한 응답,
실패 시 기존 검토 유지, 저장·재시작·보고서의 출처 보존을 검사했습니다.
이 가져오기 기능의 결과는 native 전체 설정이나 실물 출력 인증을 뜻하지 않습니다.

같은 커밋의 [native 회귀 CI 43380405138](https://github.com/uulab-official/3d-printer-agent/actions/runs/43380405138)도
실제 Studio `02.09.01.70`으로 성공했습니다. 기존 STL 큐브와 CadQuery cable-comb
3MF 경로는 각각 `sliced`, exit 0, 어댑터 검사 32개와 독립 핵심 설정 비교
30개를 통과했습니다. 내려받은 증거의 소스·입력·출력 해시와 raw native 설정을
별도로 대조한 61개 확인도 모두 일치했습니다.

| 기존 native 경로 | 출력 3MF | G-code / 이동 명령 |
|---|---:|---:|
| 원본 10 × 10 × 2 mm 큐브 STL | 20,941바이트 | 41,300바이트 / 629줄 |
| 원본 cable-comb 3MF | 99,742바이트 | 451,456바이트 / 14,929줄 |

[native 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43380405138/artifacts/14015953886)은
328,526바이트, SHA-256
`d722bfa31b6e6c5fa6413be2dbd389548a6415530e4306fb611a6dee63e6a3bf`입니다.
두 산출물의 GitHub 보관 만료일은 2026-11-20입니다. 이 실행은 기존 합성 native
경로의 회귀 검사이며, 새 묶음 가져오기 자체를 native로 실행한 검사는 아닙니다.
프린터 상태는 `not_checked`, 출력 상태는 `not_started`, 시간·중량은 `null`을
유지했습니다. 이후 검증 기록 갱신은 문서만 변경합니다.

## 2026-11-13 실제 Bambu Studio 실행 검증

### 최종 앱·브라우저·패키지 CI

기능 커밋 `b746d0b2f54fc361fa72fc82374ffe2012683096`은 [일반 CI 43375883838](https://github.com/uulab-official/3d-printer-agent/actions/runs/43375883838)와 [native CI 43375883735](https://github.com/uulab-official/3d-printer-agent/actions/runs/43375883735)를 모두 통과했습니다. 이어서 비정상적으로 큰 JSON 정수의 비교 오류를 수정한 커밋 `2e29040597b3f948a7bdb01bf5da34ebaf991a69`도 [최종 일반 CI 43376181601](https://github.com/uulab-official/3d-printer-agent/actions/runs/43376181601)와 아래 최종 native CI를 모두 통과했습니다.

| 최종 검사 | 관측 결과 |
|---|---|
| Python CAD·API·설정·저장·어댑터 | 181개 통과; 이 중 합성 CLI 경계 검사 48개 |
| JavaScript 상태 회귀 | 38개 통과 |
| JavaScript 문법 | 통과 |
| Wheel 빌드·설치, 소스 디렉터리 밖 실행, 정적 자산 포함 | 통과 |
| 실제 Chromium | 14개 통과: 데스크톱 7개, 모바일 화면 크기 7개. 실패·flaky·건너뜀 각 0개 |

기존 실제 CAD 브라우저 흐름에 machine/process/filament 파일 조합, 명시적 플레이트 선택, 원문값·배열 표현 보존, 잘못된 교체 파일의 기존 선택 보존, 편집 취소, native 미설치 상태의 실행 비활성화를 추가했습니다. 첫 기능 CI의 데스크톱·모바일 helper 화면을 확인했으며, 해당 UI·브라우저 테스트 소스가 마지막 코드 커밋에서도 동일함을 확인했습니다. 이 캡처에는 페이지의 고정 헤더/키보드 포커스 표시가 포함되어 있습니다. 최종 CI에서 생성한 두 JSON 묶음도 다시 읽어 시각 검토한 흐름의 입력과 같은지 확인했습니다.

[최종 browser 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43376181601/artifacts/14014068495)은 7,195,193바이트, SHA-256 `6b5f46381eaf9ed7ca7f4b59f690326d70de286b30e715a296bd1d9283acf5cd`이며 2026-11-20까지 보관됩니다. ZIP 해시·무결성과 최종 Playwright 보고서의 14/0/0/0 통계를 직접 확인했습니다. 브라우저 검사는 native 미설치 조건이고, 실제 Studio 실행은 아래 별도 native workflow의 증거입니다. 이후 검증 기록 갱신은 문서만 변경하며 위에서 테스트한 앱·검사·workflow 파일을 유지합니다.

### 최종 native 앱 경로

[최종 native CI 43376181533](https://github.com/uulab-official/3d-printer-agent/actions/runs/43376181533)은 커밋 `2e29040597b3f948a7bdb01bf5da34ebaf991a69`에서 성공했습니다. Ubuntu 24.04, Python 3.12.16, 실제 Bambu Studio `02.09.01.70`으로 공식 입력의 직접 CLI 실행과 아래 두 앱 어댑터 경로를 모두 검사했습니다. 앱의 실제 `prepare_slice` → `execute_slice`를 호출했으며 subprocess 실행 대역을 사용하지 않았습니다.

| 실제 앱 입력 | 출력 3MF | G-code 크기 / 이동 명령 | 검사 결과 |
|---|---:|---:|---|
| 직접 작성한 10 × 10 × 2 mm 큐브 STL | 20,901바이트 | 41,247바이트 / 629줄 | `sliced`, exit 0, 어댑터 검사 32개와 독립 설정 비교 30개 통과 |
| 앱이 만든 원본 `examples/cable_comb/model.3mf` | 100,143바이트 | 454,005바이트 / 14,984줄 | `sliced`, exit 0, 어댑터 검사 32개와 독립 설정 비교 30개 통과 |

출력 SHA-256은 각각 `12ed6e31258ac8a28c4eaa7de3ef0b12fe311ef7f6e464e7df432742faff6b2a`, `182e35ea087b1b78965b6ee285a660bc0d1d3c3075554ca189850f596895fa6a`입니다. 3MF의 ZIP CRC, G-code, 핵심 설정 30개를 내려받은 산출물에서 다시 읽어 비교했습니다. 실행한 어댑터와 검증 스크립트의 해시가 이 커밋의 파일과 같은지도 확인했습니다. 원본 cable-comb 3MF는 저장소의 manifest 해시와 일치합니다.

[최종 native 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43376181533/artifacts/14015120625)은 329,430바이트이고 SHA-256은 `dff8a14862531b9070171f9fd768f68e274d854721dccdbb4551f26c6a054696`입니다. 2026-11-20까지 보관됩니다. 이 값은 해당 실행의 증거이며, 여러 실행 사이의 바이트 동일성을 요구하는 회귀 기준은 아닙니다.

앱 경로에는 명시적으로 작성한 **합성 단일 필라멘트 최소 설정**을 사용했습니다. 실제 제조사 프리셋이나 사용자 내보내기가 아니며, 생략한 항목은 native 기본값에 의존합니다. 실제 장비·재료 호환성, 모든 설정의 완전성, 여러 필라멘트/압출기, 다른 Studio 버전, Windows/macOS, 실물 출력은 이 검사로 검증되지 않습니다. 출력 시간과 무게는 `null`, 프린터 상태는 `not_checked`, 출력 상태는 `not_started`를 유지했습니다. 화면 없는 실행의 GLFW/Wayland 로그도 보존했습니다.

아래는 최종 경로를 확보하는 과정에서 관측한 초기 성공과 실패입니다.

첫 native 조사 실행은 [43374511491](https://github.com/uulab-official/3d-printer-agent/actions/runs/43374511491), 커밋 `d14dce3fbcac3d115f4d11448eac304d00fe38e0`에서 성공했습니다. Ubuntu 24.04에 필요한 WebKit/GL 라이브러리를 설치하고 공식 v02.09.01.70 AppImage를 다운로드했습니다. 실행 전 255,822,328바이트와 SHA-256 `668dabb1be53c758189ed6bc89935285dea5e0af46216546b1bafd6882e9aff0`을 확인했습니다. 실제 `--help`가 보고한 버전은 `02.09.01.70`입니다.

공식 CLI 문서의 machine/process/filament 예제 세 파일은 별도 고정 해시로 확인하고 **상속·include·variant·nil 정보를 변경하지 않은 상태**로 사용했습니다. 직접 작성한 10 × 10 × 2 mm 큐브 STL을 네이티브 CLI로 실행한 결과는 다음과 같습니다.

| 확인 항목 | 관측 결과 |
|---|---|
| 프로세스 종료 코드 | 0 |
| 생성된 3MF | 33,207바이트, ZIP 무결성 통과 |
| 3MF SHA-256 | `56c739d8cd3745bdbbfea42d88543360ec64fd518188ecf6b7d255ffdb679820` |
| G-code | `Metadata/plate_1.gcode`, 79,888바이트, 이동 명령 820줄 |
| 프로젝트 설정 | 632개 필드. machine/process/filament 이름이 native settings ID와 일치 |
| 선택한 플레이트 | 요청·출력 모두 `Textured PEI Plate` |

[native 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43374511491/artifacts/14013877818)을 내려받아 입력·출력 해시, ZIP CRC, G-code, 설정 ID와 플레이트를 별도로 대조했습니다. 산출물 ZIP SHA-256은 `9c17bc31889297a6d20eae7481220d3f24c42e28a652370452b98f2c800f6aab`이며 2026-11-20까지 보관됩니다.

이 첫 실행은 CLI 직접 호출의 증거입니다. 앱 어댑터를 통과했다는 의미는 아닙니다. 로그에는 `Invalid T command (T65535)`와 화면 없는 환경의 GLFW/Wayland 오류도 남아 있습니다. G-code 파일 생성과 설정 보존을 관측했으며, 명령의 실물 적합성이나 미리보기 렌더링을 인증하지 않습니다. 공식 예제의 여러 압출기 variant도 그대로 남아 있어 해당 파일을 앱의 해소된 full-config 입력으로 취급하지 않습니다.

로컬 Debian 실행 환경에서는 동일 AppImage의 `--help`가 누락된 `libwebkit2gtk-4.1.so.0` 때문에 종료 코드 127을 반환했습니다. 시스템 패키지를 설치할 권한이 없어 Ubuntu CI에서 실제 native 검증을 수행했습니다. 이 구체적인 설치 실패를 명시적 probe 진단에 표시하는 회귀 검사를 추가했습니다.

### 실제 실행으로 발견한 추가 계약

첫 앱 어댑터 실행 [43375168823](https://github.com/uulab-official/3d-printer-agent/actions/runs/43375168823), 커밋 `d0a67c16d8366ab2fdda14e920893fbaffa64fd6`은 STL·3MF 모두 native 종료 코드 239, 내부 코드 -17로 실패했습니다. 어댑터는 두 결과를 `failed`로 반환하고 출력 파일·해시를 성공 결과로 승격하지 않았습니다. 원인은 합성 machine의 `from: "user"`에 시스템 부모가 없고 process에 명시적 호환 목록이 없었던 것입니다.

고정한 upstream 소스에서 이 동작을 확인했습니다. CLI는 `from: "system"`인 machine에는 `name`을 시스템 이름으로 사용하고, user machine에는 `inherits`를 사용합니다. 새 process의 `compatible_printers`가 해당 이름과 정확히 일치해야 합니다. 이에 따라 현재 지원하는 해소된 루트 구성의 계약을 명시하고, 사용자 machine 계보·누락 또는 불일치한 process 호환 목록을 준비 단계에서 설명과 함께 차단합니다. 사용자 파일의 `from`이나 상속·호환 목록을 자동으로 바꾸지는 않습니다.

별도의 합성 CI fixture에는 명시적인 native 루트 분류와 그 이름을 참조하는 process 호환 목록을 사용합니다. 이 분류는 제조사 출처를 뜻하지 않으며, 실제 provenance는 합성 입력으로 기록합니다. native 기본값에 의존하는 최소 설정이라 실제 장비용 추천 프리셋으로 배포하지 않습니다.

독립 코드 검토에서는 출력 설정의 1,200단계 배열이 재귀 비교에서 오류를 일으키고, 64단계의 비정상 래핑이 정상값으로 비교되는 문제를 재현했습니다. 디코딩한 설정의 컨테이너 깊이를 32로 제한하고 JSON 파서의 재귀 오류도 처리했습니다. 손상된 입력 프로젝트 설정은 준비 전에 차단하며, 손상된 출력 설정은 `needs_review`로 반환합니다. 선택 플레이트의 온도 0이 native에서 미지원 조합을 뜻하는 규칙도 확인해 준비 단계에서 거절하고, 미선택 플레이트의 0은 보존합니다.

그 다음 [실행 43375508617](https://github.com/uulab-official/3d-printer-agent/actions/runs/43375508617)은 두 앱 경로에서 실제 슬라이싱과 어댑터 검사를 통과했으나, 독립 검증기가 네 속도 필드의 native 출력 형식을 문자열 scalar로 예상해 실패했습니다. 고정한 `PrintConfig.cpp`의 네 필드가 `coFloats`인 것과 실제 출력의 단일 요소 배열을 확인한 후, **해당 네 기대값의 표현만** 수정했습니다. 입력 scalar는 유지하고 독립 비교의 strict equality는 완화하지 않았습니다. 최종 native CI는 이 정정과 모든 최신 어댑터 변경을 포함합니다.

마지막 독립 검토에서 401자리 JSON 정수가 숫자 비교 중 `OverflowError`를 일으키는 경우도 재현했습니다. 커밋 `2e29040`은 그 경우를 불일치로 처리해 `needs_review`를 반환하며, 실패를 먼저 확인한 회귀 검사를 추가했습니다.

## 2026-11-13 필라멘트 작업 저장·편집 CI 검증

[GitHub Actions 실행 43371025397](https://github.com/uulab-official/3d-printer-agent/actions/runs/43371025397)은 기능 커밋 `101c87fea6bb27852b24bd3f18b0545c12c06915`에서 전체 성공했습니다.

이후 원본·편집본 각각의 용량 제한을 설명하도록 화면 안내 문구 한 곳을 정정했습니다. 해당 커밋 `156fa5abb7c0bbc483656fd923d8e2b931a12a4a`도 [최종 CI 실행 43371431939](https://github.com/uulab-official/3d-printer-agent/actions/runs/43371431939)에서 아래 전체 검사를 같은 개수로 통과했습니다. 이후 검증 기록 갱신은 문서만 변경합니다. 아래의 별도 다운로드·해시·화면 검토는 첫 기능 CI의 산출물을 대상으로 했습니다.

| 검사 | 실제 결과 |
|---|---|
| Python CAD·API·설정·저장·어댑터 | 149개 통과 |
| JavaScript 상태 회귀 | 27개 통과 |
| JavaScript 문법 | 통과 |
| Wheel 빌드·설치, 소스 디렉터리 밖 실행, 정적 파일 포함 | 통과 |
| 실제 Chromium 브라우저 | 14개 통과: 데스크톱 7개, 모바일 화면 크기 7개. 건너뜀·flaky·실패 각 0개 |

새로 추가한 브라우저 흐름은 다음과 같습니다.

1. 긍정적인 검증 주장이 있는 자식·부모 JSON 가져오기 → 사용 조건 입력 → 상속값 검토 → 유량 비율을 자식의 덮어쓰기로 편집 → 원본·편집본·대상·조건 저장 → 새로고침 후 다시 열기 → 이전 결과가 없음을 확인 → 새 검토에서 기존 검증의 재확인 필요 표시 → 보고서 다운로드.
2. 같은 작업에 문법이 완성되지 않은 JSON 문자열 저장 → 새로고침 후 정확한 문자열 복원 → 원본 복원 → 부모 파일 하나 제거 → 누락된 부모 안내 확인.
3. 다른 탭의 저장을 실제 API로 재현 → 오래된 revision의 저장은 409 → 현재 편집 유지 → 별도 복사본 저장 → 복사본의 저장본만 삭제하고 현재 입력과 다른 탭의 저장본은 유지.

각 흐름을 데스크톱과 모바일 화면에서 실행했습니다. 첫 두 흐름은 하나의 연속 테스트에 들어 있으므로 프로젝트당 새 테스트는 2개입니다. API나 CAD 결과를 가짜 응답으로 대체하지 않았습니다.

브라우저가 내려받은 workspace 보고서 2개를 다시 읽었습니다. 부모 원본과 현재 문서가 같고, 원래 자식에는 없던 유량 필드만 편집본에 추가되며, `inherits`와 원래 검증 메타데이터가 보존됨을 확인했습니다. `validation_status`는 `stale`, `can_prepare_profile`은 `false`였고 변경 필드는 정확히 하나였습니다. 원본과 편집본의 모든 canonical SHA-256을 별도로 계산해 보고서와 대조했습니다. 장비 조건 8개도 보존됐습니다.

독립 코드 검토에서 다음 두 문제를 재현하고 수정했습니다.

- 저장본을 여는 중에 선택한 파일이 늦게 읽히면 앞선 열기 응답이 그 파일을 버리는 경쟁 상태. 파일 선택을 시작한 시점부터 새 편집으로 기록해 앞선 열기가 덮어쓰지 못하도록 했습니다.
- 큰 원본의 편집본을 줄인 뒤 다른 파일을 추가하면 원본 합계가 2 MiB를 넘어도 가져오기가 성공하는 문제. 편집본과 보관할 원본의 한도를 각각 검사하고, 실패 시 기존 원본과 초안을 유지합니다. 붙여 넣은 JSON을 원본으로 채택할 때도 같은 제한을 적용합니다.

단위 검사에는 서로 독립적인 SQLite 저장 인스턴스의 동시 수정 경쟁, 오래된 revision의 수정·삭제 거절, 앱 재시작, 미완성 문자열 보존, 숫자 표현 유지, JSON 깊이·크기·안전한 정수 경계, 늦은 저장·열기·파일 읽기 응답, 원본 키 순서만 바뀐 경우의 비교가 포함됩니다.

[browser-evidence 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43371025397/artifacts/14011804738)의 ZIP은 6,253,809바이트이며 SHA-256은 `5e0b1799d4f74c14f61f475fe2a6e93161d9f6769a762161996a51ee6df599ea`입니다. 내려받은 ZIP의 해시·무결성을 확인하고 데스크톱·모바일 화면을 살펴봤습니다. 보관 기한은 2026-11-20입니다.

숫자와 장비는 합성 fixture입니다. 이 실행은 실제 Bambu Studio, 실제 LLM 서버, 실물 프린터·휴대폰 또는 출력 품질을 검증한 것으로 해석하지 않습니다. 필라멘트 저장·편집의 범위는 [작업 안내](FILAMENT_WORKSPACES.md)에 기록했습니다.

## 2026-11-13 필라멘트 가져오기 CI 검증

[GitHub Actions 실행 43351259244](https://github.com/uulab-official/3d-printer-agent/actions/runs/43351259244)은 커밋 `e3b6650a5a6858aab9452a0c2692aad6880dc2f3`에서 전체 성공했습니다.

| 검사 | 실제 결과 |
|---|---|
| Python CAD·API·설정·어댑터·상속 해석 | 116개 통과 |
| JavaScript 상태 회귀 | 10개 통과 |
| JavaScript 문법 | 통과 |
| Wheel 빌드·설치, 소스 디렉터리 밖 실행 | 통과 |
| 실제 Chromium 브라우저 | 10개 통과: 데스크톱 5개, 모바일 화면 크기 5개. 건너뜀·flaky·실패 각 0개 |

기존 CAD 흐름에 다음 두 시나리오를 데스크톱과 모바일에 각각 추가했습니다.

1. 자식 프리셋만 가져오기 → 누락 부모 이름 확인 → 부모 추가 → 자식의 편집값과 부모의 상속값·출처 확인 → 보고서 다운로드 → 원본·편집본·장비 조건 확인 → 입력 변경 시 결과와 다운로드 해제 → 대상별 편집본 유지와 단일 JSON 검토 복귀.
2. 미지원 include 차단 → 잘못된 JSON 파일 추가 → 기존 편집 내용 유지, 이전 결과와 다운로드 해제.

UI는 HTML처럼 보이는 설명 문자열을 실행하지 않고 텍스트로 표시했습니다. 실제 브라우저에서 내려받은 보고서 2개를 별도로 읽어 원래 값과 편집한 값의 보존, 각 제출 문서의 canonical SHA-256 일치를 다시 확인했습니다. 데스크톱·모바일 상속 검토 스크린샷도 확인했습니다.

독립 코드 검토에서는 500단계 배열을 포함한 작은 JSON이 HTTP 500을 반환하는 문제를 재현했습니다. 전체 JSON 중첩을 64단계로 제한한 뒤 profile과 setup 모두 HTTP 422와 설명을 반환하도록 수정했고, 정상 경계와 전체 회귀 검사를 통과했습니다.

[browser-evidence 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43351259244/artifacts/14003094848)은 7일간 보관됩니다. 테스트 설정값은 합성 fixture이며 필라멘트 추천값이 아닙니다. 이 실행은 Bambu Studio와 LLM이 미설정인 조건을 사용했으며 실제 프린터·실물 휴대폰·실제 모델 서버를 검증하지 않았습니다. 지원 범위는 [필라멘트 프리셋 안내](FILAMENT_PRESETS.md)에 기록했습니다.

## 2026-11-12 초기 공개 CI 검증

[GitHub Actions 실행 43152391860](https://github.com/uulab-official/3d-printer-agent/actions/runs/43152391860)은 커밋 `22b7f57acffbc8a4be35a3df5211f85a2f2b22ce`에서 전체 성공했습니다. Ubuntu 24.04, Python 3.12, Node.js 24 환경에 의존성을 새로 설치한 결과입니다.

| 검사 | 실제 결과 |
|---|---|
| Python CAD·API·설정·어댑터 | 90개 통과 |
| JavaScript 상태 회귀 | 5개 통과 |
| JavaScript 문법 | 통과 |
| Wheel 빌드·설치, 소스 디렉터리 밖 실행 | 통과 |
| 실제 Chromium 브라우저 | 6개 통과, 건너뜀 0개, flaky 0개 |

브라우저에서는 데스크톱과 모바일 화면 크기로 각각 다음 세 시나리오를 실행했습니다. API나 CAD 결과를 가짜 응답으로 대체하지 않았습니다.

1. 한국어 요청의 치수 반영 → 실제 CAD와 미리보기·확대 → 3MF 다운로드와 manifest SHA-256 일치 → 사용자 결과 저장·이력 열기 → 템플릿 변경 시 이전 결과 해제.
2. 부족한 필라멘트 정보 표시 → 입력된 상품 비교 → 배송비 미확인 보존 → 가격 입력 변경 시 이전 비교 결과 해제.
3. 성립하지 않는 CAD 요청 거절 → 실패 기록 열기 → 원래 오류 표시와 모델·미리보기 부재 확인.

실제 CAD 미리보기와 모바일 가격 비교 스크린샷도 확인했습니다. [browser-evidence 산출물](https://github.com/uulab-official/3d-printer-agent/actions/runs/43152391860/artifacts/13914517125)은 7일간 보관됩니다. 모바일 검사는 Chromium의 화면 크기 에뮬레이션이며 실물 휴대폰 검증이 아닙니다. Bambu 실행과 LLM 응답의 합성 fixture 범위는 아래와 같고, 실물 프린터에는 연결하지 않았습니다.

이하 기록은 초기 로컬 검증 당시의 결과를 보존한 것입니다. 당시의 88개 Python·4개 UI 검사에 잘못된 LLM 주소와 실패 이력 회귀 검사가 추가되어 위 CI의 90개·5개가 되었습니다.

## 실행 환경

- Linux, Python 3.12.14
- CadQuery 2.7.0, FastAPI 0.141.1, Uvicorn 0.52.1, Pydantic 2.13.4, HTTPX 0.28.1
- Bambu Studio 실행 파일: 발견하지 못함
- LLM 서버: 미설정
- 실물 프린터: 연결·조회·출력하지 않음

## 통과한 자동 검사

`python -m unittest discover -v` → **88개 통과**. 전체 실행 시간은 관측한 한 실행에서 11.039초였습니다. 성능 벤치마크 수치로 일반화하지 않습니다.

| 영역 | 테스트 수 | 실제 확인한 범위 |
|---|---:|---|
| CAD | 12 | 실제 솔리드, 치수·체적, 분할벽·포켓·홈, 닫힌 메시, STL·STEP·3MF 파일, STEP 재읽기, 별도 프로세스에서 생성 소스 재생산 |
| 필라멘트·교정 | 15 | 정확한 조건 일치/불일치, 제품 모호성, 누락값·미해결 상속·실행필드, 비유한 수, 서로 다른 교정의 변경 영향 |
| Bambu 어댑터 | 20 | 설정 정규화·보존, 제한된 argv, 테스트 실행 대역의 출력·실패·타임아웃, ZIP/G-code/read-back 검사 |
| 요청 해석 | 17 | 한국어 cm/mm, 개별 치수 단위, `.8` 숫자, 칸/홈 수, 충돌·미지원 형상, 재료·구매 라우팅, LLM 입력 스키마 |
| LLM 전송 어댑터 | 4 | HTTPX MockTransport로 실제 어댑터 코드의 요청/응답 처리, 제한된 파라미터, 오류 비밀값 노출 방지, 전송 주소 정책 |
| 가격 계산 | 5 | 배송비 포함 kg당 계산, 미확인 배송비, 통화 분리, 비정상 중량·가격 거절 |
| 작업 기록 | 6 | manifest 해시, 파일 허용 목록, 실패 기록, 사용자 보고 분리, 이전 슬라이싱 결과의 잘못된 재노출 방지 |
| API | 9 | 실제 CAD 생성·다운로드·ZIP, 프로필·가격·기록, 요청 출처와 세션, 크기·숫자 제한, 미설정 LLM, 비적용 필드 거절 |

슬라이서와 LLM의 합성 응답 검사는 프로토콜 계약 검증입니다. 실제 Bambu Studio, 실제 LLM 서버 또는 실물 프린터를 검증한 것으로 계산하지 않습니다. 필라멘트 테스트 숫자는 합성 fixture이며 제조사 추천값이 아닙니다.

## 패키지와 실제 HTTP 경로

인터넷에서 의존성을 새로 설치하지 않고 `pip install --no-index --no-deps --no-build-isolation --target ... .`로 패키지를 빌드·설치했습니다. 소스 폴더 밖에서 설치한 모듈로 서버를 시작하고 실제 HTTP 요청으로 아래 경로를 확인했습니다.

- bootstrap과 HTML·CSS·JavaScript 배포 및 응답 정책 헤더
- “14cm × 9cm × 4cm 수납함 3칸” → 실제 CAD 생성 → 파일 SHA-256 일치 → ZIP 다운로드
- 입력이 부족한 프로필의 `needs_input`, 배송비가 미확인인 상품의 단가 미확정
- 작업 이력과 사용자 보고 결과 저장

모든 HTTP 검사가 통과했습니다. 상세 기록은 [HTTP_EVIDENCE.json](HTTP_EVIDENCE.json)에 있습니다. 이는 브라우저 렌더링이나 다른 PC의 의존성 설치를 검증한 결과가 아닙니다.

## 생성한 3D 파일

`examples/`의 세 샘플을 실제로 생성하고 STEP로 다시 읽었습니다. 모두 유효한 단일 솔리드이고 생성 전후 체적이 일치했습니다. 구체적인 치수·파일 크기·해시는 [EXAMPLE_EVIDENCE.json](EXAMPLE_EVIDENCE.json)에 있습니다.

| 샘플 | 치수 mm | CAD 체적 mm³ | 미리보기 삼각형 |
|---|---|---:|---:|
| tray | 120 × 80 × 35 | 55,104.000 | 60 |
| cable_comb | 80 × 18 × 12 | 11,993.290 | 1,332 |
| magnet_frame | 65 × 65 × 7 | 25,278.417 | 516 |

체적은 CAD 솔리드의 기하학적 체적입니다. 인필·벽 설정을 반영한 필라멘트 사용량이나 완제품 무게로 취급하지 않습니다.

## 코드 검토에서 수정한 문제

- 대상 물건 이름이 있는 필라멘트·구매 질문을 제작 요청으로 오해하는 분기를 수정했습니다.
- 새 슬라이싱이 실패했는데 이전 파일이 현재 결과처럼 남는 다운로드 별칭을 해제합니다.
- 원형 수납함·손잡이 등 알려진 미지원 형상을 기본 모델로 축약하지 않도록 확인 경로를 추가했습니다. 템플릿에 적용되지 않는 비기본 파라미터는 거절합니다.
- 개별 치수의 단위, 인셋 깊이, `.8` 표기, 서로 충돌하는 칸 수를 확인합니다.
- LLM의 자유 텍스트가 출력 완료 같은 실행 사실을 선언하지 않도록 사용자 상태 문장은 앱이 생성합니다.

규칙 파서는 제한된 문법입니다. 모든 자연어 제약의 인식을 검증했다는 뜻은 아니며, 생성 전 치수 편집과 기본값 표시를 유지합니다.

## 화면 검증의 제한

한국어 UI, 반응형 CSS, Canvas 3D 미리보기, 생성·다운로드·설정·가격·이력 연결 코드를 구현했습니다. JavaScript 문법과 HTML ID/label/DOM 참조, inline script/style/event-handler 부재를 확인했습니다.

`node tests/test_ui_state.cjs` → **4개 상태 회귀 검사 통과**. 제작안 변경 시 이전 결과 해제, 실행 없는 저장 계획 표시, 슬라이싱 준비 후 다운로드 갱신, 작업 진행 중 다른 모델 생성 잠금을 실제 컨트롤러 함수와 DOM 대역으로 검사했습니다. 이 수치는 위 Python 테스트 88개와 별도로 집계합니다.

앱의 실제 `MeshViewer` 클래스와 세 샘플의 STEP 메시를 별도의 Canvas 래스터라이저에서 실행해 이미지도 확인했습니다. 삼각형의 평균 깊이로 그리던 방식에서 내부 면이 잘못 겹치는 문제를 발견했고, 픽셀별 깊이 버퍼로 수정했습니다. [모델 미리보기 이미지](../examples/model-preview.png)는 이 검사에서 나온 실제 형상입니다. 브라우저의 CSS·이벤트·모바일 성능 검증과는 구분합니다.

초기 로컬 환경의 실제 브라우저 검사는 **완료하지 못했습니다**. Playwright 기본 브라우저가 설치되지 않았고, 사용 가능한 Chromium 실행은 환경의 IPC 소켓 정책으로 차단되었습니다. 권한 확장 요청은 설정된 자동 승인 정책에서 거절되었습니다. 정책을 바꾸거나 우회하지 않았습니다. 이후 공개 저장소의 GitHub Actions에서 실행한 브라우저 검증은 문서 상단에 별도로 기록했습니다.

초기 로컬 검사만으로는 모바일 레이아웃, 실제 픽셀 렌더링, 마우스·터치·키보드 상호작용을 확인할 수 없었습니다. 위 CI에서 확인한 경로 외에, 사용자 PC와 실제 입력 장치에서 추가로 확인할 항목은 다음과 같습니다.

1. 첫 화면의 세 템플릿과 서버 상태 표시.
2. 자연어 제작안에서 치수·기본값을 확인한 뒤 모델 생성.
3. 실제 메시 회전·확대, STL·STEP·3MF·전체 ZIP 다운로드.
4. 빈 필라멘트 JSON이 정보 입력 필요로 표시되는지 확인.
5. 배송비 미확인과 무료 배송을 구분하는 가격 비교.
6. 작업 기록 재열기와 사용자 결과 저장, 작은 화면에서 메뉴·폼 사용.

## 초기 로컬 검사 당시 검증하지 않은 범위

2026-11-12 초기 로컬 검사에서는 Windows/macOS 설치, 다른 Python·CadQuery 버전, 실제 Bambu CLI·프리셋 상속 해석·장비 연결·출력 시작, 실제 LLM 이해 성능, 외부 모델 검색·리믹스, 제조사 출처 인증, 실시간 상품 가격, 실물 맞춤·강도·재료 적합성을 검증하지 않았습니다. 이후 수행한 운영체제 설치와 Linux native Bambu 검사는 위 날짜별 기록에 있으며, 그 결과를 나머지 범위에 확대하지 않습니다.

[BENCHMARKS.md](BENCHMARKS.md)의 30개 사례는 후속 평가 계획이며 위 88개 테스트의 성적과 혼합하지 않습니다.
