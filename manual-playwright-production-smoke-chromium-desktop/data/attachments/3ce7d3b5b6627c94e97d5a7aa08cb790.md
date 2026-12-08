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
        - generic [ref=e38]:
          - generic [ref=e39]:
            - button "검색" [ref=e40] [cursor=pointer]:
              - img [ref=e41]
            - 'searchbox "상품명이나 용도로 검색해 보세요 (예: 자동차, 물병)" [active] [ref=e43]'
          - button "검색 닫기" [ref=e44] [cursor=pointer]:
            - img [ref=e45]
        - generic [ref=e48]:
          - generic [ref=e49]:
            - generic [ref=e50]:
              - heading "최근 검색" [level=3] [ref=e52]
              - generic [ref=e53]:
                - generic [ref=e54]:
                  - paragraph [ref=e55]: 최근 검색 내역이 없습니다.
                  - paragraph [ref=e56]:
                    - text: 어떤 제품을 주문할지 모르겠다면?
                    - text: "가장 인기 있는 스티커로 시작해 보세요:"
                - link "자유형 조각스티커 자유형 조각스티커" [ref=e57] [cursor=pointer]:
                  - /url: /kr/stickers/die-cut-sticker
                  - generic [ref=e58]:
                    - img "자유형 조각스티커" [ref=e59]
                    - generic [ref=e60]: 자유형 조각스티커
                  - img [ref=e61]
            - generic [ref=e63]:
              - heading "용도별 쇼핑" [level=3] [ref=e64]
              - generic [ref=e65]:
                - button "자동차 스티커" [ref=e66] [cursor=pointer]
                - button "물병 스티커" [ref=e67] [cursor=pointer]
                - button "카페 로고 스티커" [ref=e68] [cursor=pointer]
                - button "포장 스티커" [ref=e69] [cursor=pointer]
                - button "노트북 스티커" [ref=e70] [cursor=pointer]
                - button "선물 스티커" [ref=e71] [cursor=pointer]
          - generic [ref=e73]:
            - heading "인기 상품" [level=3] [ref=e75]
            - generic [ref=e76]:
              - link "자유형 조각스티커 자유형 조각스티커 PVC · 자유형" [ref=e77] [cursor=pointer]:
                - /url: /kr/stickers/die-cut-sticker
                - img "자유형 조각스티커" [ref=e79]
                - generic [ref=e80]:
                  - generic [ref=e81]: 자유형 조각스티커
                  - generic [ref=e82]: PVC · 자유형
              - link "자유형 판스티커 자유형 판스티커 PVC 판 · 자유형" [ref=e83] [cursor=pointer]:
                - /url: /kr/sheet-stickers/die-cut-sheet
                - img "자유형 판스티커" [ref=e85]
                - generic [ref=e86]:
                  - generic [ref=e87]: 자유형 판스티커
                  - generic [ref=e88]: PVC 판 · 자유형
              - link "직사각형 스티커 직사각형 스티커 PVC · 직사각형" [ref=e89] [cursor=pointer]:
                - /url: /kr/stickers/rectangle-sticker
                - img "직사각형 스티커" [ref=e91]
                - generic [ref=e92]:
                  - generic [ref=e93]: 직사각형 스티커
                  - generic [ref=e94]: PVC · 직사각형
              - link "판스티커 판스티커 PVC 판 · 자유형" [ref=e95] [cursor=pointer]:
                - /url: /kr/stickers/sticker-sheet
                - img "판스티커" [ref=e97]
                - generic [ref=e98]:
                  - generic [ref=e99]: 판스티커
                  - generic [ref=e100]: PVC 판 · 자유형
              - link "자유형 롤 스티커 자유형 롤 스티커 PVC 롤 · 자유형" [ref=e101] [cursor=pointer]:
                - /url: /kr/roll-stickers/die-cut-roll
                - img "자유형 롤 스티커" [ref=e103]
                - generic [ref=e104]:
                  - generic [ref=e105]: 자유형 롤 스티커
                  - generic [ref=e106]: PVC 롤 · 자유형
  - main [ref=e107]:
    - main [ref=e108]:
      - generic [ref=e110]:
        - generic:
          - img "스티커ㅋㅋㅋ, 이유가 있구나"
        - generic [ref=e111]:
          - generic [ref=e112]:
            - heading "스티커ㅋㅋㅋ, 이유가 있구나" [level=1] [ref=e113]:
              - text: 스티커ㅋㅋㅋ,
              - generic [ref=e114]: 이유가 있구나
            - paragraph [ref=e115]: 빠른데, 퀄리티까지 미쳤다
          - button "빠른 주문" [ref=e116] [cursor=pointer]:
            - generic [ref=e117]: 빠른 주문
      - generic [ref=e118]:
        - generic [ref=e120]:
          - link "스티커" [ref=e121] [cursor=pointer]:
            - /url: /kr/stickers/die-cut-sticker
            - img [ref=e123]
            - paragraph [ref=e124]: 스티커
          - link "롤스티커" [ref=e125] [cursor=pointer]:
            - /url: /kr/roll-stickers/die-cut-roll
            - img [ref=e127]
            - paragraph [ref=e128]: 롤스티커
          - link "판스티커" [ref=e129] [cursor=pointer]:
            - /url: /kr/stickers/sticker-sheet
            - img [ref=e131]
            - paragraph [ref=e132]: 판스티커
          - link "홀로그램" [ref=e133] [cursor=pointer]:
            - /url: /kr/stickers/hologram-sticker
            - img [ref=e135]
            - paragraph [ref=e136]: 홀로그램
          - link "글자 커팅 스티커" [ref=e137] [cursor=pointer]:
            - /url: /kr/stickers/vinyl-lettering
            - img [ref=e139]
            - paragraph [ref=e140]: 글자 커팅 스티커
        - generic [ref=e142]:
          - dialog "급해서 맡겼는데, 퀄리티 때문에 기억나는 스티커" [ref=e144]:
            - generic [ref=e145]:
              - button "음소거 해제" [ref=e147] [cursor=pointer]:
                - img [ref=e148]
              - generic:
                - slider "재생 위치"
                - button "전체화면":
                  - img
          - generic [ref=e150]:
            - heading "급해서 맡겼는데, 퀄리티 때문에 기억나는 스티커" [level=2] [ref=e151]:
              - text: 급해서 맡겼는데,
              - text: 퀄리티 때문에 기억나는 스티커
            - paragraph [ref=e152]: 파일만 첨부하면 시안이 전달되고, 승인 즉시 제작이 시작됩니다. 급한 작업이어도 색감·라인·마감까지 정교해 “여기 또 써야겠다”는 말이 나올 거예요. 우리는 빨리 만드는 게 아니라, 빠르게 ‘잘’ 만드는 것을 목표로 합니다.
        - region "고객 리뷰 캐러셀" [ref=e153]:
          - generic [ref=e154]:
            - generic [ref=e155]:
              - heading "사진 후기 362개, 만족도는 이미 증명됐어요" [level=2] [ref=e156]:
                - text: 사진 후기 362개,
                - text: 만족도는 이미 증명됐어요
              - generic [ref=e157]:
                - button "이전 리뷰로 이동" [disabled] [ref=e158]:
                  - img [ref=e159]
                  - generic [ref=e161]: 이전 리뷰로 이동
                - button "다음 리뷰로 이동" [ref=e162] [cursor=pointer]:
                  - img [ref=e163]
                  - generic [ref=e165]: 다음 리뷰로 이동
            - region "고객 리뷰 캐러셀" [ref=e166]:
              - generic [ref=e167]:
                - article "Review 1 of 16" [ref=e168] [cursor=pointer]:
                  - generic [ref=e169]:
                    - img "김동****" [ref=e170]
                    - img "AI-generated image" [ref=e171]
                  - generic [ref=e172]:
                    - generic [ref=e173]:
                      - heading "김동****" [level=3] [ref=e175]
                      - paragraph [ref=e176]: 너무 만족스럽게 사용했습니다. 다소 촉박한 일정으로 제작하게 되었는데 예정대로 배송도 잘 받았고 스티커도 예쁘게 잘 인쇄되었어요!
                    - generic [ref=e177]:
                      - img [ref=e178]
                      - img [ref=e180]
                      - img [ref=e182]
                      - img [ref=e184]
                      - img [ref=e186]
                      - generic [ref=e188]: 2026-12-07
                - article "Review 2 of 16" [ref=e189] [cursor=pointer]:
                  - img "안휘****" [ref=e191]
                  - generic [ref=e192]:
                    - generic [ref=e193]:
                      - heading "안휘****" [level=3] [ref=e195]
                      - paragraph [ref=e196]: 웹사이트에서 원하던 대로 주문하는 방법이 복잡하지 않아 편했고 빠르게 받아볼 수 있었습니다. 모니터로 보던 시안 그대로 색감이 또렷하게 잘 나왔고 소재 자체가 잘 찢어지지 않는 소재라 아주 튼튼합니다. 가격이 상당히 싸서 크게 기대 하지 않고 소량만 주문 했는데 더 주문해도 됐었을 거 같아요. 가격도 착하고 퀄리티도 너무 좋습니다.
                    - generic [ref=e197]:
                      - img [ref=e198]
                      - img [ref=e200]
                      - img [ref=e202]
                      - img [ref=e204]
                      - img [ref=e206]
                      - generic [ref=e208]: 2026-12-06
                - article "Review 3 of 16" [ref=e209] [cursor=pointer]:
                  - img "Se****" [ref=e211]
                  - generic [ref=e212]:
                    - generic [ref=e213]:
                      - heading "Se****" [level=3] [ref=e215]
                      - paragraph [ref=e216]: 결과물도 배송도 정말 감사합니다 친절한 상담덕분에 잘나온것같습니다
                    - generic [ref=e217]:
                      - img [ref=e218]
                      - img [ref=e220]
                      - img [ref=e222]
                      - img [ref=e224]
                      - img [ref=e226]
                      - generic [ref=e228]: 2026-12-05
                - article "Review 4 of 16" [ref=e229] [cursor=pointer]:
                  - img "박정****" [ref=e231]
                  - generic [ref=e232]:
                    - generic [ref=e233]:
                      - heading "박정****" [level=3] [ref=e235]
                      - paragraph [ref=e236]: 잘 받았습니다 너무 감사합니다~
                    - generic [ref=e237]:
                      - img [ref=e238]
                      - img [ref=e240]
                      - img [ref=e242]
                      - img [ref=e244]
                      - img [ref=e246]
                      - generic [ref=e248]: 2026-12-05
                - article "Review 5 of 16" [ref=e249] [cursor=pointer]:
                  - generic [ref=e250]:
                    - img "강선****" [ref=e251]
                    - img "AI-generated image" [ref=e252]
                  - generic [ref=e253]:
                    - generic [ref=e254]:
                      - heading "강선****" [level=3] [ref=e256]
                      - paragraph [ref=e257]: 파일 규격 검토도 해주시고 직접 칼선도 넣어주셔서 처음 해보는데도 만족스러운 결과물을 받았어요. 제가 견적 여러군데 해봤는데 가격도 제일 합리적이었습니다. 강력 추천합니다.
                    - generic [ref=e258]:
                      - img [ref=e259]
                      - img [ref=e261]
                      - img [ref=e263]
                      - img [ref=e265]
                      - img [ref=e267]
                      - generic [ref=e269]: 2026-12-05
                - article "Review 6 of 16" [ref=e270] [cursor=pointer]:
                  - img "서승****" [ref=e272]
                  - generic [ref=e273]:
                    - generic [ref=e274]:
                      - heading "서승****" [level=3] [ref=e276]
                      - paragraph [ref=e277]: 일주일도 안되는 기간에 스티커 주문제작 해주는 데가 잘 없어서 좀 난감했는데 여기는 되게 빠른것 같아서 주문했어요. 실제로 엄청 빨리왔습니다 정말 감사합니다~ 시안 확정도 직접 빠르게 할 수 있어서 정말 편했어요!!
                    - generic [ref=e278]:
                      - img [ref=e279]
                      - img [ref=e281]
                      - img [ref=e283]
                      - img [ref=e285]
                      - img [ref=e287]
                      - generic [ref=e289]: 2026-12-04
                - article "Review 7 of 16" [ref=e290] [cursor=pointer]:
                  - img "최예****" [ref=e292]
                  - generic [ref=e293]:
                    - generic [ref=e294]:
                      - heading "최예****" [level=3] [ref=e296]
                      - paragraph [ref=e297]: 생각보다 예쁘게 나와서 졸전 기프트로 잘 썼습니다!
                    - generic [ref=e298]:
                      - img [ref=e299]
                      - img [ref=e301]
                      - img [ref=e303]
                      - img [ref=e305]
                      - img [ref=e307]
                      - generic [ref=e309]: 2026-12-04
                - article "Review 8 of 16" [ref=e310] [cursor=pointer]:
                  - img "정은****" [ref=e312]
                  - generic [ref=e313]:
                    - generic [ref=e314]:
                      - heading "정은****" [level=3] [ref=e316]
                      - paragraph [ref=e317]: 주문 과정이 정말 간편해서 좋았고 화면으로 보던 시안과 실물이 거의 똑같이 나와서 만족스러웠어요. 인쇄 품질도 선명하고 소재 자체가 튼튼해서 오랫동안 깔끔하게 쓸 수 있을 것 같아요.
                    - generic [ref=e318]:
                      - img [ref=e319]
                      - img [ref=e321]
                      - img [ref=e323]
                      - img [ref=e325]
                      - img [ref=e327]
                      - generic [ref=e329]: 2026-12-04
                - article "Review 9 of 16" [ref=e330] [cursor=pointer]:
                  - img "정은****" [ref=e332]
                  - generic [ref=e333]:
                    - generic [ref=e334]:
                      - heading "정은****" [level=3] [ref=e336]
                      - paragraph [ref=e337]: 주문 과정이 정말 간편해서 좋았고 시안과 거의 똑같이 나와서 만족스러웠습니다. 인쇄 품질도 선명하고 소재가 튼튼해서 오래 쓸 수 있을 것 같아요. 다음에 필요하면 또 주문할게요.
                    - generic [ref=e338]:
                      - img [ref=e339]
                      - img [ref=e341]
                      - img [ref=e343]
                      - img [ref=e345]
                      - img [ref=e347]
                      - generic [ref=e349]: 2026-12-04
                - article "Review 10 of 16" [ref=e350] [cursor=pointer]:
                  - img "정은****" [ref=e352]
                  - generic [ref=e353]:
                    - generic [ref=e354]:
                      - heading "정은****" [level=3] [ref=e356]
                      - paragraph [ref=e357]: 주문 과정이 정말 간편해서 좋았고 배송도 빠르게 도착했어요. 인쇄 품질이 선명하고 튼튼한 소재라 화면에서 보던 시안과 거의 똑같아서 가성비 최고예요.
                    - generic [ref=e358]:
                      - img [ref=e359]
                      - img [ref=e361]
                      - img [ref=e363]
                      - img [ref=e365]
                      - img [ref=e367]
                      - generic [ref=e369]: 2026-12-04
                - article "Review 11 of 16" [ref=e370] [cursor=pointer]:
                  - img "정은****" [ref=e372]
                  - generic [ref=e373]:
                    - generic [ref=e374]:
                      - heading "정은****" [level=3] [ref=e376]
                      - paragraph [ref=e377]: 한달에 벌써 다섯번째 주문 견적도 빨리 주시고 응대도 빠르고 친절하시고 알아서 센스있게 해주시는 곳입니다. 최고
                    - generic [ref=e378]:
                      - img [ref=e379]
                      - img [ref=e381]
                      - img [ref=e383]
                      - img [ref=e385]
                      - img [ref=e387]
                      - generic [ref=e389]: 2026-12-04
                - article "Review 12 of 16" [ref=e390] [cursor=pointer]:
                  - img "홍진****" [ref=e392]
                  - generic [ref=e393]:
                    - generic [ref=e394]:
                      - heading "홍진****" [level=3] [ref=e396]
                      - paragraph [ref=e397]: 생각했던 퀄리티보다 훨씬 좋고 가격도 싸고 배송도 빠르고 여기서 시키길 잘했다고 생각이 듭니다 만족합니다
                    - generic [ref=e398]:
                      - img [ref=e399]
                      - img [ref=e401]
                      - img [ref=e403]
                      - img [ref=e405]
                      - img [ref=e407]
                      - generic [ref=e409]: 2026-12-04
                - article "Review 13 of 16" [ref=e410] [cursor=pointer]:
                  - img "엄태****" [ref=e412]
                  - generic [ref=e413]:
                    - generic [ref=e414]:
                      - heading "엄태****" [level=3] [ref=e416]
                      - paragraph [ref=e417]: 주문 방법도 간편하고 배송도 정말 빨라서 좋았습니다. 인쇄 품질이 원본 시안과 똑같이 선명하고 소재도 튼튼해서 가격 대비 정말 만족스럽습니다. 다음에도 필요할 때 망설임 없이 여기서 다시 주문할 것 같아요.
                    - generic [ref=e418]:
                      - img [ref=e419]
                      - img [ref=e421]
                      - img [ref=e423]
                      - img [ref=e425]
                      - img [ref=e427]
                      - generic [ref=e429]: 2026-12-03
                - article "Review 14 of 16" [ref=e430] [cursor=pointer]:
                  - img "엄태****" [ref=e432]
                  - generic [ref=e433]:
                    - generic [ref=e434]:
                      - heading "엄태****" [level=3] [ref=e436]
                      - paragraph [ref=e437]: 새로운 브랜드로 런칭한 머스티커에서 직접 시안 만들고 뽑아봤는데 너무 편하고 기존과 다른 재질 느낌이지만 똑같은 방수와 방오성 그리고 더 얇아졌지만 쫀쫀한 재질로 바뀌어서 매우 만족스럽습니다!
                    - generic [ref=e438]:
                      - img [ref=e439]
                      - img [ref=e441]
                      - img [ref=e443]
                      - img [ref=e445]
                      - img [ref=e447]
                      - generic [ref=e449]: 2026-12-03
                - article "Review 15 of 16" [ref=e450] [cursor=pointer]:
                  - generic [ref=e451]:
                    - img "전준****" [ref=e452]
                    - img "AI-generated image" [ref=e453]
                  - generic [ref=e454]:
                    - generic [ref=e455]:
                      - heading "전준****" [level=3] [ref=e457]
                      - paragraph [ref=e458]: 인쇄 품질이 정말 선명하고 시안과 거의 똑같이 나와서 아주 만족스럽습니다. 배송도 생각보다 훨씬 빨라서 더 마음에 들었어요. 다음에도 필요할 때 여기서 주문하려고 합니다.
                    - generic [ref=e459]:
                      - img [ref=e460]
                      - img [ref=e462]
                      - img [ref=e464]
                      - img [ref=e466]
                      - img [ref=e468]
                      - generic [ref=e470]: 2026-12-02
                - article "Review 16 of 16" [ref=e471] [cursor=pointer]:
                  - img "전상****" [ref=e473]
                  - generic [ref=e474]:
                    - generic [ref=e475]:
                      - heading "전상****" [level=3] [ref=e477]
                      - paragraph [ref=e478]: 너무너무 만족합니다! 한번 더 주문하려구요
                    - generic [ref=e479]:
                      - img [ref=e480]
                      - img [ref=e482]
                      - img [ref=e484]
                      - img [ref=e486]
                      - img [ref=e488]
                      - generic [ref=e490]: 2026-12-02
        - generic [ref=e492]:
          - article [ref=e493]:
            - img "100% 품질 보장" [ref=e495]
            - generic [ref=e496]:
              - heading "100% 품질 보장" [level=3] [ref=e497]
              - paragraph [ref=e498]: 문제가 생기면 변명하지 않습니다 재인쇄 또는 환불까지 끝까지 책임집니다
          - article [ref=e499]:
            - img "오늘 제작 · 내일 발송" [ref=e501]
            - generic [ref=e502]:
              - heading "오늘 제작 · 내일 발송" [level=3] [ref=e503]
              - paragraph [ref=e504]: 디자인 승인 후 바로 제작이 시작되며, 승인이 빠를수록 다음 날 바로 출고됩니다
          - article [ref=e505]:
            - img "5만원 이상 무료배송" [ref=e507]
            - generic [ref=e508]:
              - heading "5만원 이상 무료배송" [level=3] [ref=e509]
              - paragraph [ref=e510]: 기본 배송비는 3,000원이며, 5만원 이상 주문 시 무료배송입니다
    - navigation "네이버 톡톡으로 문의하기" [ref=e511]:
      - link "카카오채널로 문의하기" [ref=e512] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e514]
      - link "네이버 톡톡 으로 문의하기" [ref=e515] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e517]
      - button "이메일로 문의하기" [ref=e518] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e520]
  - contentinfo [ref=e521]:
    - generic [ref=e524]:
      - heading "처음 주문해도 걱정할 필요 없어요" [level=2] [ref=e525]
      - generic [ref=e526]:
        - button "제작 문의하기" [ref=e527] [cursor=pointer]:
          - generic [ref=e528]: 제작 문의하기
        - button "바로 주문하기" [ref=e529] [cursor=pointer]:
          - generic [ref=e530]: 바로 주문하기
    - generic [ref=e533]:
      - generic [ref=e534]:
        - generic [ref=e535]:
          - generic [ref=e536]:
            - paragraph [ref=e537]: 제품
            - list [ref=e538]:
              - listitem [ref=e539]:
                - link "스티커" [ref=e540] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e541]:
                - link "롤스티커" [ref=e542] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e543]:
                - link "판스티커" [ref=e544] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e545]:
                - link "홀로그램 스티커" [ref=e546] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e547]:
                - link "글자 커팅 스티커" [ref=e548] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e549]:
            - paragraph [ref=e550]: 주문 안내
            - list [ref=e551]:
              - listitem [ref=e552]:
                - link "주문 방법" [ref=e553] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e554]:
                - link "파일 가이드" [ref=e555] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e556]:
                - link "배송 안내" [ref=e557] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e558]:
                - link "재인쇄ㆍ환불안내" [ref=e559] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e560]:
                - link "자주 묻는 질문" [ref=e561] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e562]:
            - paragraph [ref=e563]: 혜택·지원
            - list [ref=e564]:
              - listitem [ref=e565]:
                - link "학교·공공기관 주문" [ref=e566] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e567]:
                - link "대량주문·기업 견적" [ref=e568] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e569]:
                - link "제휴·파트너십 문의" [ref=e570] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e571]:
            - paragraph [ref=e572]: 회사
            - list [ref=e573]:
              - listitem [ref=e574]:
                - link "브랜드 소개" [ref=e575] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e576]:
                - link "공지사항" [ref=e577] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e578]:
                - link "인재채용" [ref=e579] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e580]:
                - button "고객리뷰" [ref=e581] [cursor=pointer]
        - generic [ref=e582]:
          - generic [ref=e583]:
            - img "musticker logo" [ref=e584]
            - generic [ref=e585]: / 머스티커
          - generic [ref=e586]:
            - paragraph [ref=e587]: 고객센터
            - link "1899-5529" [ref=e588] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e589]:
              - paragraph [ref=e590]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e591]:
                - generic [ref=e592]: 구매 문의
                - link "sales@musticker.com" [ref=e593] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e594]:
            - link "Instagram" [ref=e595] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e597] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e599] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e601]:
        - separator [ref=e602]
        - generic [ref=e603]:
          - generic [ref=e605]:
            - paragraph [ref=e606]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e607]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e608]:
              - link "이용약관" [ref=e609] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e610] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e611] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e612] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e613]: © 2026 GLOPHICS Corp. All rights reserved.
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