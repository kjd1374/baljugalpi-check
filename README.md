# 발주갈피 체크

오전에 발주한 상품주문번호와 오후 누적 주문을 대조합니다. 엑셀 수식, 회원 가입, 서버 연결 없이 HTML 파일 하나로 실행됩니다.

[온라인에서 바로 대조](https://baljugalpi.spacev-7383.chatgpt.site/check)　·　[English](https://baljugalpi.spacev-7383.chatgpt.site/check/en)　·　**[무료 HTML 받기](https://github.com/kjd1374/baljugalpi-check/releases/latest/download/baljugalpi-check.html)**　·　[가상 주문으로 더 자세한 대조 과정 보기](https://baljugalpi.spacev-7383.chatgpt.site/?from=board#watch)

## 사용 방법

1. 내려받은 `baljugalpi-check.html`을 PC용 Chrome에서 엽니다.
2. 처음에는 **예시 넣기**와 **번호 대조하기**를 차례로 누릅니다.
3. 실제 업무에 쓸 때는 비우기를 누르고 같은 기간, 같은 판매처의 자료를 준비합니다. 엑셀에서 제목을 뺀 상품주문번호 열만 각각 붙여 넣습니다. 이름과 전화번호, 주소는 필요하지 않습니다.
4. 중복 번호부터 확인합니다. 왼쪽과 오른쪽 목록에서 몇 번째 줄이었는지 결과에 표시됩니다. 빈 줄도 행 번호를 셀 때 포함합니다.

![가상 상품주문번호를 붙여 넣고 중복을 확인한 화면](preview.png)

## 가상 예시로 결과 확인

| 분류 | 고유번호 수 | 뜻 |
|---|---:|---|
| 새 번호 | 2 | 현재 열에만 한 번 나타남 |
| 양쪽에 존재 | 3 | 양쪽 열에 각각 한 번 나타남 |
| 중복 확인 | 1 | 어느 열에서든 두 번 이상 나타남. 예시의 P-0005는 현재 4행과 5행에 있음 |
| 이전에만 존재 | 1 | 이전 열에만 한 번 나타남 |

각 열은 최대 5,000행입니다. 번호에는 글자와 숫자, 구분 기호 `_` `.` `:` `/` `-`를 사용할 수 있습니다. 대소문자와 앞자리 0을 구분합니다. 지수 표기나 이미 손실된 숫자를 복원하지 않습니다.

**새 번호를 바로 발주하면 안 됩니다.** 번호만으로는 수량이나 주소 변경, 취소 여부를 알 수 없습니다. 실제 발주 전에 반드시 원본 주문 상태를 확인하세요.

### 동작 방식

브라우저에서 두 열을 읽고 각 번호의 행 위치를 Map에 기록합니다. 양쪽 전체 행 수에 비례해 대조한 뒤 25개씩 화면에 표시합니다. 외부 라이브러리나 추적 코드가 없고 입력 내용을 서버나 브라우저 저장소에 기록하지 않습니다. 다운로드한 HTML을 텍스트 편집기로 열어 전체 코드를 확인할 수 있습니다.

가게 내부 업무에서 이 파일을 무료로 이용할 수 있습니다. AI를 활용해 제작하고 가상 주문으로 검증했습니다. 공개 이슈에 실제 주문 파일이나 구매자 정보를 올리지 마세요.

### 관련 도구

수량·배송지 변경 검토와 거래처별 발주서가 필요한 경우 [발주갈피 체험판과 가격](https://baljugalpi.spacev-7383.chatgpt.site/?from=board#price)에서 가상 엑셀로 비교할 수 있습니다. 이 저장소의 체크 도구는 별도 구매 없이 작동합니다.

---

**English** — A single-file, offline checker for spreadsheet order-line IDs. It identifies repeated IDs, overlaps and IDs unique to each export. Paste only ID columns, one value per line. Run locally without dependencies. Review quantities and cancellations against the original orders before sending anything.

[Try in English](https://baljugalpi.spacev-7383.chatgpt.site/check/en) or [save the standalone English file](https://github.com/kjd1374/baljugalpi-check/releases/latest/download/baljugalpi-check-en.html). You can use it for free for your store’s internal operations. Each list can contain up to 5,000 rows. There is no account or trial period. Source code is available here for inspection.

## Check the example

Choose **Try example** and **Compare IDs**. You should get seven distinct IDs.

| Group | Example IDs | What to check |
| --- | --- | --- |
| New IDs | `P-0006`, `P-0007` | Check the current order status before including either line. |
| In both | `P-0001`, `P-0002`, `P-0004` | A matching ID can still hide a changed quantity. |
| Duplicates | `P-0005` | Inspect rows 4 and 5 of the current export. |
| Missing now | `P-0003` | Check date filters and cancellations before taking action. |

For a second test, paste only line IDs from one store and date range. Leave out names, addresses and phone numbers. Avoid putting real exports in a public issue.

### Related tool

[Order Recheck](https://baljugalpi.spacev-7383.chatgpt.site/order-recheck) has a worked example with two supplier drafts and a free downloadable Excel review. The optional offline CSV tool starts at US$1 on Toku. The ID checker in this repository stays free.
