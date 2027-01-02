---
title: "AI 에이전트와 Playwright로 E2E 테스트 하네스 만들기"
description: "배송비가 3,000원인데도 무료 배송 테스트가 통과했습니다. QA 시나리오를 Playwright로 실행하고 실패했을 때 AI가 어디까지 고쳐도 되는지 정해 봤습니다."
pubDate: 2027-01-02
tags:
  - testing
  - ai
  - playwright
  - frontend
---

주문 금액에 30,000원을 입력하고 배송비를 계산했다. 화면에는 3,000원이 나왔다. 무료 배송을 확인하는 아래 테스트는 통과했다.

```ts
await expect(fee).toContainText("0원");
```

"3,000원"도 "0원"으로 끝난다.

[지난 글](/sjblog/posts/ai-test-expected-values/)에서는 AI가 배송비 계산 코드를 보고 버그까지 기대값으로 적는 문제를 다뤘다. 이번에는 정책대로 기대값에 0원을 적었다. 그래도 화면에서 그 값을 어떻게 확인하느냐에 따라 버그를 놓친다.

## 시나리오를 쓰는 사람과 테스트를 고치는 에이전트

[하치의 글](https://yozm.wishket.com/magazine/detail/4094/)에는 QA 담당자가 한 명인 팀이 나온다. 개발자가 클로드 코드로 시나리오 초안을 쓰고 QA가 화면을 보며 판정과 메모를 남겼다. QA가 직접 반려 버튼을 눌러 보니 저장하지 않은 코멘트가 경고 없이 사라졌다. QA는 코드만 보고 작성한 시나리오에서 드러나지 않았던 이 문제를 기록했다.

[이효린의 글](https://hyorish03.tistory.com/58)에서는 전담 QA가 없는 팀이 수동으로 확인하던 절차를 Playwright로 옮겼다. 팀에서 자주 쓰는 화면 조작을 헬퍼로 묶고 에이전트가 실행 기록을 읽어 실패 원인을 나누게 했다. 앱이 잘못 동작했다면 에이전트는 테스트 수정을 멈추고 원인을 보고한다.

두 방식을 배송비 예제에 함께 적용해 보자. 사람이 승인한 시나리오를 브라우저에서 반복 실행하고 실패하면 그 근거를 남긴다. 여기에 쓰는 도구와 규칙을 **테스트 하네스**라고 부른다. 아래 예제는 두 팀의 사례를 참고해 새로 만들었다.

## 1. QA가 직접 해 볼 수 있는 시나리오를 쓴다

배송비 정책은 주문 금액이 30,000원 이상이면 무료, 그보다 적으면 3,000원이다. 주문 금액은 양의 정수로 한정한다. 무료일 때 화면에 어떻게 표시할지도 정해야 한다. 이 예제에서는 '무료' 대신 '0원'이라고 표시하기로 한다.

QA가 확인할 절차는 짧다. 주문서의 '주문 금액'에 아래 금액을 입력하고 '배송비 계산'을 누른 뒤 배송비 칸을 확인한다.

```json
[
  { "id": "SHIP-01", "amount": 29999, "expected": "3,000원" },
  { "id": "SHIP-02", "amount": 30000, "expected": "0원" },
  { "id": "SHIP-03", "amount": 30001, "expected": "0원" }
]
```

빈 디렉터리에 이 내용을 `shipping.json`으로 저장한다. QA 기록과 테스트 이름에 같은 ID를 쓴다. 화면 문구가 바뀌어도 SHIP-02로 검색하면 처음 실패한 기록까지 찾을 수 있다.

실제 쇼핑몰에서는 주문 금액을 직접 입력할 수 없다. 이때는 어떤 상품을 몇 개 담고 어떤 쿠폰을 해제해야 정확히 30,000원이 되는지까지 적어 둔다. 배송비 서버가 응답하지 않는 상황처럼 QA가 직접 만들기 어려운 조건은 개발자가 별도 테스트로 확인한다.

## 2. 화면 조작과 기대값을 분리한다

같은 디렉터리에 `checkout.html`을 만든다. 지난 글과 같은 버그를 넣었다. 30,000원을 초과해야 배송비가 0원이다.

```html
<!doctype html>
<meta charset="utf-8">
<section aria-label="주문서">
  <label>주문 금액 <input type="number" id="amount"></label>
  <button type="button">배송비 계산</button>
  배송비 <output aria-label="배송비"></output>
</section>
<script>
  document.querySelector("button").onclick = () => {
    const amount = document.querySelector("#amount").valueAsNumber;
    document.querySelector("output").value =
      amount > 30000 ? "0원" : "3,000원";
  };
</script>
```

Node.js와 npm이 설치된 환경에서 Playwright와 Chromium을 설치한다.

```sh
npm init -y
npm install -D @playwright/test
npx playwright install chromium
```

이제 `shipping.spec.ts`를 작성한다. `checkout` 헬퍼는 금액을 입력하고 버튼을 누르는 방법과 결과를 읽을 위치만 안다. 배송비를 계산하는 조건문은 테스트에 다시 쓰지 않는다.

```ts
import { test, expect, type Page } from "@playwright/test";
import { pathToFileURL } from "node:url";
import cases from "./shipping.json";

function checkout(page: Page) {
  const order = page.getByRole("region", { name: "주문서" });
  return {
    async calculate(amount: number) {
      await order.getByLabel("주문 금액").fill(String(amount));
      await order.getByRole("button", { name: "배송비 계산" }).click();
    },
    fee: order.getByRole("status", { name: "배송비" }),
  };
}

for (const { id, amount, expected } of cases) {
  test(id, async ({ page }) => {
    await page.goto(pathToFileURL("checkout.html").href);
    const { calculate, fee } = checkout(page);
    await calculate(amount);
    await expect(fee).toHaveText(expected);
  });
}
```

화면 아래에 추천 상품의 배송비가 따로 표시되더라도 주문서 안에서만 결과를 찾는다. [Playwright의 로케이터](https://playwright.dev/docs/locators)를 이렇게 좁혀 두면 두 값 중 어느 쪽이 먼저 나오는지에 의존하지 않아도 된다.

이 예제는 브라우저에서 로컬 HTML 파일만 연다. 실제 서비스의 E2E 테스트로 옮길 때는 테스트 계정의 장바구니를 매번 비운 뒤 시나리오에 맞는 상품을 담고 주문서로 이동한다. 이때부터 주문서와 배송비 API가 함께 동작하는지도 확인할 수 있다.

## 3. 실패해야 할 테스트가 실패하는지 확인한다

```sh
npx playwright test shipping.spec.ts --trace retain-on-failure
```

같은 화면에서 마지막 검증 한 줄만 `toContainText(expected)`와 `toHaveText(expected)`로 바꿔 가며 실행했다.

| 주문 금액 | 화면에 나온 배송비 | `toContainText` | `toHaveText` |
| --- | --- | --- | --- |
| 29,999원 | 3,000원 | 통과 | 통과 |
| 30,000원 | 3,000원 | 통과 | 실패 |
| 30,001원 | 0원 | 통과 | 통과 |

`toHaveText(expected)`는 배송비 칸의 텍스트 전체를 비교한다. SHIP-02가 실패하면 터미널에 나온 `npx playwright show-trace …` 명령을 실행한다. [Trace Viewer](https://playwright.dev/docs/trace-viewer)에서 버튼을 누르기 직전에 입력한 금액을 확인한다. 버튼을 누른 뒤에는 주문서에 배송비가 얼마로 표시됐는지 본다.

에이전트에게 세 테스트를 모두 통과시키라고만 하면 어떻게 될까? 배송비 계산은 그대로 두고 검증을 부분 일치로 바꾸기만 해도 지시를 지킨 셈이다.

## 4. 에이전트가 수정할 범위를 정한다

에이전트가 읽는 프로젝트 지침에 아래 규칙을 넣는다. 같은 실패를 두고 끝없이 수정을 반복하지 않도록 재실행 횟수도 정해 둔다.

```text
shipping.json을 읽고 ID마다 테스트를 하나씩 만든다.
checkout 헬퍼를 재사용하고 배송비 칸의 전체 문구를 비교한다.
shipping.json과 앱 코드는 수정하지 않는다.

테스트를 실행하고 실패하면 로그와 trace를 확인한다.
- 의도한 UI 변경을 PR에서 확인했거나 테스트가 엉뚱한 요소를
  찾았다면 헬퍼를 고친다. 같은 테스트를 다시 실행한다.
- 앱이 정책과 다르거나 환경 문제로 실행할 수 없으면 멈춘다.
- 원인을 구분할 수 없어도 멈춘다. 추측으로 기대값을 바꾸지 않는다.

검증을 완화하거나 테스트를 건너뛰지 않는다.
수정 후 재실행은 최대 3회로 제한한다.
실패 보고에 ID, 재현 절차, 기대값, 실제값, trace 경로를 남긴다.
```

예를 들어 버튼 이름을 '배송비 확인'으로 바꾸기로 한 PR이라면 헬퍼의 버튼 이름을 고치면 된다. SHIP-02는 버튼을 제대로 눌렀고 주문서에 3,000원이 찍혔다. 이 경우에는 테스트를 그대로 두고 개발자가 앱의 `>`를 `>=`로 고친다. 다시 실행하면 세 건 모두 통과한다.

공통 헬퍼를 수정했다면 처음 실패한 항목이 통과한 뒤 그 헬퍼를 쓰는 테스트도 모두 돌린다.

## 5. CI 결과와 QA 기록을 같은 ID로 연결한다

이효린의 팀은 PR에 `e2e` 또는 `release` 라벨을 붙이면 테스트를 돌리고 결과를 팀 메신저로 보냈다. 라벨을 붙인 뒤 수정 커밋을 올릴 때도 다시 실행하려면 GitHub Actions의 [pull_request 이벤트](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)에 `synchronize`를 포함한다.

예제 디렉터리가 저장소 루트라면 `package-lock.json`도 커밋하고 `.github/workflows/e2e.yml`을 다음과 같이 작성한다.

```yaml
name: E2E
on:
  pull_request:
    types: [labeled, synchronize, reopened, opened]

permissions:
  contents: read

jobs:
  shipping:
    if: >-
      contains(github.event.pull_request.labels.*.name, 'e2e') ||
      contains(github.event.pull_request.labels.*.name, 'release')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 22
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test shipping.spec.ts --trace retain-on-failure
      - uses: actions/upload-artifact@v5
        if: failure()
        with:
          name: shipping-traces
          path: test-results/**/trace.zip
          retention-days: 7
```

이 설정으로 CI에서 실행하는 것은 Playwright 테스트다. 에이전트가 코드를 고치는 작업은 로컬에서 진행한다. 테스트가 실패하면 GitHub Actions에서 trace를 내려받을 수 있다. QA가 확인한 내역은 별도로 쌓는다. 예를 들어 SHIP-02를 고쳤을 때 기록은 아래처럼 남는다.

| 시각 | ID | 기록 |
| --- | --- | --- |
| 10시 12분 | SHIP-02 | QA 실패. 30,000원 주문에 배송비 3,000원 표시 |
| 11시 03분 | SHIP-02 | 수정한 주문서를 테스트 서버에 배포 |
| 11시 20분 | SHIP-02 | QA 통과. 같은 주문에 배송비 0원 표시 |

하치의 팀은 코드가 합쳐지면 바로 테스트 서버에 반영돼 PR을 병합한 시각을 기준으로 삼았다. 첫 회차에 72개 항목을 확인했고 두 번째에는 변경 표시가 붙은 25개를 다시 봤다.

배포가 따로 있다면 먼저 어떤 변경이 해당 항목에 영향을 줬는지 살펴본다. 그 변경이 **테스트 서버에 배포된 시각**과 **QA가 마지막으로 확인한 시각**을 비교한다. 위 기록에서는 11시 03분부터 SHIP-02를 재확인 목록에 올린다. CI가 통과해도 표시는 남겨 둔다. 11시 20분에 QA가 확인한 뒤에야 목록에서 뺀다.

## 자동화한 뒤에도 남는 질문

주문서에 배송비가 0원으로 표시되면 SHIP-02는 통과한다. 그런데 결제 직전에 쿠폰을 적용해 주문 금액이 29,000원으로 내려가면 배송비는 얼마여야 할까?

처음에 적은 정책만으로는 쿠폰 적용 전후 어느 금액을 기준으로 삼는지 알 수 없다. QA가 이 경우를 발견하면 질문을 남긴다. 정책 담당자가 기준을 정한 뒤에야 SHIP-04의 기대값을 적고 같은 하네스에 추가할 수 있다.
