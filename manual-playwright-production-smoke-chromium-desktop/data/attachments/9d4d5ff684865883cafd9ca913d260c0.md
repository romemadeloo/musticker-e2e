# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/account/account-menu.spec.ts >> Account menu >> MS-ACC-006 the account menu lists its six sections and each one opens its own page @smoke
- Location: tests/e2e/storefront/account/account-menu.spec.ts:21:3

# Error details

```
Error: Unexpected browser console errors or warnings

expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 3

- Array []
+ Array [
+   "[error] Failed to load resource: net::ERR_BLOCKED_BY_RESPONSE.NotSameOrigin",
+ ]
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
          - generic [ref=e21]:
            - button "알림 열기" [ref=e22] [cursor=pointer]:
              - img [ref=e24]
            - generic: 9+
          - button "장바구니" [ref=e27] [cursor=pointer]:
            - img [ref=e28]
          - button "계정" [ref=e32] [cursor=pointer]:
            - img "Rome Tester" [ref=e35]
      - navigation "Primary":
        - generic:
          - link "스티커" [ref=e36] [cursor=pointer]:
            - /url: javascript:;
          - link "롤스티커" [ref=e37] [cursor=pointer]:
            - /url: javascript:;
          - link "판스티커" [ref=e38] [cursor=pointer]:
            - /url: javascript:;
        - link "스튜디오 에디터" [ref=e39] [cursor=pointer]:
          - /url: /kr/studio
  - main [ref=e40]:
    - generic [ref=e41]:
      - generic [ref=e42]:
        - generic [ref=e43]:
          - generic [ref=e44]:
            - img "Rome Tester" [ref=e45]
            - img "Bumper Boss (Level 3)" [ref=e46]
          - generic [ref=e47]:
            - heading "Rome Tester" [level=5] [ref=e48]
            - paragraph [ref=e49]: MuScout (등급 1)
        - generic [ref=e50]:
          - generic [ref=e51]:
            - img "Orders" [ref=e52]
            - generic [ref=e53]:
              - paragraph [ref=e54]: 주문
              - paragraph [ref=e55]: "29"
          - generic [ref=e56]:
            - img "Points" [ref=e57]
            - generic [ref=e58]:
              - paragraph [ref=e59]: 포인트
              - paragraph [ref=e60]: 10,006,897
          - generic [ref=e61]:
            - img "Coupons" [ref=e62]
            - generic [ref=e63]:
              - paragraph [ref=e64]: 쿠폰
              - paragraph [ref=e65]: "0"
          - generic [ref=e66]:
            - img "Total spent" [ref=e67]
            - generic [ref=e68]:
              - paragraph [ref=e69]: 총 결제 금액
              - paragraph [ref=e70]: 19,700원
      - navigation [ref=e71]:
        - link "프로필" [active] [ref=e72] [cursor=pointer]:
          - /url: /kr/account/profile
          - img [ref=e73]
          - generic [ref=e75]: 프로필
        - link "주소록" [ref=e76] [cursor=pointer]:
          - /url: /kr/account/address-book
          - img [ref=e77]
          - generic [ref=e79]: 주소록
        - link "주문 내역" [ref=e80] [cursor=pointer]:
          - /url: /kr/account/orders
          - img [ref=e81]
          - generic [ref=e83]: 주문 내역
        - link "포인트" [ref=e84] [cursor=pointer]:
          - /url: /kr/account/points
          - img [ref=e85]
          - generic [ref=e87]: 포인트
        - link "쿠폰" [ref=e88] [cursor=pointer]:
          - /url: /kr/account/coupons
          - img [ref=e89]
          - generic [ref=e91]: 쿠폰
        - link "내 리뷰" [ref=e92] [cursor=pointer]:
          - /url: /kr/account/reviews
          - img [ref=e93]
          - generic [ref=e95]: 내 리뷰
      - generic [ref=e96]:
        - heading "프로필" [level=4] [ref=e97]
        - generic [ref=e98]:
          - generic [ref=e99]:
            - generic [ref=e100]:
              - heading "개인 정보" [level=2] [ref=e101]
              - paragraph [ref=e102]: 개인 정보 및 연락처 관리
            - generic [ref=e103]:
              - generic [ref=e104]:
                - generic [ref=e106]: 프로필 사진
                - generic [ref=e107]:
                  - img "프로필 사진" [ref=e109]
                  - generic [ref=e110]:
                    - paragraph [ref=e111]: "권장 파일 크기: 최소 800x800px"
                    - paragraph [ref=e112]: "지원되는 파일 형식: .jpg, .png"
                    - generic [ref=e113]:
                      - button "새 사진 업로드" [ref=e114] [cursor=pointer]:
                        - generic [ref=e115]: 새 사진 업로드
                      - button "삭제" [ref=e116] [cursor=pointer]:
                        - generic [ref=e117]: 삭제
              - generic [ref=e118]:
                - generic [ref=e120]:
                  - generic [ref=e123]: 성함
                  - textbox "성함" [ref=e125]:
                    - /placeholder: ""
                    - text: Rome Tester
                - generic [ref=e126]:
                  - generic [ref=e129]: 이메일 주소
                  - generic [ref=e130]:
                    - textbox "이메일 주소" [disabled] [ref=e132]:
                      - /placeholder: ""
                      - text: trainee81.glophics@gmail.com
                    - button "변경" [ref=e133] [cursor=pointer]:
                      - generic [ref=e134]: 변경
              - button "변경사항 저장" [disabled] [ref=e136]:
                - generic [ref=e137]: 변경사항 저장
          - generic [ref=e138]:
            - generic [ref=e139]:
              - heading "비밀번호" [level=2] [ref=e140]
              - paragraph [ref=e141]: 강력한 비밀번호를 설정하여 소중한 계정 정보를 안전하게 보호하세요.
            - generic [ref=e142]:
              - generic [ref=e143]:
                - generic [ref=e146]: 현재 비밀번호
                - generic [ref=e147]:
                  - textbox "현재 비밀번호" [ref=e148]:
                    - /placeholder: 현재 비밀번호를 입력하세요
                  - button "비밀번호 표시 전환" [ref=e150] [cursor=pointer]:
                    - img [ref=e151]
                    - generic [ref=e152]: 비밀번호 표시 전환
              - generic [ref=e153]:
                - generic [ref=e156]: 새 비밀번호
                - generic [ref=e157]:
                  - textbox "새 비밀번호" [ref=e158]:
                    - /placeholder: 새 비밀번호를 입력하세요
                  - button "비밀번호 표시 전환" [ref=e160] [cursor=pointer]:
                    - img [ref=e161]
                    - generic [ref=e162]: 비밀번호 표시 전환
                - paragraph [ref=e163]: 비밀번호는 최소 6자 이상이어야 하며 대문자, 숫자, 특수문자 중 하나 이상을 포함해야 합니다.
              - generic [ref=e164]:
                - generic [ref=e167]: 새 비밀번호 확인
                - generic [ref=e168]:
                  - textbox "새 비밀번호 확인" [ref=e169]
                  - button "비밀번호 확인 표시 전환" [ref=e171] [cursor=pointer]:
                    - img [ref=e172]
                    - generic [ref=e173]: 비밀번호 확인 표시 전환
              - generic [ref=e174]:
                - button "비밀번호 변경" [disabled] [ref=e175]:
                  - generic [ref=e176]: 비밀번호 변경
                - button "비밀번호를 잊으셨나요?" [ref=e177] [cursor=pointer]:
                  - generic [ref=e178]: 비밀번호를 잊으셨나요?
          - generic [ref=e179]:
            - generic [ref=e180]:
              - heading "설정" [level=2] [ref=e181]
              - paragraph [ref=e182]: 프로모션 알림·할인 혜택·리뷰 등 주요 알림 설정을 관리하세요.
            - generic [ref=e183]:
              - generic [ref=e184]:
                - generic [ref=e185]:
                  - heading "프로모션 및 할인" [level=3] [ref=e186]
                  - paragraph [ref=e187]: 할인, 신제품, 프로모션 및 특별 헤택에 대한 소식을 받아보세요
                - generic [ref=e188] [cursor=pointer]:
                  - checkbox [checked]
              - generic [ref=e190]:
                - generic [ref=e191]:
                  - heading "리뷰 요청 알림" [level=3] [ref=e192]
                  - paragraph [ref=e193]: 상품 수령 후 리뷰 작성 안내를 이메일로 받아보세요
                - generic [ref=e194] [cursor=pointer]:
                  - checkbox [checked]
          - generic [ref=e196]:
            - generic [ref=e197]:
              - heading "머스티커 회원 탈퇴" [level=2] [ref=e198]
              - paragraph [ref=e199]: 회원 탈퇴 시 회원 정보 및 관련 데이터가 영구적으로 삭제되며, 삭제된 정보는 복구할 수 없습니다.
            - button "회원 탈퇴" [ref=e201] [cursor=pointer]:
              - generic [ref=e202]: 회원 탈퇴
    - navigation "네이버 톡톡으로 문의하기" [ref=e203]:
      - link "카카오채널로 문의하기" [ref=e204] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e206]
      - link "네이버 톡톡 으로 문의하기" [ref=e207] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e209]
      - button "이메일로 문의하기" [ref=e210] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e212]
  - contentinfo [ref=e213]:
    - generic [ref=e216]:
      - generic [ref=e217]:
        - generic [ref=e218]:
          - generic [ref=e219]:
            - paragraph [ref=e220]: 제품
            - list [ref=e221]:
              - listitem [ref=e222]:
                - link "스티커" [ref=e223] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e224]:
                - link "롤스티커" [ref=e225] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e226]:
                - link "판스티커" [ref=e227] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e228]:
                - link "홀로그램 스티커" [ref=e229] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e230]:
                - link "글자 커팅 스티커" [ref=e231] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e232]:
            - paragraph [ref=e233]: 주문 안내
            - list [ref=e234]:
              - listitem [ref=e235]:
                - link "주문 방법" [ref=e236] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e237]:
                - link "파일 가이드" [ref=e238] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e239]:
                - link "배송 안내" [ref=e240] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e241]:
                - link "재인쇄ㆍ환불안내" [ref=e242] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e243]:
                - link "자주 묻는 질문" [ref=e244] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e245]:
            - paragraph [ref=e246]: 혜택·지원
            - list [ref=e247]:
              - listitem [ref=e248]:
                - link "학교·공공기관 주문" [ref=e249] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e250]:
                - link "대량주문·기업 견적" [ref=e251] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e252]:
                - link "제휴·파트너십 문의" [ref=e253] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e254]:
            - paragraph [ref=e255]: 회사
            - list [ref=e256]:
              - listitem [ref=e257]:
                - link "브랜드 소개" [ref=e258] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e259]:
                - link "공지사항" [ref=e260] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e261]:
                - link "인재채용" [ref=e262] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e263]:
                - button "고객리뷰" [ref=e264] [cursor=pointer]
        - generic [ref=e265]:
          - generic [ref=e266]:
            - img "musticker logo" [ref=e267]
            - generic [ref=e268]: / 머스티커
          - generic [ref=e269]:
            - paragraph [ref=e270]: 고객센터
            - link "1899-5529" [ref=e271] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e272]:
              - paragraph [ref=e273]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e274]:
                - generic [ref=e275]: 구매 문의
                - link "sales@musticker.com" [ref=e276] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e277]:
            - link "Instagram" [ref=e278] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e280] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e282] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e284]:
        - separator [ref=e285]
        - generic [ref=e286]:
          - generic [ref=e288]:
            - paragraph [ref=e289]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e290]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e291]:
              - link "이용약관" [ref=e292] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e293] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e294] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e295] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e296]: © 2026 GLOPHICS Corp. All rights reserved.
```

# Test source

```ts
  708 |         const parts = Promise.all(message.args().map(describeConsoleArg));
  709 |         pendingConsoleChecks.push(
  710 |           parts.then((described) => {
  711 |             const full = described.length && described.every((part) => part !== null) ? described.join(' ').trim() : text;
  712 |             recordConsoleFailure(message.type(), full, at);
  713 |           })
  714 |         );
  715 |         return;
  716 |       }
  717 | 
  718 |       recordConsoleFailure(message.type(), text, at);
  719 |     });
  720 | 
  721 |     page.on('response', (response) => {
  722 |       const status = response.status();
  723 |       if (status < 400) {
  724 |         return;
  725 |       }
  726 | 
  727 |       const url = response.url();
  728 |       if (allowGuestUserMe401 && isExpectedGuestUserMe401(status, url)) {
  729 |         return;
  730 |       }
  731 | 
  732 |       if (allowExpectedAuthFailures && isExpectedAuthFailure(status, url)) {
  733 |         forgivenAuthFailureStatuses.push(status);
  734 |         return;
  735 |       }
  736 | 
  737 |       if (allowKnownNuxtPayloadFailures && isKnownNuxtPayloadFailure(status, url)) {
  738 |         return;
  739 |       }
  740 | 
  741 |       if (allowTransientProductPageFailures && isTransientProductPageServerFailure(status, url)) {
  742 |         pendingTransientProductPageFailures += 1;
  743 |         return;
  744 |       }
  745 | 
  746 |       if (allowExpectedNotFound && isExpectedStorefrontNotFound(status, url)) {
  747 |         pendingExpectedNotFoundResponses += 1;
  748 |         return;
  749 |       }
  750 | 
  751 |       if (allowGuestCheckoutBootstrap401 && isExpectedGuestCheckoutBootstrap401(status, url)) {
  752 |         return;
  753 |       }
  754 | 
  755 |       if (allowPostLogout401 && isPostLogoutMemberDataUnauthorized(status, url)) {
  756 |         return;
  757 |       }
  758 | 
  759 |       if (allowStudioModelLoadNoise && isStudioModelMissingTokenizerConfig(status, url)) {
  760 |         return;
  761 |       }
  762 | 
  763 |       if (allowKnownArtworkReminderFailure && isArtworkReminderServerFailure(status, url)) {
  764 |         seenArtworkReminderFailure = true;
  765 |         return;
  766 |       }
  767 | 
  768 |       responseFailures.push(`${status} ${url}`);
  769 |     });
  770 | 
  771 |     await applyInternalOriginHeader(page);
  772 |     await use(page);
  773 |     await Promise.all(pendingConsoleChecks);
  774 | 
  775 |     // gotoStorefront() retries past WAF 403s, but the listeners above have already recorded each
  776 |     // blocked attempt by the time it does. Forgive exactly as many as it navigated past -- a 403
  777 |     // that nothing retried still fails the run.
  778 |     const throttleBlocks = retriedThrottleBlockCount(page);
  779 | 
  780 |     for (const { status, entry } of expectedAuthFailureEchoes) {
  781 |       const forgiven = forgivenAuthFailureStatuses.indexOf(status);
  782 |       if (forgiven === -1) consoleFailures.push(entry);
  783 |       else forgivenAuthFailureStatuses.splice(forgiven, 1);
  784 |     }
  785 | 
  786 |     for (const { kind, url, entry, at } of abortedFetchConsoleErrors) {
  787 |       if (
  788 |         !abortedFetches.some(
  789 |           (aborted) =>
  790 |             aborted.kind === kind && (url === undefined || aborted.url === url) && Math.abs(aborted.at - at) <= ABORTED_FETCH_MATCH_WINDOW_MS
  791 |         )
  792 |       ) {
  793 |         consoleFailures.push(entry);
  794 |       }
  795 |     }
  796 | 
  797 |     if (consoleFailures.length || responseFailures.length || testInfo.status !== testInfo.expectedStatus) {
  798 |       await testInfo.attach('browser-diagnostics.json', {
  799 |         body: JSON.stringify({ networkFailures, consoleSources }), contentType: 'application/json'
  800 |       });
  801 |     }
  802 | 
  803 |     expect
  804 |       .soft(
  805 |         dropForgiven(consoleFailures, throttleBlocks, isThrottleBlockConsoleFailure),
  806 |         'Unexpected browser console errors or warnings'
  807 |       )
> 808 |       .toEqual([]);
      |        ^ Error: Unexpected browser console errors or warnings
  809 |     expect
  810 |       .soft(
  811 |         dropForgiven(responseFailures, throttleBlocks, isThrottleBlockResponseFailure),
  812 |         'Unexpected failed HTTP responses'
  813 |       )
  814 |       .toEqual([]);
  815 |   }
  816 | });
  817 | 
  818 | export { expect };
  819 | 
```