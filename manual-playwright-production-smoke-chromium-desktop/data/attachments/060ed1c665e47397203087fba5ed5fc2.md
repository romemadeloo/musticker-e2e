# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/account/order-history.spec.ts >> Order history >> MS-ACC-001 order history lists the member's orders with a number and a date each @smoke
- Location: tests/e2e/storefront/account/order-history.spec.ts:36:3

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
        - link "프로필" [ref=e72] [cursor=pointer]:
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
      - generic [ref=e97]:
        - generic [ref=e98]:
          - heading "주문 현황" [level=2] [ref=e99]
          - generic [ref=e100]:
            - group [ref=e101]:
              - button "진행 중" [pressed] [ref=e102] [cursor=pointer]:
                - paragraph [ref=e103]: 진행 중
              - button "이전 내역" [ref=e104] [cursor=pointer]:
                - paragraph [ref=e105]: 이전 내역
            - generic [ref=e106]:
              - button "날짜 선택" [ref=e108] [cursor=pointer]:
                - generic [ref=e109]: 날짜 선택
                - img [ref=e110]
              - button "필터" [ref=e113] [cursor=pointer]:
                - img [ref=e114]
                - generic [ref=e116]: 필터
              - generic [ref=e119]:
                - img [ref=e121]
                - searchbox "주문 번호 검색" [ref=e123]
        - generic [ref=e125]:
          - generic [ref=e126]:
            - generic [ref=e127]:
              - generic [ref=e128]:
                - paragraph [ref=e129]: 완료
                - paragraph [ref=e131]: "1"
              - generic [ref=e134] [cursor=pointer]:
                - paragraph [ref=e137]: "주문 번호 : AO-2611250013"
                - paragraph [ref=e138]: "상품 수: 1개 | 주문일: 2026년 11월 25일"
            - generic [ref=e139]:
              - generic [ref=e140]:
                - paragraph [ref=e141]: 주문취소
                - paragraph [ref=e143]: "3"
              - generic [ref=e146] [cursor=pointer]:
                - paragraph [ref=e149]: "주문 번호 : AO-2611260018"
                - paragraph [ref=e150]: "상품 수: 2개 | 주문일: 2026년 11월 26일"
              - generic [ref=e153] [cursor=pointer]:
                - paragraph [ref=e156]: "주문 번호 : AO-2611250016"
                - paragraph [ref=e157]: "상품 수: 1개 | 주문일: 2026년 11월 25일"
              - generic [ref=e160] [cursor=pointer]:
                - paragraph [ref=e163]: "주문 번호 : AO-2611250015"
                - paragraph [ref=e164]: "상품 수: 1개 | 주문일: 2026년 11월 25일"
          - generic [ref=e167]:
            - img "No order selected illustration" [ref=e168]
            - generic [ref=e169]:
              - paragraph [ref=e170]: 주문을 선택해 주세요
              - paragraph [ref=e171]: 왼쪽의 주문 목록에서 주문을 선택하면 주문 상세 정보와 현재 진행 상태를 확인하실 수 있습니다.
    - navigation "네이버 톡톡으로 문의하기" [ref=e172]:
      - link "카카오채널로 문의하기" [ref=e173] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e175]
      - link "네이버 톡톡 으로 문의하기" [ref=e176] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e178]
      - button "이메일로 문의하기" [ref=e179] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e181]
  - contentinfo [ref=e182]:
    - generic [ref=e185]:
      - generic [ref=e186]:
        - generic [ref=e187]:
          - generic [ref=e188]:
            - paragraph [ref=e189]: 제품
            - list [ref=e190]:
              - listitem [ref=e191]:
                - link "스티커" [ref=e192] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e193]:
                - link "롤스티커" [ref=e194] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e195]:
                - link "판스티커" [ref=e196] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e197]:
                - link "홀로그램 스티커" [ref=e198] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e199]:
                - link "글자 커팅 스티커" [ref=e200] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e201]:
            - paragraph [ref=e202]: 주문 안내
            - list [ref=e203]:
              - listitem [ref=e204]:
                - link "주문 방법" [ref=e205] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e206]:
                - link "파일 가이드" [ref=e207] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e208]:
                - link "배송 안내" [ref=e209] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e210]:
                - link "재인쇄ㆍ환불안내" [ref=e211] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e212]:
                - link "자주 묻는 질문" [ref=e213] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e214]:
            - paragraph [ref=e215]: 혜택·지원
            - list [ref=e216]:
              - listitem [ref=e217]:
                - link "학교·공공기관 주문" [ref=e218] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e219]:
                - link "대량주문·기업 견적" [ref=e220] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e221]:
                - link "제휴·파트너십 문의" [ref=e222] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e223]:
            - paragraph [ref=e224]: 회사
            - list [ref=e225]:
              - listitem [ref=e226]:
                - link "브랜드 소개" [ref=e227] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e228]:
                - link "공지사항" [ref=e229] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e230]:
                - link "인재채용" [ref=e231] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e232]:
                - button "고객리뷰" [ref=e233] [cursor=pointer]
        - generic [ref=e234]:
          - generic [ref=e235]:
            - img "musticker logo" [ref=e236]
            - generic [ref=e237]: / 머스티커
          - generic [ref=e238]:
            - paragraph [ref=e239]: 고객센터
            - link "1899-5529" [ref=e240] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e241]:
              - paragraph [ref=e242]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e243]:
                - generic [ref=e244]: 구매 문의
                - link "sales@musticker.com" [ref=e245] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e246]:
            - link "Instagram" [ref=e247] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e249] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e251] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e253]:
        - separator [ref=e254]
        - generic [ref=e255]:
          - generic [ref=e257]:
            - paragraph [ref=e258]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e259]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e260]:
              - link "이용약관" [ref=e261] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e262] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e263] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e264] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e265]: © 2026 GLOPHICS Corp. All rights reserved.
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