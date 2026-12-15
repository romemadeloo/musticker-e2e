# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/cart/cart-lifecycle.spec.ts >> Cart lifecycle >> with items >> MS-CRT-003 a guest cart survives a full page reload @smoke
- Location: tests/e2e/storefront/cart/cart-lifecycle.spec.ts:95:5

# Error details

```
Error: Unexpected browser console errors or warnings

expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 6

- Array []
+ Array [
+   "[error] Failed to load resource: net::ERR_BLOCKED_BY_RESPONSE.NotSameOrigin",
+   "[error] Failed to load resource: net::ERR_BLOCKED_BY_RESPONSE.NotSameOrigin",
+   "[error] Failed to load resource: net::ERR_BLOCKED_BY_RESPONSE.NotSameOrigin",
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
          - generic [ref=e20]:
            - button "장바구니" [ref=e21] [cursor=pointer]:
              - img [ref=e22]
            - generic: "1"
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
        - link "스튜디오 에디터" [ref=e34] [cursor=pointer]:
          - /url: /kr/studio
  - main [ref=e35]:
    - generic [ref=e37]:
      - generic [ref=e38]:
        - heading "내 장바구니" [level=1] [ref=e39]
        - link "쇼핑 계속하기" [ref=e40] [cursor=pointer]:
          - /url: /kr/stickers
          - img [ref=e41]
          - text: 쇼핑 계속하기
      - generic [ref=e43]:
        - generic [ref=e44]:
          - generic [ref=e45]:
            - generic [ref=e46] [cursor=pointer]:
              - 'checkbox "전체 선택 : 1개 상품" [checked] [ref=e47]'
              - img [ref=e49]
              - generic [ref=e51]: "전체 선택 : 1개 상품"
            - button "삭제" [ref=e52] [cursor=pointer]:
              - generic [ref=e53]:
                - img [ref=e54]
                - text: 삭제
          - generic [ref=e56]:
            - generic [ref=e57]: 상품
            - generic [ref=e58]: 수량
            - generic [ref=e59]: 가격
          - article [ref=e61]:
            - generic [ref=e62] [cursor=pointer]:
              - checkbox [checked] [ref=e63]
              - img [ref=e65]
            - generic [ref=e67]:
              - generic [ref=e68]:
                - generic [ref=e69]:
                  - button "자유형 조각스티커" [ref=e71] [cursor=pointer]:
                    - img "자유형 조각스티커" [ref=e72]
                    - img [ref=e74]
                  - generic [ref=e76]:
                    - heading "자유형 조각스티커" [level=3] [ref=e77]
                    - paragraph [ref=e78]: 70x70mm
                    - button "이미지 추가" [ref=e79] [cursor=pointer]:
                      - generic [ref=e80]: 이미지 추가
                - button "사이즈 변경" [ref=e82] [cursor=pointer]:
                  - generic [ref=e83]: 사이즈 변경
              - generic [ref=e84]:
                - button "100개" [ref=e87] [cursor=pointer]:
                  - generic [ref=e88]: 100개
                  - img [ref=e89]
                - strong [ref=e91]: 31,200원
            - button "상품 삭제" [ref=e92] [cursor=pointer]:
              - img [ref=e93]
              - generic [ref=e95]: 상품 삭제
        - complementary [ref=e96]:
          - generic [ref=e97]:
            - heading "주문 요약" [level=2] [ref=e99]
            - generic [ref=e100]:
              - generic [ref=e101]:
                - generic [ref=e102]:
                  - img [ref=e104]
                  - generic [ref=e106]:
                    - strong [ref=e107]: 18,800원
                    - text: 만 더 담으면 무료배송
                - progressbar "무료배송 진행률" [ref=e108]
                - generic [ref=e110]:
                  - generic [ref=e111]: 31,200원
                  - generic [ref=e112]: 50,000원 이상 무료배송
              - generic [ref=e113]:
                - generic [ref=e114]: 합계
                - strong [ref=e115]: 31,200원
              - paragraph [ref=e116]:
                - generic [ref=e117]: 예상 발송일
                - generic [ref=e118]: 2026년 12월 16일 (수)
              - generic [ref=e119]:
                - button "주문하기 (1)" [ref=e120] [cursor=pointer]:
                  - generic [ref=e121]: 주문하기 (1)
                - paragraph [ref=e122]: 배송비 및 할인은 결제 시 적용됩니다.
    - navigation "네이버 톡톡으로 문의하기" [ref=e123]:
      - link "카카오채널로 문의하기" [ref=e124] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e126]
      - link "네이버 톡톡 으로 문의하기" [ref=e127] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e129]
      - button "이메일로 문의하기" [ref=e130] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e132]
  - contentinfo [ref=e133]:
    - generic [ref=e136]:
      - generic [ref=e137]:
        - generic [ref=e138]:
          - generic [ref=e139]:
            - paragraph [ref=e140]: 제품
            - list [ref=e141]:
              - listitem [ref=e142]:
                - link "스티커" [ref=e143] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e144]:
                - link "롤스티커" [ref=e145] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e146]:
                - link "판스티커" [ref=e147] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e148]:
                - link "홀로그램 스티커" [ref=e149] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e150]:
                - link "글자 커팅 스티커" [ref=e151] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e152]:
            - paragraph [ref=e153]: 주문 안내
            - list [ref=e154]:
              - listitem [ref=e155]:
                - link "주문 방법" [ref=e156] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e157]:
                - link "파일 가이드" [ref=e158] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e159]:
                - link "배송 안내" [ref=e160] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e161]:
                - link "재인쇄ㆍ환불안내" [ref=e162] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e163]:
                - link "자주 묻는 질문" [ref=e164] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e165]:
            - paragraph [ref=e166]: 혜택·지원
            - list [ref=e167]:
              - listitem [ref=e168]:
                - link "학교·공공기관 주문" [ref=e169] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e170]:
                - link "대량주문·기업 견적" [ref=e171] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e172]:
                - link "제휴·파트너십 문의" [ref=e173] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e174]:
            - paragraph [ref=e175]: 회사
            - list [ref=e176]:
              - listitem [ref=e177]:
                - link "브랜드 소개" [ref=e178] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e179]:
                - link "공지사항" [ref=e180] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e181]:
                - link "인재채용" [ref=e182] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e183]:
                - button "고객리뷰" [ref=e184] [cursor=pointer]
        - generic [ref=e185]:
          - generic [ref=e186]:
            - img "musticker logo" [ref=e187]
            - generic [ref=e188]: / 머스티커
          - generic [ref=e189]:
            - paragraph [ref=e190]: 고객센터
            - link "1899-5529" [ref=e191] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e192]:
              - paragraph [ref=e193]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e194]:
                - generic [ref=e195]: 구매 문의
                - link "sales@musticker.com" [ref=e196] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e197]:
            - link "Instagram" [ref=e198] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e200] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e202] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e204]:
        - separator [ref=e205]
        - generic [ref=e206]:
          - generic [ref=e208]:
            - paragraph [ref=e209]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e210]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e211]:
              - link "이용약관" [ref=e212] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e213] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e214] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e215] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e216]: © 2026 GLOPHICS Corp. All rights reserved.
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