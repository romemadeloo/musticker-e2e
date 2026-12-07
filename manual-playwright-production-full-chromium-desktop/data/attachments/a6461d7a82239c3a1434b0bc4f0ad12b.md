# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/navigation/storefront-smoke.spec.ts >> Storefront smoke >> MS-NAV-003 header search opens and finds hologram sticker content
- Location: tests/e2e/storefront/navigation/storefront-smoke.spec.ts:44:3

# Error details

```
Error: expect(locator).toBeFocused() failed

Locator: getByTestId('app-header-search-input')
Expected: focused
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeFocused" with timeout 10000ms
  - waiting for getByTestId('app-header-search-input')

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
    - dialog "상품 검색" [ref=e36]:
      - generic [ref=e37]:
        - generic [ref=e39]:
          - button "검색" [ref=e40] [cursor=pointer]:
            - img [ref=e41]
          - 'searchbox "상품명이나 용도로 검색해 보세요 (예: 자동차, 물병)" [active] [ref=e43]'
        - generic [ref=e45]:
          - generic [ref=e46]:
            - generic [ref=e47]:
              - heading "최근 검색" [level=3] [ref=e49]
              - generic [ref=e50]:
                - generic [ref=e51]:
                  - paragraph [ref=e52]: 최근 검색 내역이 없습니다.
                  - paragraph [ref=e53]:
                    - text: 어떤 제품을 주문할지 모르겠다면?
                    - text: "가장 인기 있는 스티커로 시작해 보세요:"
                - link "자유형 조각스티커 자유형 조각스티커" [ref=e54] [cursor=pointer]:
                  - /url: /kr/stickers/die-cut-sticker
                  - generic [ref=e55]:
                    - img "자유형 조각스티커" [ref=e56]
                    - generic [ref=e57]: 자유형 조각스티커
                  - img [ref=e58]
            - generic [ref=e60]:
              - heading "용도별 쇼핑" [level=3] [ref=e61]
              - generic [ref=e62]:
                - button "자동차 스티커" [ref=e63] [cursor=pointer]
                - button "물병 스티커" [ref=e64] [cursor=pointer]
                - button "카페 로고 스티커" [ref=e65] [cursor=pointer]
                - button "포장 스티커" [ref=e66] [cursor=pointer]
                - button "노트북 스티커" [ref=e67] [cursor=pointer]
                - button "선물 스티커" [ref=e68] [cursor=pointer]
          - generic [ref=e70]:
            - heading "인기 상품" [level=3] [ref=e72]
            - generic [ref=e73]:
              - link "자유형 조각스티커 자유형 조각스티커 PVC · 자유형" [ref=e74] [cursor=pointer]:
                - /url: /kr/stickers/die-cut-sticker
                - img "자유형 조각스티커" [ref=e76]
                - generic [ref=e77]:
                  - generic [ref=e78]: 자유형 조각스티커
                  - generic [ref=e79]: PVC · 자유형
              - link "자유형 판스티커 자유형 판스티커 PVC 판 · 자유형" [ref=e80] [cursor=pointer]:
                - /url: /kr/sheet-stickers/die-cut-sheet
                - img "자유형 판스티커" [ref=e82]
                - generic [ref=e83]:
                  - generic [ref=e84]: 자유형 판스티커
                  - generic [ref=e85]: PVC 판 · 자유형
              - link "직사각형 스티커 직사각형 스티커 PVC · 직사각형" [ref=e86] [cursor=pointer]:
                - /url: /kr/stickers/rectangle-sticker
                - img "직사각형 스티커" [ref=e88]
                - generic [ref=e89]:
                  - generic [ref=e90]: 직사각형 스티커
                  - generic [ref=e91]: PVC · 직사각형
              - link "판스티커 판스티커 PVC 판 · 자유형" [ref=e92] [cursor=pointer]:
                - /url: /kr/stickers/sticker-sheet
                - img "판스티커" [ref=e94]
                - generic [ref=e95]:
                  - generic [ref=e96]: 판스티커
                  - generic [ref=e97]: PVC 판 · 자유형
              - link "자유형 롤 스티커 자유형 롤 스티커 PVC 롤 · 자유형" [ref=e98] [cursor=pointer]:
                - /url: /kr/roll-stickers/die-cut-roll
                - img "자유형 롤 스티커" [ref=e100]
                - generic [ref=e101]:
                  - generic [ref=e102]: 자유형 롤 스티커
                  - generic [ref=e103]: PVC 롤 · 자유형
  - main [ref=e104]:
    - main [ref=e105]:
      - generic [ref=e107]:
        - generic:
          - img "스티커ㅋㅋㅋ, 이유가 있구나"
        - generic [ref=e108]:
          - generic [ref=e109]:
            - heading "스티커ㅋㅋㅋ, 이유가 있구나" [level=1] [ref=e110]:
              - text: 스티커ㅋㅋㅋ,
              - generic [ref=e111]: 이유가 있구나
            - paragraph [ref=e112]: 빠른데, 퀄리티까지 미쳤다
          - button "빠른 주문" [ref=e113] [cursor=pointer]:
            - generic [ref=e114]: 빠른 주문
      - generic [ref=e115]:
        - generic [ref=e117]:
          - link "스티커" [ref=e118] [cursor=pointer]:
            - /url: /kr/stickers/die-cut-sticker
            - img [ref=e120]
            - paragraph [ref=e121]: 스티커
          - link "롤스티커" [ref=e122] [cursor=pointer]:
            - /url: /kr/roll-stickers/die-cut-roll
            - img [ref=e124]
            - paragraph [ref=e125]: 롤스티커
          - link "판스티커" [ref=e126] [cursor=pointer]:
            - /url: /kr/stickers/sticker-sheet
            - img [ref=e128]
            - paragraph [ref=e129]: 판스티커
          - link "홀로그램" [ref=e130] [cursor=pointer]:
            - /url: /kr/stickers/hologram-sticker
            - img [ref=e132]
            - paragraph [ref=e133]: 홀로그램
          - link "글자 커팅 스티커" [ref=e134] [cursor=pointer]:
            - /url: /kr/stickers/vinyl-lettering
            - img [ref=e136]
            - paragraph [ref=e137]: 글자 커팅 스티커
        - generic [ref=e139]:
          - dialog "급해서 맡겼는데, 퀄리티 때문에 기억나는 스티커" [ref=e141]:
            - generic [ref=e142]:
              - button "음소거 해제" [ref=e144] [cursor=pointer]:
                - img [ref=e145]
              - generic:
                - slider "재생 위치"
                - button "전체화면":
                  - img
          - generic [ref=e147]:
            - heading "급해서 맡겼는데, 퀄리티 때문에 기억나는 스티커" [level=2] [ref=e148]:
              - text: 급해서 맡겼는데,
              - text: 퀄리티 때문에 기억나는 스티커
            - paragraph [ref=e149]: 파일만 첨부하면 시안이 전달되고, 승인 즉시 제작이 시작됩니다. 급한 작업이어도 색감·라인·마감까지 정교해 “여기 또 써야겠다”는 말이 나올 거예요. 우리는 빨리 만드는 게 아니라, 빠르게 ‘잘’ 만드는 것을 목표로 합니다.
        - region "고객 리뷰 캐러셀" [ref=e150]:
          - generic [ref=e151]:
            - generic [ref=e152]:
              - heading "사진 후기 362개, 만족도는 이미 증명됐어요" [level=2] [ref=e153]:
                - text: 사진 후기 362개,
                - text: 만족도는 이미 증명됐어요
              - generic [ref=e154]:
                - button "이전 리뷰로 이동" [disabled] [ref=e155]:
                  - img [ref=e156]
                  - generic [ref=e158]: 이전 리뷰로 이동
                - button "다음 리뷰로 이동" [ref=e159] [cursor=pointer]:
                  - img [ref=e160]
                  - generic [ref=e162]: 다음 리뷰로 이동
            - region "고객 리뷰 캐러셀" [ref=e163]:
              - generic [ref=e164]:
                - article "Review 1 of 16" [ref=e165] [cursor=pointer]:
                  - generic [ref=e166]:
                    - img "김동****" [ref=e167]
                    - img "AI-generated image" [ref=e168]
                  - generic [ref=e169]:
                    - generic [ref=e170]:
                      - heading "김동****" [level=3] [ref=e172]
                      - paragraph [ref=e173]: 너무 만족스럽게 사용했습니다. 다소 촉박한 일정으로 제작하게 되었는데 예정대로 배송도 잘 받았고 스티커도 예쁘게 잘 인쇄되었어요!
                    - generic [ref=e174]:
                      - img [ref=e175]
                      - img [ref=e177]
                      - img [ref=e179]
                      - img [ref=e181]
                      - img [ref=e183]
                      - generic [ref=e185]: 2026-12-07
                - article "Review 2 of 16" [ref=e186] [cursor=pointer]:
                  - img "안휘****" [ref=e188]
                  - generic [ref=e189]:
                    - generic [ref=e190]:
                      - heading "안휘****" [level=3] [ref=e192]
                      - paragraph [ref=e193]: 웹사이트에서 원하던 대로 주문하는 방법이 복잡하지 않아 편했고 빠르게 받아볼 수 있었습니다. 모니터로 보던 시안 그대로 색감이 또렷하게 잘 나왔고 소재 자체가 잘 찢어지지 않는 소재라 아주 튼튼합니다. 가격이 상당히 싸서 크게 기대 하지 않고 소량만 주문 했는데 더 주문해도 됐었을 거 같아요. 가격도 착하고 퀄리티도 너무 좋습니다.
                    - generic [ref=e194]:
                      - img [ref=e195]
                      - img [ref=e197]
                      - img [ref=e199]
                      - img [ref=e201]
                      - img [ref=e203]
                      - generic [ref=e205]: 2026-12-06
                - article "Review 3 of 16" [ref=e206] [cursor=pointer]:
                  - img "Se****" [ref=e208]
                  - generic [ref=e209]:
                    - generic [ref=e210]:
                      - heading "Se****" [level=3] [ref=e212]
                      - paragraph [ref=e213]: 결과물도 배송도 정말 감사합니다 친절한 상담덕분에 잘나온것같습니다
                    - generic [ref=e214]:
                      - img [ref=e215]
                      - img [ref=e217]
                      - img [ref=e219]
                      - img [ref=e221]
                      - img [ref=e223]
                      - generic [ref=e225]: 2026-12-05
                - article "Review 4 of 16" [ref=e226] [cursor=pointer]:
                  - img "박정****" [ref=e228]
                  - generic [ref=e229]:
                    - generic [ref=e230]:
                      - heading "박정****" [level=3] [ref=e232]
                      - paragraph [ref=e233]: 잘 받았습니다 너무 감사합니다~
                    - generic [ref=e234]:
                      - img [ref=e235]
                      - img [ref=e237]
                      - img [ref=e239]
                      - img [ref=e241]
                      - img [ref=e243]
                      - generic [ref=e245]: 2026-12-05
                - article "Review 5 of 16" [ref=e246] [cursor=pointer]:
                  - generic [ref=e247]:
                    - img "강선****" [ref=e248]
                    - img "AI-generated image" [ref=e249]
                  - generic [ref=e250]:
                    - generic [ref=e251]:
                      - heading "강선****" [level=3] [ref=e253]
                      - paragraph [ref=e254]: 파일 규격 검토도 해주시고 직접 칼선도 넣어주셔서 처음 해보는데도 만족스러운 결과물을 받았어요. 제가 견적 여러군데 해봤는데 가격도 제일 합리적이었습니다. 강력 추천합니다.
                    - generic [ref=e255]:
                      - img [ref=e256]
                      - img [ref=e258]
                      - img [ref=e260]
                      - img [ref=e262]
                      - img [ref=e264]
                      - generic [ref=e266]: 2026-12-05
                - article "Review 6 of 16" [ref=e267] [cursor=pointer]:
                  - img "서승****" [ref=e269]
                  - generic [ref=e270]:
                    - generic [ref=e271]:
                      - heading "서승****" [level=3] [ref=e273]
                      - paragraph [ref=e274]: 일주일도 안되는 기간에 스티커 주문제작 해주는 데가 잘 없어서 좀 난감했는데 여기는 되게 빠른것 같아서 주문했어요. 실제로 엄청 빨리왔습니다 정말 감사합니다~ 시안 확정도 직접 빠르게 할 수 있어서 정말 편했어요!!
                    - generic [ref=e275]:
                      - img [ref=e276]
                      - img [ref=e278]
                      - img [ref=e280]
                      - img [ref=e282]
                      - img [ref=e284]
                      - generic [ref=e286]: 2026-12-04
                - article "Review 7 of 16" [ref=e287] [cursor=pointer]:
                  - img "최예****" [ref=e289]
                  - generic [ref=e290]:
                    - generic [ref=e291]:
                      - heading "최예****" [level=3] [ref=e293]
                      - paragraph [ref=e294]: 생각보다 예쁘게 나와서 졸전 기프트로 잘 썼습니다!
                    - generic [ref=e295]:
                      - img [ref=e296]
                      - img [ref=e298]
                      - img [ref=e300]
                      - img [ref=e302]
                      - img [ref=e304]
                      - generic [ref=e306]: 2026-12-04
                - article "Review 8 of 16" [ref=e307] [cursor=pointer]:
                  - img "정은****" [ref=e309]
                  - generic [ref=e310]:
                    - generic [ref=e311]:
                      - heading "정은****" [level=3] [ref=e313]
                      - paragraph [ref=e314]: 주문 과정이 정말 간편해서 좋았고 화면으로 보던 시안과 실물이 거의 똑같이 나와서 만족스러웠어요. 인쇄 품질도 선명하고 소재 자체가 튼튼해서 오랫동안 깔끔하게 쓸 수 있을 것 같아요.
                    - generic [ref=e315]:
                      - img [ref=e316]
                      - img [ref=e318]
                      - img [ref=e320]
                      - img [ref=e322]
                      - img [ref=e324]
                      - generic [ref=e326]: 2026-12-04
                - article "Review 9 of 16" [ref=e327] [cursor=pointer]:
                  - img "정은****" [ref=e329]
                  - generic [ref=e330]:
                    - generic [ref=e331]:
                      - heading "정은****" [level=3] [ref=e333]
                      - paragraph [ref=e334]: 주문 과정이 정말 간편해서 좋았고 시안과 거의 똑같이 나와서 만족스러웠습니다. 인쇄 품질도 선명하고 소재가 튼튼해서 오래 쓸 수 있을 것 같아요. 다음에 필요하면 또 주문할게요.
                    - generic [ref=e335]:
                      - img [ref=e336]
                      - img [ref=e338]
                      - img [ref=e340]
                      - img [ref=e342]
                      - img [ref=e344]
                      - generic [ref=e346]: 2026-12-04
                - article "Review 10 of 16" [ref=e347] [cursor=pointer]:
                  - img "정은****" [ref=e349]
                  - generic [ref=e350]:
                    - generic [ref=e351]:
                      - heading "정은****" [level=3] [ref=e353]
                      - paragraph [ref=e354]: 주문 과정이 정말 간편해서 좋았고 배송도 빠르게 도착했어요. 인쇄 품질이 선명하고 튼튼한 소재라 화면에서 보던 시안과 거의 똑같아서 가성비 최고예요.
                    - generic [ref=e355]:
                      - img [ref=e356]
                      - img [ref=e358]
                      - img [ref=e360]
                      - img [ref=e362]
                      - img [ref=e364]
                      - generic [ref=e366]: 2026-12-04
                - article "Review 11 of 16" [ref=e367] [cursor=pointer]:
                  - img "정은****" [ref=e369]
                  - generic [ref=e370]:
                    - generic [ref=e371]:
                      - heading "정은****" [level=3] [ref=e373]
                      - paragraph [ref=e374]: 한달에 벌써 다섯번째 주문 견적도 빨리 주시고 응대도 빠르고 친절하시고 알아서 센스있게 해주시는 곳입니다. 최고
                    - generic [ref=e375]:
                      - img [ref=e376]
                      - img [ref=e378]
                      - img [ref=e380]
                      - img [ref=e382]
                      - img [ref=e384]
                      - generic [ref=e386]: 2026-12-04
                - article "Review 12 of 16" [ref=e387] [cursor=pointer]:
                  - img "홍진****" [ref=e389]
                  - generic [ref=e390]:
                    - generic [ref=e391]:
                      - heading "홍진****" [level=3] [ref=e393]
                      - paragraph [ref=e394]: 생각했던 퀄리티보다 훨씬 좋고 가격도 싸고 배송도 빠르고 여기서 시키길 잘했다고 생각이 듭니다 만족합니다
                    - generic [ref=e395]:
                      - img [ref=e396]
                      - img [ref=e398]
                      - img [ref=e400]
                      - img [ref=e402]
                      - img [ref=e404]
                      - generic [ref=e406]: 2026-12-04
                - article "Review 13 of 16" [ref=e407] [cursor=pointer]:
                  - img "엄태****" [ref=e409]
                  - generic [ref=e410]:
                    - generic [ref=e411]:
                      - heading "엄태****" [level=3] [ref=e413]
                      - paragraph [ref=e414]: 주문 방법도 간편하고 배송도 정말 빨라서 좋았습니다. 인쇄 품질이 원본 시안과 똑같이 선명하고 소재도 튼튼해서 가격 대비 정말 만족스럽습니다. 다음에도 필요할 때 망설임 없이 여기서 다시 주문할 것 같아요.
                    - generic [ref=e415]:
                      - img [ref=e416]
                      - img [ref=e418]
                      - img [ref=e420]
                      - img [ref=e422]
                      - img [ref=e424]
                      - generic [ref=e426]: 2026-12-03
                - article "Review 14 of 16" [ref=e427] [cursor=pointer]:
                  - img "엄태****" [ref=e429]
                  - generic [ref=e430]:
                    - generic [ref=e431]:
                      - heading "엄태****" [level=3] [ref=e433]
                      - paragraph [ref=e434]: 새로운 브랜드로 런칭한 머스티커에서 직접 시안 만들고 뽑아봤는데 너무 편하고 기존과 다른 재질 느낌이지만 똑같은 방수와 방오성 그리고 더 얇아졌지만 쫀쫀한 재질로 바뀌어서 매우 만족스럽습니다!
                    - generic [ref=e435]:
                      - img [ref=e436]
                      - img [ref=e438]
                      - img [ref=e440]
                      - img [ref=e442]
                      - img [ref=e444]
                      - generic [ref=e446]: 2026-12-03
                - article "Review 15 of 16" [ref=e447] [cursor=pointer]:
                  - generic [ref=e448]:
                    - img "전준****" [ref=e449]
                    - img "AI-generated image" [ref=e450]
                  - generic [ref=e451]:
                    - generic [ref=e452]:
                      - heading "전준****" [level=3] [ref=e454]
                      - paragraph [ref=e455]: 인쇄 품질이 정말 선명하고 시안과 거의 똑같이 나와서 아주 만족스럽습니다. 배송도 생각보다 훨씬 빨라서 더 마음에 들었어요. 다음에도 필요할 때 여기서 주문하려고 합니다.
                    - generic [ref=e456]:
                      - img [ref=e457]
                      - img [ref=e459]
                      - img [ref=e461]
                      - img [ref=e463]
                      - img [ref=e465]
                      - generic [ref=e467]: 2026-12-02
                - article "Review 16 of 16" [ref=e468] [cursor=pointer]:
                  - img "전상****" [ref=e470]
                  - generic [ref=e471]:
                    - generic [ref=e472]:
                      - heading "전상****" [level=3] [ref=e474]
                      - paragraph [ref=e475]: 너무너무 만족합니다! 한번 더 주문하려구요
                    - generic [ref=e476]:
                      - img [ref=e477]
                      - img [ref=e479]
                      - img [ref=e481]
                      - img [ref=e483]
                      - img [ref=e485]
                      - generic [ref=e487]: 2026-12-02
        - generic [ref=e489]:
          - article [ref=e490]:
            - img "100% 품질 보장" [ref=e492]
            - generic [ref=e493]:
              - heading "100% 품질 보장" [level=3] [ref=e494]
              - paragraph [ref=e495]: 문제가 생기면 변명하지 않습니다 재인쇄 또는 환불까지 끝까지 책임집니다
          - article [ref=e496]:
            - img "오늘 제작 · 내일 발송" [ref=e498]
            - generic [ref=e499]:
              - heading "오늘 제작 · 내일 발송" [level=3] [ref=e500]
              - paragraph [ref=e501]: 디자인 승인 후 바로 제작이 시작되며, 승인이 빠를수록 다음 날 바로 출고됩니다
          - article [ref=e502]:
            - img "5만원 이상 무료배송" [ref=e504]
            - generic [ref=e505]:
              - heading "5만원 이상 무료배송" [level=3] [ref=e506]
              - paragraph [ref=e507]: 기본 배송비는 3,000원이며, 5만원 이상 주문 시 무료배송입니다
    - navigation "네이버 톡톡으로 문의하기" [ref=e508]:
      - link "카카오채널로 문의하기" [ref=e509] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e511]
      - link "네이버 톡톡 으로 문의하기" [ref=e512] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e514]
      - button "이메일로 문의하기" [ref=e515] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e517]
  - contentinfo [ref=e518]:
    - generic [ref=e521]:
      - heading "처음 주문해도 걱정할 필요 없어요" [level=2] [ref=e522]
      - generic [ref=e523]:
        - button "제작 문의하기" [ref=e524] [cursor=pointer]:
          - generic [ref=e525]: 제작 문의하기
        - button "바로 주문하기" [ref=e526] [cursor=pointer]:
          - generic [ref=e527]: 바로 주문하기
    - generic [ref=e530]:
      - generic [ref=e531]:
        - generic [ref=e532]:
          - generic [ref=e533]:
            - paragraph [ref=e534]: 제품
            - list [ref=e535]:
              - listitem [ref=e536]:
                - link "스티커" [ref=e537] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e538]:
                - link "롤스티커" [ref=e539] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e540]:
                - link "판스티커" [ref=e541] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e542]:
                - link "홀로그램 스티커" [ref=e543] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e544]:
                - link "글자 커팅 스티커" [ref=e545] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e546]:
            - paragraph [ref=e547]: 주문 안내
            - list [ref=e548]:
              - listitem [ref=e549]:
                - link "주문 방법" [ref=e550] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e551]:
                - link "파일 가이드" [ref=e552] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e553]:
                - link "배송 안내" [ref=e554] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e555]:
                - link "재인쇄ㆍ환불안내" [ref=e556] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e557]:
                - link "자주 묻는 질문" [ref=e558] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e559]:
            - paragraph [ref=e560]: 혜택·지원
            - list [ref=e561]:
              - listitem [ref=e562]:
                - link "학교·공공기관 주문" [ref=e563] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e564]:
                - link "대량주문·기업 견적" [ref=e565] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e566]:
                - link "제휴·파트너십 문의" [ref=e567] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e568]:
            - paragraph [ref=e569]: 회사
            - list [ref=e570]:
              - listitem [ref=e571]:
                - link "브랜드 소개" [ref=e572] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e573]:
                - link "공지사항" [ref=e574] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e575]:
                - link "인재채용" [ref=e576] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e577]:
                - button "고객리뷰" [ref=e578] [cursor=pointer]
        - generic [ref=e579]:
          - generic [ref=e580]:
            - img "musticker logo" [ref=e581]
            - generic [ref=e582]: / 머스티커
          - generic [ref=e583]:
            - paragraph [ref=e584]: 고객센터
            - link "1899-5529" [ref=e585] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e586]:
              - paragraph [ref=e587]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e588]:
                - generic [ref=e589]: 구매 문의
                - link "sales@musticker.com" [ref=e590] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e591]:
            - link "Instagram" [ref=e592] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e594] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e596] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e598]:
        - separator [ref=e599]
        - generic [ref=e600]:
          - generic [ref=e602]:
            - paragraph [ref=e603]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e604]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e605]:
              - link "이용약관" [ref=e606] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e607] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e608] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e609] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e610]: © 2026 GLOPHICS Corp. All rights reserved.
```

# Test source

```ts
  1  | import type { Locator, Page } from '@playwright/test';
  2  | import { expect } from '@playwright/test';
  3  | import { v2Products } from '../../fixtures/storefront-data.js';
  4  | 
  5  | export class SearchDialog {
  6  |   readonly page: Page;
  7  |   readonly dialog: Locator;
  8  |   readonly input: Locator;
  9  | 
  10 |   constructor(page: Page) {
  11 |     this.page = page;
  12 |     this.dialog = page.getByRole('dialog', { name: '상품 검색' });
  13 |     this.input = page.getByTestId('app-header-search-input');
  14 |   }
  15 | 
  16 |   async expectVisible(): Promise<void> {
  17 |     await expect(this.dialog).toBeVisible();
> 18 |     await expect(this.input).toBeFocused();
     |                              ^ Error: expect(locator).toBeFocused() failed
  19 |   }
  20 | 
  21 |   async isVisible(options?: { timeout?: number }): Promise<boolean> {
  22 |     await this.dialog.waitFor({ state: 'visible', timeout: options?.timeout ?? 10_000 }).catch(() => undefined);
  23 |     return this.dialog.isVisible().catch(() => false);
  24 |   }
  25 | 
  26 |   async expectEmptyRecentState(): Promise<void> {
  27 |     await expect(this.dialog.getByText('최근 검색 내역이 없습니다')).toBeVisible();
  28 |   }
  29 | 
  30 |   async searchFor(query: string): Promise<void> {
  31 |     await this.input.fill(query);
  32 |     await this.input.press('Enter');
  33 |   }
  34 | 
  35 |   async expectDieCutStickerResults(): Promise<void> {
  36 |     await expect(this.dieCutStickerResult()).toBeVisible();
  37 |   }
  38 | 
  39 |   async expectNoResultsHidden(): Promise<void> {
  40 |     await expect(this.page.getByTestId('app-header-search-empty-result')).toBeHidden();
  41 |   }
  42 | 
  43 |   async expectClosed(): Promise<void> {
  44 |     await expect(this.dialog).toBeHidden();
  45 |   }
  46 | 
  47 |   async expectNoResults(): Promise<void> {
  48 |     await expect(this.page.getByTestId('app-header-search-empty-result')).toBeVisible();
  49 |     await expect(this.dialog.getByText(/\uac80\uc0c9 \uacb0\uacfc\uac00 \uc5c6\uc2b5\ub2c8\ub2e4|No results/i)).toBeVisible();
  50 |     await expect(this.searchResults()).toHaveCount(0);
  51 |   }
  52 | 
  53 |   async chooseDieCutSticker(): Promise<void> {
  54 |     await this.dieCutStickerResult().click();
  55 | 
  56 |     await expect(this.page).toHaveURL(/\/kr\/stickers\/die-cut-sticker\/?$/);
  57 |     await expect(this.page.getByRole('heading', { level: 1, name: v2Products.dieCutSticker.heading, exact: true })).toBeVisible();
  58 |   }
  59 | 
  60 |   async closeWithEscape(): Promise<void> {
  61 |     await this.page.keyboard.press('Escape');
  62 |     await expect(this.dialog).toBeHidden();
  63 |   }
  64 | 
  65 |   async closeWithButton(): Promise<void> {
  66 |     await this.dialog.getByRole('button', { name: '닫기' }).click();
  67 |     await expect(this.dialog).toBeHidden();
  68 |   }
  69 | 
  70 |   private dieCutStickerResult(): Locator {
  71 |     return this.page
  72 |       .getByTestId('app-header-search-result-stickers:die-cut-sticker-button')
  73 |       .or(this.dialog.getByRole('button', { name: /다이컷 스티커|자유형 (조각)?스티커/ }).first())
  74 |       .first();
  75 |   }
  76 | 
  77 |   private searchResults(): Locator {
  78 |     return this.dialog.locator('[data-testid^="app-header-search-result-"]');
  79 |   }
  80 | }
  81 | 
```