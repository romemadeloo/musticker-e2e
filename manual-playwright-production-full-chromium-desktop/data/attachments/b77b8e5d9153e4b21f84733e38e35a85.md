# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/checkout/checkout-page.spec.ts >> Checkout page >> redesigned checkout >> MS-CHK-007 payment options are a single choice that starts on Npay
- Location: tests/e2e/storefront/checkout/checkout-page.spec.ts:66:5

# Error details

```
Error: expect(locator).toHaveCount(expected) failed

Locator:  getByRole('heading', { name: '결제 수단' }).locator('..').getByRole('button')
Expected: 8
Received: 9
Timeout:  10000ms

Call log:
  - Expect "toHaveCount" with timeout 10000ms
  - waiting for getByRole('heading', { name: '결제 수단' }).locator('..').getByRole('button')
    3 × locator resolved to 0 elements
      - unexpected value "0"
    11 × locator resolved to 9 elements
       - unexpected value "9"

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
                - 'button "일반 배송 일반 배송 예상 배송일: 2026년 12월 21일 - 23일 3,000원" [ref=e113] [cursor=pointer]':
                  - img "일반 배송" [ref=e114]
                  - generic [ref=e115]:
                    - generic [ref=e117]: 일반 배송
                    - generic [ref=e118]: "예상 배송일: 2026년 12월 21일 - 23일"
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
                  - button "Apple Pay Apple Pay" [ref=e162] [cursor=pointer]:
                    - generic [ref=e163]:
                      - img "Apple Pay" [ref=e164]
                      - paragraph [ref=e166]: Apple Pay
              - generic [ref=e167]:
                - paragraph [ref=e168]: 기타 결제
                - generic [ref=e169]:
                  - button "신용카드 신용카드" [ref=e170] [cursor=pointer]:
                    - generic [ref=e171]:
                      - img "신용카드" [ref=e172]
                      - paragraph [ref=e174]: 신용카드
                  - button "실시간 계좌이체 실시간 계좌이체" [ref=e175] [cursor=pointer]:
                    - generic [ref=e176]:
                      - img "실시간 계좌이체" [ref=e177]
                      - paragraph [ref=e179]: 실시간 계좌이체
                  - button "가상계좌 가상계좌" [ref=e180] [cursor=pointer]:
                    - generic [ref=e181]:
                      - img "가상계좌" [ref=e182]
                      - paragraph [ref=e184]: 가상계좌
                  - button "무통장 입금 무통장 입금" [ref=e185] [cursor=pointer]:
                    - generic [ref=e186]:
                      - img "무통장 입금" [ref=e187]
                      - paragraph [ref=e189]: 무통장 입금
        - complementary [ref=e190]:
          - generic [ref=e191]:
            - generic [ref=e192]:
              - generic [ref=e193]: 주문 요약 (1)
              - generic [ref=e194]:
                - button "주문 요약 수정" [ref=e195] [cursor=pointer]:
                  - img [ref=e197]
                - button "주문 요약 인쇄" [disabled] [ref=e199]:
                  - img [ref=e201]
            - generic [ref=e205]:
              - img "자유형 조각스티커" [ref=e207]
              - generic [ref=e208]:
                - generic [ref=e209]:
                  - generic [ref=e210]: 자유형 조각스티커
                  - generic [ref=e211]: 31,200원
                - generic [ref=e212]: 70×70mm | 100개
            - generic [ref=e217]:
              - paragraph [ref=e219]: 쿠폰
              - generic [ref=e220]:
                - generic [ref=e222]:
                  - textbox "쿠폰 코드 입력" [ref=e223]
                  - paragraph [ref=e225] [cursor=pointer]: 선택
                - button "적용" [ref=e226] [cursor=pointer]:
                  - generic [ref=e227]: 적용
            - generic [ref=e228]:
              - generic [ref=e229]:
                - generic [ref=e230]:
                  - img [ref=e232]
                  - generic [ref=e234]:
                    - strong [ref=e235]: 18,800원
                    - text: 만 더 담으면 무료배송
                - progressbar "무료배송 진행률" [ref=e236]
              - generic [ref=e238]:
                - generic [ref=e239]:
                  - generic [ref=e240]: 소계
                  - generic [ref=e241]: 31,200원
                - generic [ref=e242]:
                  - generic [ref=e243]:
                    - generic [ref=e244]: 배송비
                    - button "배송비 정보 보기" [ref=e246] [cursor=pointer]:
                      - img [ref=e247]
                  - generic [ref=e249]: 3,000원
                - generic [ref=e250]:
                  - generic [ref=e251]: 쿠폰 할인
                  - generic [ref=e252]: "-0원"
                - generic [ref=e253]:
                  - generic [ref=e254]: 합계
                  - generic [ref=e255]: 34,200원
              - button "결제하기" [ref=e256] [cursor=pointer]:
                - generic [ref=e257]: 결제하기
              - generic [ref=e258]:
                - text: 결제를 완료하면 당사의
                - link "서비스 이용약관" [ref=e259] [cursor=pointer]:
                  - /url: /kr/terms-of-use
                - text: 및
                - link "개인정보 처리방침" [ref=e260] [cursor=pointer]:
                  - /url: /kr/privacy-policy
                - text: 에 동의하는 것으로 간주됩니다.
    - navigation "네이버 톡톡으로 문의하기" [ref=e261]:
      - link "카카오채널로 문의하기" [ref=e262] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e264]
      - link "네이버 톡톡 으로 문의하기" [ref=e265] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e267]
      - button "이메일로 문의하기" [ref=e268] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e270]
  - contentinfo [ref=e271]:
    - generic [ref=e274]:
      - generic [ref=e275]:
        - generic [ref=e276]:
          - generic [ref=e277]:
            - paragraph [ref=e278]: 제품
            - list [ref=e279]:
              - listitem [ref=e280]:
                - link "스티커" [ref=e281] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e282]:
                - link "롤스티커" [ref=e283] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e284]:
                - link "판스티커" [ref=e285] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e286]:
                - link "홀로그램 스티커" [ref=e287] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e288]:
                - link "글자 커팅 스티커" [ref=e289] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e290]:
            - paragraph [ref=e291]: 주문 안내
            - list [ref=e292]:
              - listitem [ref=e293]:
                - link "주문 방법" [ref=e294] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e295]:
                - link "파일 가이드" [ref=e296] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e297]:
                - link "배송 안내" [ref=e298] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e299]:
                - link "재인쇄ㆍ환불안내" [ref=e300] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e301]:
                - link "자주 묻는 질문" [ref=e302] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e303]:
            - paragraph [ref=e304]: 혜택·지원
            - list [ref=e305]:
              - listitem [ref=e306]:
                - link "학교·공공기관 주문" [ref=e307] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e308]:
                - link "대량주문·기업 견적" [ref=e309] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e310]:
                - link "제휴·파트너십 문의" [ref=e311] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e312]:
            - paragraph [ref=e313]: 회사
            - list [ref=e314]:
              - listitem [ref=e315]:
                - link "브랜드 소개" [ref=e316] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e317]:
                - link "공지사항" [ref=e318] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e319]:
                - link "인재채용" [ref=e320] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e321]:
                - button "고객리뷰" [ref=e322] [cursor=pointer]
        - generic [ref=e323]:
          - generic [ref=e324]:
            - img "musticker logo" [ref=e325]
            - generic [ref=e326]: / 머스티커
          - generic [ref=e327]:
            - paragraph [ref=e328]: 고객센터
            - link "1899-5529" [ref=e329] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e330]:
              - paragraph [ref=e331]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e332]:
                - generic [ref=e333]: 구매 문의
                - link "sales@musticker.com" [ref=e334] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e335]:
            - link "Instagram" [ref=e336] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e338] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e340] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e342]:
        - separator [ref=e343]
        - generic [ref=e344]:
          - generic [ref=e346]:
            - paragraph [ref=e347]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e348]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e349]:
              - link "이용약관" [ref=e350] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e351] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e352] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e353] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e354]: © 2026 GLOPHICS Corp. All rights reserved.
```

# Test source

```ts
  183 |     // field the same way expectCheckoutFormRenders does.
  184 |     const emailInput = this.page.getByPlaceholder(ko.checkoutEmailPlaceholder).first();
  185 | 
  186 |     await waitForNuxtHydration(this.page);
  187 |     await emailInput.fill(email);
  188 |     await emailInput.blur();
  189 |     await expect(this.page.locator('.auth-verification-modal')).toBeVisible({ timeout: 20_000 });
  190 |     await expect(emailInput).toHaveValue(email);
  191 |   }
  192 | 
  193 |   // A signed-in member checks out under their account's address: the page has no email field and no
  194 |   // verification modal at all, and the shipping section notes the address will be saved for next
  195 |   // time. Verified live on dev-1 on 2026-10-28 with a freshly registered member (MS-ADMO-019).
  196 |   async expectMemberCheckout(): Promise<void> {
  197 |     await waitForNuxtHydration(this.page);
  198 |     await expect(this.page.getByPlaceholder(ko.checkoutNamePlaceholder)).toBeVisible({ timeout: 20_000 });
  199 |     await expect(this.page.getByText(ko.checkoutAddressSavedNote)).toBeVisible();
  200 |     await expect(this.page.getByPlaceholder(ko.checkoutEmailPlaceholder)).toHaveCount(0);
  201 |     await expect(this.page.locator('.auth-verification-modal')).toHaveCount(0);
  202 |   }
  203 | 
  204 |   async submitOtpCode(code: string): Promise<void> {
  205 |     const modal = this.page.locator('.auth-verification-modal');
  206 |     const inputs = modal.locator('input');
  207 |     const digits = code.split('');
  208 | 
  209 |     for (let index = 0; index < digits.length; index += 1) {
  210 |       await inputs.nth(index).fill(digits[index]);
  211 |     }
  212 | 
  213 |     await modal.getByRole('button', { name: ko.otpConfirm }).click();
  214 |     await expect(modal).toBeHidden({ timeout: 10_000 });
  215 |   }
  216 | 
  217 |   async fillShippingDetails(details: {
  218 |     fullName: string;
  219 |     phone: readonly [string, string, string];
  220 |     addressQuery: string;
  221 |     roadAddress: string;
  222 |     postalCode: string;
  223 |     detailAddress: string;
  224 |   }): Promise<void> {
  225 |     await this.page.getByPlaceholder(ko.checkoutNamePlaceholder).fill(details.fullName);
  226 |     await this.page.locator('input[name="phone-1"]').fill(details.phone[0]);
  227 |     await this.page.locator('input[name="phone-2"]').fill(details.phone[1]);
  228 |     await this.page.locator('input[name="phone-3"]').fill(details.phone[2]);
  229 |     await this.searchAddress(details);
  230 |     await this.page.getByPlaceholder(ko.checkoutDetailAddressPlaceholder).fill(details.detailAddress);
  231 |   }
  232 | 
  233 |   // The postal code and road address can only be set through the Kakao postcode search, which
  234 |   // opens in `.kakao-postcode-modal` as an iframe nested inside a blank wrapper iframe. Picking a
  235 |   // result closes the modal and fills both read-only fields (verified on dev-1, 2026-10-30).
  236 |   async searchAddress(details: { addressQuery: string; roadAddress: string; postalCode: string }): Promise<void> {
  237 |     const modal = this.page.locator('.kakao-postcode-modal');
  238 |     await this.page.getByRole('button', { name: ko.checkoutAddressSearch, exact: true }).click();
  239 |     await expect(modal).toBeVisible();
  240 | 
  241 |     const search = modal.frameLocator('iframe').first().frameLocator('iframe').first();
  242 |     const query = search.getByRole('textbox').first();
  243 |     await query.fill(details.addressQuery);
  244 |     await query.press('Enter');
  245 |     await search.getByRole('button', { name: details.roadAddress }).first().click();
  246 | 
  247 |     await expect(modal).toBeHidden();
  248 |     await expect(this.page.getByRole('textbox', { name: ko.checkoutPostalCodeLabel, exact: true })).toHaveValue(details.postalCode);
  249 |     await expect(this.page.getByRole('textbox', { name: checkoutCopy.roadAddressLabel, exact: true })).toHaveValue(
  250 |       new RegExp(`^${escapeRegExp(details.roadAddress)}`)
  251 |     );
  252 |   }
  253 | 
  254 |   /** Both address fields stay read-only: the search is the only way to set them. */
  255 |   async expectAddressFieldsReadOnly(): Promise<void> {
  256 |     await expect(this.page.getByRole('textbox', { name: ko.checkoutPostalCodeLabel, exact: true })).toBeDisabled();
  257 |     await expect(this.page.getByRole('textbox', { name: checkoutCopy.roadAddressLabel, exact: true })).toBeDisabled();
  258 |     await expect(this.page.getByPlaceholder(ko.checkoutDetailAddressPlaceholder)).toBeEditable();
  259 |   }
  260 | 
  261 |   private paymentSection(): Locator {
  262 |     return this.page.getByRole('heading', { name: checkoutCopy.paymentHeading }).locator('..');
  263 |   }
  264 | 
  265 |   /**
  266 |    * One payment option. dev-1 still labels two options the old way, so this falls back to the
  267 |    * option's position (the same on both) and records the drift instead of failing on copy.
  268 |    */
  269 |   async paymentOption(name: CheckoutPaymentMethod): Promise<Locator> {
  270 |     const index = checkoutPaymentMethods.findIndex((method) => method.name === name);
  271 | 
  272 |     return locateOrHeal({
  273 |       preferred: this.paymentSection().getByRole('button', { name: new RegExp(`^${escapeRegExp(name)} `) }),
  274 |       stable: this.paymentSection().getByRole('button').nth(index),
  275 |       target: `checkout payment option #${index + 1}`,
  276 |       expected: name,
  277 |       describeActual: (option) => option.innerText()
  278 |     });
  279 |   }
  280 | 
  281 |   async expectPaymentOptions(): Promise<void> {
  282 |     await waitForNuxtHydration(this.page);
> 283 |     await expect(this.paymentSection().getByRole('button')).toHaveCount(checkoutPaymentMethods.length);
      |                                                             ^ Error: expect(locator).toHaveCount(expected) failed
  284 |     for (const method of checkoutPaymentMethods) {
  285 |       await expect(await this.paymentOption(method.name)).toBeVisible();
  286 |     }
  287 |   }
  288 | 
  289 |   /** Selects an option and checks it is the only one pressed: the options behave as a single choice. */
  290 |   async selectPaymentMethod(name: CheckoutPaymentMethod): Promise<void> {
  291 |     await waitForNuxtHydration(this.page);
  292 |     const option = await this.paymentOption(name);
  293 |     await option.click();
  294 |     await this.expectOnlySelectedPaymentMethod(name);
  295 |   }
  296 | 
  297 |   async expectOnlySelectedPaymentMethod(name: CheckoutPaymentMethod): Promise<void> {
  298 |     await expect(await this.paymentOption(name)).toHaveAttribute('aria-pressed', 'true');
  299 |     await expect(this.paymentSection().getByRole('button', { pressed: true })).toHaveCount(1);
  300 |   }
  301 | 
  302 |   depositorField(): Locator {
  303 |     return this.paymentSection().getByRole('textbox', { name: checkoutCopy.depositorLabel });
  304 |   }
  305 | 
  306 |   async expectDepositorDetails(): Promise<void> {
  307 |     await expect(this.depositorField()).toBeVisible();
  308 |     await expect(this.paymentSection().getByText(checkoutCopy.depositorNote)).toBeVisible();
  309 |     await expect(this.paymentSection().getByRole('img', { name: checkoutCopy.depositBank })).toBeVisible();
  310 |   }
  311 | 
  312 |   shippingOption(): Locator {
  313 |     return this.page.getByRole('button', { name: new RegExp(`^${checkoutCopy.shippingMethod} `) });
  314 |   }
  315 | 
  316 |   /**
  317 |    * The estimated delivery window on the 일반 배송 option, as Seoul calendar dates. The option has no
  318 |    * pressed state for assistive technology; it is marked selected only by its is-active class.
  319 |    */
  320 |   async readEstimatedDelivery(): Promise<{ from: Date; to: Date; fee: number }> {
  321 |     const text = await this.shippingOption().innerText();
  322 |     const match = text.match(checkoutCopy.estimatedDelivery);
  323 |     expect(match, `estimated delivery date in "${text}"`).not.toBeNull();
  324 |     const [, year, month, day, endMonth, endDay] = match!.map(Number);
  325 |     const from = new Date(Date.UTC(year, month - 1, day));
  326 |     let to = new Date(Date.UTC(year, (endMonth || month) - 1, endDay));
  327 |     // A window that crosses New Year prints only the start year.
  328 |     if (to < from) {
  329 |       to = new Date(Date.UTC(year + 1, (endMonth || month) - 1, endDay));
  330 |     }
  331 | 
  332 |     return { from, to, fee: parseWon(text.split('\n').at(-1) ?? '') };
  333 |   }
  334 | 
  335 |   consignmentCheckbox(): Locator {
  336 |     return this.page.getByRole('checkbox', { name: checkoutCopy.consignment });
  337 |   }
  338 | 
  339 |   // The checkbox input itself is visually hidden behind its styled label, so the label is clicked.
  340 |   async toggleConsignment(): Promise<void> {
  341 |     await waitForNuxtHydration(this.page);
  342 |     const checkbox = this.consignmentCheckbox();
  343 |     const wasChecked = await checkbox.isChecked();
  344 |     await checkbox.locator('..').click();
  345 |     await expect(checkbox).toBeChecked({ checked: !wasChecked });
  346 |   }
  347 | 
  348 |   /**
  349 |    * With 위탁배송 on, a second 성함 / 회사명 block appears for the sender. It reuses the recipient
  350 |    * fields' labels, so the two are told apart only by order (MUS-QA-027).
  351 |    */
  352 |   async expectConsignmentSender(shown: boolean): Promise<void> {
  353 |     const shipping = this.page.getByRole('heading', { name: checkoutCopy.shippingHeading }).locator('..');
  354 |     await expect(shipping.getByRole('textbox', { name: checkoutCopy.nameLabel, exact: true })).toHaveCount(shown ? 2 : 1);
  355 |     await expect(shipping.getByRole('textbox', { name: checkoutCopy.companyLabel, exact: true })).toHaveCount(shown ? 2 : 1);
  356 |     await expect(shipping.getByText(checkoutCopy.consignmentMemberNote).filter({ visible: true })).toHaveCount(shown ? 1 : 0);
  357 |   }
  358 | 
  359 |   /**
  360 |    * Opens one of the checkout's info tips and returns its text. The email, road address and 위탁배송
  361 |    * icons have no accessible name or test id (MUS-QA-027), so they are found by class and position;
  362 |    * the 배송비 icon has a name and is found by it.
  363 |    */
  364 |   async openInfoTip(which: number | 'shippingFee'): Promise<string> {
  365 |     await waitForNuxtHydration(this.page);
  366 |     const trigger =
  367 |       which === 'shippingFee'
  368 |         ? this.page.getByRole('button', { name: checkoutCopy.shippingFeeInfo })
  369 |         : this.page.getByRole('main').locator('.ui-tooltip-icon-trigger').nth(which);
  370 |     await trigger.click();
  371 |     const tip = this.page.locator('.ui-tooltip-content').filter({ visible: true });
  372 |     await expect(tip).toHaveCount(1);
  373 |     const text = await tip.innerText();
  374 |     // Dismiss it so the next tip opens on its own.
  375 |     await this.page.getByRole('heading', { name: checkoutCopy.contactHeading }).click();
  376 |     await expect(tip).toHaveCount(0);
  377 |     return text;
  378 |   }
  379 | 
  380 |   infoTipTriggers(): Locator {
  381 |     return this.page.getByRole('main').locator('.ui-tooltip-icon-trigger, .checkout-summary-tooltip-trigger');
  382 |   }
  383 | 
```