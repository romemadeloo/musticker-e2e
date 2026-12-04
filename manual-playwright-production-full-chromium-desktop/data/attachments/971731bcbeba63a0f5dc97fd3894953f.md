# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/checkout/checkout-page.spec.ts >> Checkout page >> redesigned checkout >> MS-CHK-010 일반 배송 promises a delivery window after today and charges the fee the summary shows
- Location: tests/e2e/storefront/checkout/checkout-page.spec.ts:96:5

# Error details

```
Error: Checkout summary has no "포인트 할인" row. Rows present: 소계, 배송비, 쿠폰 할인, 합계.
```

# Page snapshot

```yaml
- generic [ref=e3]:
  - banner [ref=e4]:
    - generic [ref=e5]:
      - generic [ref=e6]:
        - link "Musticker" [ref=e7] [cursor=pointer]:
          - /url: /kr
          - img "musticker logo" [ref=e8]
        - paragraph [ref=e10]:
          - img [ref=e11]
          - text: 안전 결제
      - generic [ref=e13]:
        - link "1899-5529" [ref=e14] [cursor=pointer]:
          - /url: tel:1899-5529
          - img [ref=e15]
          - text: 1899-5529
        - link "info@musticker.com" [ref=e17] [cursor=pointer]:
          - /url: mailto:info@musticker.com
          - img [ref=e18]
          - text: info@musticker.com
  - main [ref=e20]:
    - main [ref=e21]:
      - generic [ref=e22]:
        - generic [ref=e23]:
          - generic [ref=e24]:
            - heading "연락처 정보" [level=2] [ref=e25]
            - generic [ref=e27]:
              - generic [ref=e28]:
                - generic [ref=e29]:
                  - generic [ref=e30]: 이메일 주소 *
                  - button [ref=e32] [cursor=pointer]:
                    - img [ref=e33]
                - generic [ref=e35]:
                  - generic [ref=e36]: 이미 계정이 있으신가요?
                  - button "로그인" [ref=e37] [cursor=pointer]:
                    - generic [ref=e38]: 로그인
              - textbox "이메일 주소를 입력해 주세요." [ref=e40]
          - generic [ref=e41]:
            - heading "배송 정보" [level=2] [ref=e42]
            - generic [ref=e43]:
              - generic [ref=e45]:
                - generic [ref=e48]:
                  - generic [ref=e49]:
                    - generic [ref=e50]:
                      - generic [ref=e52]:
                        - generic [ref=e53]: 성함
                        - generic [ref=e54]: "*"
                      - textbox "성함" [ref=e56]:
                        - /placeholder: 성함을 입력하세요
                    - generic [ref=e57]:
                      - generic [ref=e60]:
                        - generic [ref=e61]: 회사명
                        - generic [ref=e62]: (선택사항)
                      - textbox "회사명 (선택사항)" [ref=e64]:
                        - /placeholder: 회사명을 입력해 주세요
                  - generic [ref=e65]:
                    - generic [ref=e66]:
                      - generic [ref=e68]:
                        - generic [ref=e69]: 전화번호
                        - generic [ref=e70]: "*"
                      - group [ref=e72]:
                        - textbox "Phone number part 1 of 3" [ref=e73]:
                          - /placeholder: "000"
                        - textbox "Phone number part 2 of 3" [ref=e74]:
                          - /placeholder: "0000"
                        - textbox "Phone number part 3 of 3" [ref=e75]:
                          - /placeholder: "0000"
                    - generic [ref=e76]:
                      - generic [ref=e78]:
                        - generic [ref=e79]: 우편번호
                        - generic [ref=e80]: "*"
                      - generic [ref=e81]:
                        - textbox "우편번호" [disabled] [ref=e83]:
                          - /placeholder: 주소 찾기
                        - button "주소 찾기" [ref=e84] [cursor=pointer]:
                          - generic [ref=e85]: 주소 찾기
                    - generic [ref=e86]:
                      - generic [ref=e89]:
                        - generic [ref=e90]: 도로명 주소
                        - generic [ref=e91]: "*"
                        - button [ref=e93] [cursor=pointer]:
                          - img [ref=e94]
                      - generic [ref=e96]:
                        - textbox "도로명 주소" [disabled] [ref=e98]:
                          - /placeholder: 주소 찾기를 이용하면 자동으로 입력됩니다
                        - textbox "상세 주소를 입력해주세요" [ref=e100]
                - generic [ref=e101]:
                  - paragraph [ref=e103]:
                    - text: 배송 요청사항
                    - generic [ref=e104]: (선택사항)
                  - textbox "배송 시 요청사항을 입력해 주세요... ※ 사이즈 변경 등 제작 관련 요청은 배송 메모에서 확인되지 않으므로, 고객센터를 통해 문의해 주세요." [ref=e106]:
                    - /placeholder: "배송 시 요청사항을 입력해 주세요... \n※ 사이즈 변경 등 제작 관련 요청은 배송 메모에서 확인되지 않으므로, 고객센터를 통해 문의해 주세요."
                  - paragraph [ref=e107]: 요청사항은 배송사에 전달되지만, 배송 상황에 따라 반영되지 않을 수 있습니다.
              - generic [ref=e108]:
                - generic [ref=e109]:
                  - generic [ref=e110]: 배송 방법
                  - generic [ref=e111]: "안내 : 오늘 주문 확정 시 도착 예정일입니다."
                - 'button "일반 배송 일반 배송 예상 배송일: 2026년 12월 8일 - 10일 3,000원" [ref=e113] [cursor=pointer]':
                  - img "일반 배송" [ref=e114]
                  - generic [ref=e115]:
                    - generic [ref=e117]: 일반 배송
                    - generic [ref=e118]: "예상 배송일: 2026년 12월 8일 - 10일"
                  - generic [ref=e119]: 3,000원
              - generic [ref=e121]:
                - generic [ref=e122] [cursor=pointer]:
                  - checkbox "위탁배송 이용하기" [ref=e123]
                  - img [ref=e125]
                  - generic [ref=e127]: 위탁배송 이용하기
                - button [ref=e129] [cursor=pointer]:
                  - img [ref=e130]
          - generic [ref=e132]:
            - heading "결제 수단" [level=2] [ref=e133]
            - generic [ref=e136]:
              - generic [ref=e137]:
                - paragraph [ref=e138]: 간편결제
                - generic [ref=e139]:
                  - button "네이버페이 네이버페이 최대 5%적립" [pressed] [ref=e140] [cursor=pointer]:
                    - generic [ref=e141]:
                      - img "네이버페이" [ref=e142]
                      - generic [ref=e143]:
                        - paragraph [ref=e144]: 네이버페이
                        - generic [ref=e146]: 최대 5%적립
                  - button "카카오페이 카카오페이" [ref=e147] [cursor=pointer]:
                    - generic [ref=e148]:
                      - img "카카오페이" [ref=e149]
                      - paragraph [ref=e151]: 카카오페이
                  - button "토스페이 토스페이" [ref=e152] [cursor=pointer]:
                    - generic [ref=e153]:
                      - img "토스페이" [ref=e154]
                      - paragraph [ref=e156]: 토스페이
                  - button "페이코 페이코" [ref=e157] [cursor=pointer]:
                    - generic [ref=e158]:
                      - img "페이코" [ref=e159]
                      - paragraph [ref=e161]: 페이코
              - generic [ref=e162]:
                - paragraph [ref=e163]: 기타 결제
                - generic [ref=e164]:
                  - button "신용카드 신용카드" [ref=e165] [cursor=pointer]:
                    - generic [ref=e166]:
                      - img "신용카드" [ref=e167]
                      - paragraph [ref=e169]: 신용카드
                  - button "실시간 계좌이체 실시간 계좌이체" [ref=e170] [cursor=pointer]:
                    - generic [ref=e171]:
                      - img "실시간 계좌이체" [ref=e172]
                      - paragraph [ref=e174]: 실시간 계좌이체
                  - button "가상계좌 가상계좌" [ref=e175] [cursor=pointer]:
                    - generic [ref=e176]:
                      - img "가상계좌" [ref=e177]
                      - paragraph [ref=e179]: 가상계좌
                  - button "무통장 입금 무통장 입금" [ref=e180] [cursor=pointer]:
                    - generic [ref=e181]:
                      - img "무통장 입금" [ref=e182]
                      - paragraph [ref=e184]: 무통장 입금
        - complementary [ref=e185]:
          - generic [ref=e186]:
            - generic [ref=e187]:
              - generic [ref=e188]: 주문 요약 (1)
              - generic [ref=e189]:
                - button "주문 요약 수정" [ref=e190] [cursor=pointer]:
                  - img [ref=e192]
                - button "주문 요약 인쇄" [disabled] [ref=e194]:
                  - img [ref=e196]
            - generic [ref=e200]:
              - img "illustrations/products/stickers/die-cut.svg" [ref=e202]
              - generic [ref=e203]:
                - generic [ref=e204]:
                  - generic [ref=e205]: 자유형 조각스티커
                  - generic [ref=e206]: 31,200원
                - generic [ref=e207]: 70×70mm | 100개
            - generic [ref=e212]:
              - paragraph [ref=e214]: 쿠폰
              - generic [ref=e215]:
                - generic [ref=e217]:
                  - textbox "쿠폰 코드 입력" [ref=e218]
                  - paragraph [ref=e220] [cursor=pointer]: 선택
                - button "적용" [ref=e221] [cursor=pointer]:
                  - generic [ref=e222]: 적용
            - generic [ref=e223]:
              - generic [ref=e224]:
                - generic [ref=e225]:
                  - img [ref=e227]
                  - generic [ref=e229]:
                    - strong [ref=e230]: 18,800원
                    - text: 만 더 담으면 무료배송
                - progressbar "무료배송 진행률" [ref=e231]
              - generic [ref=e233]:
                - generic [ref=e234]:
                  - generic [ref=e235]: 소계
                  - generic [ref=e236]: 31,200원
                - generic [ref=e237]:
                  - generic [ref=e238]:
                    - generic [ref=e239]: 배송비
                    - button "배송비 정보 보기" [ref=e241] [cursor=pointer]:
                      - img [ref=e242]
                  - generic [ref=e244]: 3,000원
                - generic [ref=e245]:
                  - generic [ref=e246]: 쿠폰 할인
                  - generic [ref=e247]: "-0원"
                - generic [ref=e248]:
                  - generic [ref=e249]: 합계
                  - generic [ref=e250]: 34,200원
              - button "결제하기" [ref=e251] [cursor=pointer]:
                - generic [ref=e252]: 결제하기
              - generic [ref=e253]:
                - text: 결제를 완료하면 당사의
                - link "서비스 이용약관" [ref=e254] [cursor=pointer]:
                  - /url: /kr/terms-of-use
                - text: 및
                - link "개인정보 처리방침" [ref=e255] [cursor=pointer]:
                  - /url: /kr/privacy-policy
                - text: 에 동의하는 것으로 간주됩니다.
    - navigation "네이버 톡톡으로 문의하기" [ref=e256]:
      - link "카카오채널로 문의하기" [ref=e257] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e259]
      - link "네이버 톡톡 으로 문의하기" [ref=e260] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e262]
      - button "이메일로 문의하기" [ref=e263] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e265]
  - contentinfo [ref=e266]:
    - generic [ref=e269]:
      - generic [ref=e270]:
        - generic [ref=e271]:
          - generic [ref=e272]:
            - paragraph [ref=e273]: 제품
            - list [ref=e274]:
              - listitem [ref=e275]:
                - link "스티커" [ref=e276] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e277]:
                - link "롤스티커" [ref=e278] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e279]:
                - link "판스티커" [ref=e280] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e281]:
                - link "홀로그램 스티커" [ref=e282] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e283]:
                - link "글자 커팅 스티커" [ref=e284] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e285]:
            - paragraph [ref=e286]: 주문 안내
            - list [ref=e287]:
              - listitem [ref=e288]:
                - link "주문 방법" [ref=e289] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e290]:
                - link "파일 가이드" [ref=e291] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e292]:
                - link "배송 안내" [ref=e293] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e294]:
                - link "재인쇄ㆍ환불안내" [ref=e295] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e296]:
                - link "자주 묻는 질문" [ref=e297] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e298]:
            - paragraph [ref=e299]: 혜택·지원
            - list [ref=e300]:
              - listitem [ref=e301]:
                - link "학교·공공기관 주문" [ref=e302] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e303]:
                - link "대량주문·기업 견적" [ref=e304] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e305]:
                - link "제휴·파트너십 문의" [ref=e306] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e307]:
            - paragraph [ref=e308]: 회사
            - list [ref=e309]:
              - listitem [ref=e310]:
                - link "브랜드 소개" [ref=e311] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e312]:
                - link "공지사항" [ref=e313] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e314]:
                - link "인재채용" [ref=e315] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e316]:
                - button "고객리뷰" [ref=e317] [cursor=pointer]
        - generic [ref=e318]:
          - generic [ref=e319]:
            - img "musticker logo" [ref=e320]
            - generic [ref=e321]: / 머스티커
          - generic [ref=e322]:
            - paragraph [ref=e323]: 고객센터
            - link "1899-5529" [ref=e324] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e325]:
              - paragraph [ref=e326]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e327]:
                - generic [ref=e328]: 구매 문의
                - link "sales@musticker.com" [ref=e329] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e330]:
            - link "Instagram" [ref=e331] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e333] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e335] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e337]:
        - separator [ref=e338]
        - generic [ref=e339]:
          - generic [ref=e341]:
            - paragraph [ref=e342]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e343]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e344]:
              - link "이용약관" [ref=e345] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e346] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e347] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e348] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e349]: © 2026 GLOPHICS Corp. All rights reserved.
```

# Test source

```ts
  1   | import type { Locator, Page, Request } from '@playwright/test';
  2   | import { expect } from '@playwright/test';
  3   | 
  4   | import { appPath } from '../../fixtures/env.js';
  5   | import { waitForNuxtHydration } from '../../fixtures/hydration.js';
  6   | import { parseWon } from '../../fixtures/money.js';
  7   | import { checkoutCopy, checkoutPaymentMethods } from '../../fixtures/checkout-data.js';
  8   | import type { CheckoutPaymentMethod } from '../../fixtures/checkout-data.js';
  9   | import { currentPath, gotoStorefront } from '../../fixtures/navigation.js';
  10  | import { locateOrHeal } from '../../fixtures/self-heal.js';
  11  | import { checkoutSummaryLabels, checkoutValidationCopy, freeShippingThresholdWon, ko } from '../../fixtures/storefront-data.js';
  12  | 
  13  | function escapeRegExp(value: string): string {
  14  |   return value.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  15  | }
  16  | 
  17  | /**
  18  |  * The order-summary block, as numbers. Discounts are reported as the positive amount deducted, not
  19  |  * as the negative the page renders, so the identity below reads the way the receipt does.
  20  |  */
  21  | export type OrderSummary = {
  22  |   subtotal: number;
  23  |   shippingFee: number;
  24  |   /** Points + coupon discounts combined, as a positive deduction. */
  25  |   discounts: number;
  26  |   total: number;
  27  |   /** Every row in render order, for failure messages and for spotting a new row appearing. */
  28  |   rows: ReadonlyArray<{ label: string; amount: number }>;
  29  | };
  30  | 
  31  | export class CheckoutV2Page {
  32  |   readonly page: Page;
  33  |   readonly payButton: Locator;
  34  | 
  35  |   constructor(page: Page) {
  36  |     this.page = page;
  37  |     this.payButton = page.getByRole('button', { name: ko.payNow });
  38  |   }
  39  | 
  40  |   async goto(): Promise<void> {
  41  |     await gotoStorefront(this.page, appPath('./checkout'));
  42  |     await expect(this.page.locator('body')).toContainText(ko.secureCheckout);
  43  |   }
  44  | 
  45  |   /**
  46  |    * Reads the order summary once the async shipping-cost recalculation has settled.
  47  |    *
  48  |    * The shipping-fee and total rows render as `.ui-skeleton` placeholders while that call is in
  49  |    * flight, so reading immediately yields a partial summary that does not add up. Verified against
  50  |    * the dev storefront on 2026-08-27: 소계 18,700원 + 배송비 3,000원 = 합계 21,700원.
  51  |    */
  52  |   async captureOrderSummary(): Promise<OrderSummary> {
  53  |     const lines = this.page.locator('.checkout-summary-line');
  54  | 
  55  |     await expect(lines.first()).toBeVisible();
  56  |     await expect(this.page.locator('.checkout-summary-line .ui-skeleton')).toHaveCount(0, { timeout: 30_000 });
  57  | 
  58  |     const rows: Array<{ label: string; amount: number }> = [];
  59  |     const lineCount = await lines.count();
  60  | 
  61  |     for (let index = 0; index < lineCount; index += 1) {
  62  |       const line = lines.nth(index);
  63  |       // The 배송비 label carries a tooltip trigger button; its accessible name is not part of the
  64  |       // label's own text, so innerText is still just the label.
  65  |       const label = (await line.locator('.checkout-summary-line-label').innerText()).trim();
  66  |       rows.push({ label, amount: parseWon(await line.locator('.checkout-summary-line-value').innerText()) });
  67  |     }
  68  | 
  69  |     const amountOf = (label: string): number => {
  70  |       const row = rows.find((candidate) => candidate.label === label);
  71  | 
  72  |       if (!row) {
> 73  |         throw new Error(
      |               ^ Error: Checkout summary has no "포인트 할인" row. Rows present: 소계, 배송비, 쿠폰 할인, 합계.
  74  |           `Checkout summary has no "${label}" row. Rows present: ${rows.map((r) => r.label).join(', ')}.`
  75  |         );
  76  |       }
  77  | 
  78  |       return row.amount;
  79  |     };
  80  | 
  81  |     const pointsDiscount = amountOf(checkoutSummaryLabels.pointsDiscount);
  82  |     const couponDiscount = amountOf(checkoutSummaryLabels.couponDiscount);
  83  | 
  84  |     return {
  85  |       subtotal: amountOf(checkoutSummaryLabels.subtotal),
  86  |       shippingFee: amountOf(checkoutSummaryLabels.shipping),
  87  |       // Rendered negative; reported here as the positive deduction.
  88  |       discounts: -(pointsDiscount + couponDiscount),
  89  |       total: amountOf(checkoutSummaryLabels.total),
  90  |       rows
  91  |     };
  92  |   }
  93  | 
  94  |   /**
  95  |    * The receipt has to add up. This is the one assertion that catches a summary which shows plausible
  96  |    * individual figures whose total is wrong -- the failure mode no per-row check can see.
  97  |    */
  98  |   async expectSummaryReconciles(): Promise<OrderSummary> {
  99  |     const summary = await this.captureOrderSummary();
  100 | 
  101 |     expect(
  102 |       summary.subtotal + summary.shippingFee - summary.discounts,
  103 |       `Checkout summary must add up. Rows: ${summary.rows.map((row) => `${row.label}=${row.amount}`).join(', ')}`
  104 |     ).toBe(summary.total);
  105 | 
  106 |     return summary;
  107 |   }
  108 | 
  109 |   /**
  110 |    * Asserts the shipping fee matches the 5만원 이상 무료배송 promise the product pages make: free at or
  111 |    * above the threshold, charged below it.
  112 |    */
  113 |   async expectShippingFeeFollowsThreshold(): Promise<OrderSummary> {
  114 |     const summary = await this.expectSummaryReconciles();
  115 | 
  116 |     if (summary.subtotal >= freeShippingThresholdWon) {
  117 |       expect(
  118 |         summary.shippingFee,
  119 |         `A ${summary.subtotal}원 order is at or above the ${freeShippingThresholdWon}원 free-shipping threshold and must ship free`
  120 |       ).toBe(0);
  121 |     } else {
  122 |       expect(
  123 |         summary.shippingFee,
  124 |         `A ${summary.subtotal}원 order is below the ${freeShippingThresholdWon}원 free-shipping threshold and must be charged shipping`
  125 |       ).toBeGreaterThan(0);
  126 |     }
  127 | 
  128 |     return summary;
  129 |   }
  130 | 
  131 |   async expectCheckoutFormRenders(): Promise<void> {
  132 |     const body = this.page.locator('body');
  133 | 
  134 |     await expect(this.page.getByPlaceholder(ko.checkoutEmailPlaceholder).first()).toBeVisible();
  135 |     await expect(this.page.getByPlaceholder(ko.checkoutNamePlaceholder).first()).toBeVisible();
  136 |     await expect(this.page.getByRole('textbox', { name: ko.checkoutPostalCodeLabel, exact: true })).toBeDisabled();
  137 |     await expect(this.page.getByRole('button', { name: ko.checkoutAddressSearch, exact: true })).toBeVisible();
  138 |     await expect(this.page.getByRole('button', { name: '카카오페이' }).first()).toBeVisible();
  139 |     await expect(this.page.getByRole('button', { name: '신용카드' }).first()).toBeVisible();
  140 |     await expect(body).toContainText(ko.coupon);
  141 |     await expect(this.payButton).toBeVisible();
  142 |   }
  143 | 
  144 |   // No coupon-code input was found on the anonymous checkout page as of 2026-08-11 (only a
  145 |   // static "coupon discount" summary line). This asserts the safer, verified behavior instead:
  146 |   // submitting with required shipping/contact fields blank must not create an order or advance
  147 |   // past the payment step. Require visible native/ARIA validation or the checkout's actual
  148 |   // required-email message; hidden error nodes and an unchanged URL alone cannot prove rejection.
  149 |   async expectBlankSubmissionBlocked(): Promise<void> {
  150 |     const orderMutationRequests: string[] = [];
  151 |     const trackMutation = (request: Request) => {
  152 |       if (request.method() !== 'GET' && /\/sys\/kr\/(?:order|payment|checkout)\//i.test(request.url())) {
  153 |         orderMutationRequests.push(`${request.method()} ${request.url()}`);
  154 |       }
  155 |     };
  156 |     this.page.on('request', trackMutation);
  157 |     try {
  158 |       await waitForNuxtHydration(this.page);
  159 |       await this.payButton.click();
  160 |       const validation = this.page.locator('input:user-invalid:visible, [aria-invalid="true"]:visible')
  161 |         .or(this.page.getByText(checkoutValidationCopy.requiredEmail, { exact: true }).filter({ visible: true }));
  162 |       await expect(validation.first(), 'Blank checkout must expose visible validation').toBeVisible();
  163 |       await expect(this.page).toHaveURL(/\/kr\/checkout\/?$/);
  164 |       await expect(this.payButton).toBeVisible();
  165 |       expect(orderMutationRequests, 'blank submission should not create an order or payment').toEqual([]);
  166 |     } finally {
  167 |       this.page.off('request', trackMutation);
  168 |     }
  169 |   }
  170 | 
  171 |   // Filling the guest email immediately fires a verification-email send and opens a full-page
  172 |   // `.auth-verification-modal` overlay that blocks every other checkout control (including the
  173 |   // payment-method tiles and pay button) until the OTP is entered. Verified live on
```