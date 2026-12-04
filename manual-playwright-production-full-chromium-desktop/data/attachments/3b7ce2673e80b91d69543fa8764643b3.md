# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/auth/login.spec.ts >> Login >> MS-AUTH-028 a member-only route is not reachable anonymously
- Location: tests/e2e/storefront/auth/login.spec.ts:154:3

# Error details

```
Error: expect(page).not.toHaveURL(expected) failed

Expected pattern: not /\/kr\/account\/profile/
Received string: "https://www.musticker.com/kr/auth/login?redirect=/kr/account/profile"
Timeout: 10000ms

Call log:
  - Expect "not toHaveURL" with timeout 10000ms
    14 × unexpected value "https://www.musticker.com/kr/auth/login?redirect=/kr/account/profile"

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - banner [ref=e4]:
    - generic [ref=e5]:
      - generic [ref=e6]:
        - link "Musticker" [ref=e7] [cursor=pointer]:
          - /url: /kr
          - img "Musticker" [ref=e8]
        - generic [ref=e9]:
          - button "공지사항 열기" [ref=e11] [cursor=pointer]:
            - img [ref=e13]
          - button "검색" [ref=e16] [cursor=pointer]:
            - img [ref=e17]
          - button "장바구니" [ref=e21] [cursor=pointer]:
            - img [ref=e22]
          - button "계정" [ref=e26] [cursor=pointer]:
            - img [ref=e28]
      - navigation "Primary":
        - generic:
          - link "스티커" [ref=e31] [cursor=pointer]:
            - /url: javascript:;
          - link "롤스티커" [ref=e32] [cursor=pointer]:
            - /url: javascript:;
          - link "판스티커" [ref=e33] [cursor=pointer]:
            - /url: javascript:;
        - link "무료샘플팩" [ref=e34] [cursor=pointer]:
          - /url: /kr/sample-pack
  - main [ref=e35]:
    - generic [ref=e37]:
      - img "로그인" [ref=e39]
      - generic [ref=e42]:
        - generic [ref=e43]:
          - generic [ref=e44]:
            - heading "로그인" [level=1] [ref=e45]
            - paragraph [ref=e46]:
              - text: 오늘 회원가입하고 첫 주문 시 특별 혜택을 누려보세요!
              - link "계정 만들기" [ref=e47] [cursor=pointer]:
                - /url: /kr/auth/register
          - generic [ref=e48]:
            - button "회원" [ref=e49] [cursor=pointer]:
              - generic [ref=e50]: 회원
            - button "비회원" [ref=e51] [cursor=pointer]:
              - generic [ref=e52]: 비회원
        - generic [ref=e53]:
          - generic [ref=e54]:
            - generic [ref=e55]:
              - generic [ref=e58]: 이메일 주소
              - textbox "이메일 주소" [ref=e60]:
                - /placeholder: 이메일 주소를 입력해 주세요.
            - generic [ref=e61]:
              - generic [ref=e64]: 비밀번호
              - generic [ref=e66]:
                - textbox "비밀번호" [ref=e67]:
                  - /placeholder: 비밀번호를 입력하세요.
                - button "비밀번호 표시 전환" [ref=e69] [cursor=pointer]:
                  - img [ref=e70]
                  - generic [ref=e72]: 비밀번호 표시 전환
          - generic [ref=e73]:
            - generic [ref=e74] [cursor=pointer]:
              - checkbox "자동 로그인" [ref=e75]
              - img [ref=e77]
              - generic [ref=e79]: 자동 로그인
            - button "비밀번호를 잊으셨나요?" [ref=e80] [cursor=pointer]:
              - generic [ref=e81]: 비밀번호를 잊으셨나요?
        - button "로그인" [ref=e82] [cursor=pointer]:
          - generic [ref=e83]: 로그인
        - generic [ref=e84]:
          - generic [ref=e86]: SNS 계정으로 로그인
          - generic [ref=e87]:
            - button "kakao icon 카카오로 로그인" [ref=e88] [cursor=pointer]:
              - generic [ref=e90]:
                - generic [ref=e91]:
                  - img "kakao icon"
                - generic [ref=e92]: 카카오로 로그인
            - button "naver icon 네이버로 로그인" [ref=e93] [cursor=pointer]:
              - generic [ref=e95]:
                - generic [ref=e96]:
                  - img "naver icon"
                - generic [ref=e97]: 네이버로 로그인
            - button "google icon Google로 로그인하기" [ref=e98] [cursor=pointer]:
              - generic [ref=e100]:
                - generic [ref=e101]:
                  - img "google icon"
                - generic [ref=e102]: Google로 로그인하기
      - img "로그인" [ref=e104]
    - navigation "네이버 톡톡으로 문의하기" [ref=e105]:
      - link "카카오채널로 문의하기" [ref=e106] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e108]
      - link "네이버 톡톡 으로 문의하기" [ref=e109] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e111]
      - button "이메일로 문의하기" [ref=e112] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e114]
  - contentinfo [ref=e115]:
    - generic [ref=e118]:
      - generic [ref=e119]:
        - generic [ref=e120]:
          - generic [ref=e121]:
            - paragraph [ref=e122]: 제품
            - list [ref=e123]:
              - listitem [ref=e124]:
                - link "스티커" [ref=e125] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e126]:
                - link "롤스티커" [ref=e127] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e128]:
                - link "판스티커" [ref=e129] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e130]:
                - link "홀로그램 스티커" [ref=e131] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e132]:
                - link "글자 커팅 스티커" [ref=e133] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e134]:
            - paragraph [ref=e135]: 주문 안내
            - list [ref=e136]:
              - listitem [ref=e137]:
                - link "주문 방법" [ref=e138] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e139]:
                - link "파일 가이드" [ref=e140] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e141]:
                - link "배송 안내" [ref=e142] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e143]:
                - link "재인쇄ㆍ환불안내" [ref=e144] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e145]:
                - link "자주 묻는 질문" [ref=e146] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e147]:
            - paragraph [ref=e148]: 혜택·지원
            - list [ref=e149]:
              - listitem [ref=e150]:
                - link "학교·공공기관 주문" [ref=e151] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e152]:
                - link "대량주문·기업 견적" [ref=e153] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e154]:
                - link "제휴·파트너십 문의" [ref=e155] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e156]:
            - paragraph [ref=e157]: 회사
            - list [ref=e158]:
              - listitem [ref=e159]:
                - link "브랜드 소개" [ref=e160] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e161]:
                - link "공지사항" [ref=e162] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e163]:
                - link "인재채용" [ref=e164] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e165]:
                - button "고객리뷰" [ref=e166] [cursor=pointer]
        - generic [ref=e167]:
          - generic [ref=e168]:
            - img "musticker logo" [ref=e169]
            - generic [ref=e170]: / 머스티커
          - generic [ref=e171]:
            - paragraph [ref=e172]: 고객센터
            - link "1899-5529" [ref=e173] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e174]:
              - paragraph [ref=e175]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e176]:
                - generic [ref=e177]: 구매 문의
                - link "sales@musticker.com" [ref=e178] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e179]:
            - link "Instagram" [ref=e180] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e182] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e184] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e186]:
        - separator [ref=e187]
        - generic [ref=e188]:
          - generic [ref=e190]:
            - paragraph [ref=e191]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e192]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e193]:
              - link "이용약관" [ref=e194] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e195] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e196] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e197] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e198]: © 2026 GLOPHICS Corp. All rights reserved.
```

# Test source

```ts
  60  |     // The reserved address above is never registered. A registered address with the wrong password
  61  |     // must produce the *same* message, or the form would leak which accounts exist.
  62  |     if (env.AUTH_TEST_EMAIL) {
  63  |       await login.goto();
  64  |       await login.submitInvalidCredentials(env.AUTH_TEST_EMAIL, 'DefinitelyNotTheSeededPassword!9');
  65  |       await login.expectStillAnonymous();
  66  |     }
  67  |   });
  68  | 
  69  |   test('MS-AUTH-007 forgot-password recovery opens and validates its email input @validation', async ({ page }) => {
  70  |     const login = new LoginPage(page);
  71  | 
  72  |     await login.goto();
  73  |     await login.openForgotPassword();
  74  | 
  75  |     // Blank and malformed input are both stopped client-side, so no recovery mail is ever sent.
  76  |     await login.expectForgotPasswordRejects('', authCopy.requiredFieldLogin);
  77  |     await login.expectForgotPasswordRejects('not-an-email', authCopy.invalidEmailFormat);
  78  | 
  79  |     await login.closeForgotPassword();
  80  |   });
  81  | 
  82  |   // MS-AUTH-011: re-verified live against production on 2026-08-11 (masked -> visible -> masked
  83  |   // all confirmed via the input's `type` attribute). The production bug noted in the test cases on
  84  |   // 2026-08-10 (toggle rendered but did not unmask) is no longer reproducible, so MS-AUTH-006 stays
  85  |   // un-fixme'd.
  86  |   test('MS-AUTH-006 password visibility toggle masks and unmasks password', async ({ page }) => {
  87  |     const login = new LoginPage(page);
  88  | 
  89  |     await login.goto();
  90  |     await login.togglePasswordVisibility();
  91  |     await expect(page).toHaveURL(/\/kr\/auth\/login\/?$/);
  92  |   });
  93  | 
  94  |   test('MS-AUTH-008 register entry is reachable from login', async ({ page }) => {
  95  |     const login = new LoginPage(page);
  96  | 
  97  |     await login.goto();
  98  |     await login.openRegister();
  99  |     await expect(page.getByTestId('auth-register-page')).toBeVisible();
  100 |   });
  101 | 
  102 |   test('MS-AUTH-009 seeded member can log in @credentialed', { tag: '@smoke' }, async ({ page }) => {
  103 |     test.skip(!env.AUTH_TEST_EMAIL || !env.AUTH_TEST_PASSWORD, 'Set AUTH_TEST_EMAIL and AUTH_TEST_PASSWORD to run.');
  104 | 
  105 |     const login = new LoginPage(page);
  106 |     const header = new HeaderComponent(page);
  107 | 
  108 |     await login.goto();
  109 |     await login.loginWithCredentials(env.AUTH_TEST_EMAIL!, env.AUTH_TEST_PASSWORD!);
  110 |     await header.expectMemberMenu();
  111 |   });
  112 | 
  113 |   test.describe('session lifecycle', () => {
  114 |     // Logging out races the member-scoped reads the page had already started -- a cart
  115 |     // recalculation, and the account overview this test's own visit to /account/profile kicked off.
  116 |     // Either can land after the session cookie is gone and answer 401; both are moot by then, so
  117 |     // this is the one test that forgives them.
  118 |     test.use({ allowPostLogout401: true });
  119 | 
  120 |     test('MS-AUTH-010 session persists across reload and navigation, and logout clears it @credentialed', async ({
  121 |       page
  122 |     }) => {
  123 |       test.skip(!env.AUTH_TEST_EMAIL || !env.AUTH_TEST_PASSWORD, 'Set AUTH_TEST_EMAIL and AUTH_TEST_PASSWORD to run.');
  124 |       // Login, a reload, a menu navigation to a priced product page, the profile and a logout: about
  125 |       // 35 s alone on dev-1, which left too little of the default 60 s under parallel load.
  126 |       test.setTimeout(90_000);
  127 | 
  128 |       const login = new LoginPage(page);
  129 |       const header = new HeaderComponent(page);
  130 | 
  131 |       await login.goto();
  132 |       await login.loginWithCredentials(env.AUTH_TEST_EMAIL!, env.AUTH_TEST_PASSWORD!);
  133 |       await header.expectMemberMenu();
  134 | 
  135 |       // The session has to survive a full document reload, not just client-side routing.
  136 |       await page.reload();
  137 |       await header.expectMemberMenu();
  138 | 
  139 |       // Client-side navigation through the 스티커 menu to a product page. Its price has to land before
  140 |       // the test leaves, or the aborted quote logs "Pricing request failed!".
  141 |       await header.goToStickers();
  142 |       await new ProductV2Page(page).expectVisiblePrice();
  143 |       await header.expectMemberMenu();
  144 | 
  145 |       // A member-only route is the strongest signal the session is genuinely live.
  146 |       await gotoStorefront(page, appPath('./account/profile'));
  147 |       await expect(page.getByTestId('account-profile-page')).toBeVisible();
  148 | 
  149 |       await header.logout();
  150 |       await expect(page.getByTestId('app-header-account-dropdown-guest')).toBeVisible();
  151 |     });
  152 |   });
  153 | 
  154 |   test('MS-AUTH-028 a member-only route is not reachable anonymously', async ({ page }) => {
  155 |     // Verified on the dev storefront on 2026-08-27: the account shell never renders for an anonymous
  156 |     // visitor -- the app redirects to the storefront home rather than to the login form.
  157 |     await gotoStorefront(page, appPath('./account/profile'));
  158 | 
  159 |     await expect(page.getByTestId('account-profile-page')).toHaveCount(0);
> 160 |     await expect(page).not.toHaveURL(/\/kr\/account\/profile/);
      |                            ^ Error: expect(page).not.toHaveURL(expected) failed
  161 |   });
  162 | });
  163 | 
```