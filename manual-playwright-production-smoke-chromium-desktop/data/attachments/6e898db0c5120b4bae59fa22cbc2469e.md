# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/navigation/header-search.spec.ts >> Header search >> MS-NAV-010 selecting a search result opens the product and closes search
- Location: tests/e2e/storefront/navigation/header-search.spec.ts:19:3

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

```
Error: Unexpected browser console errors or warnings

expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 4

- Array []
+ Array [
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
        - link "스튜디오 에디터" [ref=e34] [cursor=pointer]:
          - /url: /kr/studio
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
              - heading "사진 후기 375개, 만족도는 이미 증명됐어요" [level=2] [ref=e156]:
                - text: 사진 후기 375개,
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
                    - img "한미****" [ref=e170]
                    - img "AI-generated image" [ref=e171]
                  - generic [ref=e172]:
                    - generic [ref=e173]:
                      - heading "한미****" [level=3] [ref=e175]
                      - paragraph [ref=e176]: 일요일에 주문 및 최종시안 확인 후 화요일에 배송되었습니다. 준비해둔 상품에 붙이려고 했던거라 기한이 촉박할까봐 걱정했었는데 너무 빨리와서 깜짝놀랐어요 기존에 원했던 색감에 스티커 붙어있는 종이 조차도 약간 두껍고 빳빳해서 스티커 종이가 말리지않아요.스티커 종이 재질도 좀 다른거 같은데, 그렇다보니 색감이 그대로 살아있습니다.200퍼센트 마음에듭니다. 원하는 시안대로 이렇게 스티커를 만들수 있다는게 엄청 매력적이네요
                    - generic [ref=e177]:
                      - img [ref=e178]
                      - img [ref=e180]
                      - img [ref=e182]
                      - img [ref=e184]
                      - img [ref=e186]
                      - generic [ref=e188]: 2026-12-16
                - article "Review 2 of 16" [ref=e189] [cursor=pointer]:
                  - generic [ref=e190]:
                    - img "김지****" [ref=e191]
                    - img "AI-generated image" [ref=e192]
                  - generic [ref=e193]:
                    - generic [ref=e194]:
                      - heading "김지****" [level=3] [ref=e196]
                      - paragraph [ref=e197]: 급하게 주문을 넣었는데 시안도 금방 확인해주시고 배송도 하루만에 와서 바로 사용할 수 있었습니다! 앞으로도 스티커 주문은 머스티커에서 할 것 같아요!!
                    - generic [ref=e198]:
                      - img [ref=e199]
                      - img [ref=e201]
                      - img [ref=e203]
                      - img [ref=e205]
                      - img [ref=e207]
                      - generic [ref=e209]: 2026-12-16
                - article "Review 3 of 16" [ref=e210] [cursor=pointer]:
                  - generic [ref=e211]:
                    - img "김민****" [ref=e212]
                    - img "AI-generated image" [ref=e213]
                  - generic [ref=e214]:
                    - generic [ref=e215]:
                      - heading "김민****" [level=3] [ref=e217]
                      - paragraph [ref=e218]: 시스템이 너무 잘 갖춰진 거 같아요! 주문 후 수정 사항도 마이페이지에 바로바로 반영되어서 깜짝 놀랐어요! 배송도 완전 빨랐구요! 너무 만족합니당
                    - generic [ref=e219]:
                      - img [ref=e220]
                      - img [ref=e222]
                      - img [ref=e224]
                      - img [ref=e226]
                      - img [ref=e228]
                      - generic [ref=e230]: 2026-12-15
                - article "Review 4 of 16" [ref=e231] [cursor=pointer]:
                  - img "김효****" [ref=e233]
                  - generic [ref=e234]:
                    - generic [ref=e235]:
                      - heading "김효****" [level=3] [ref=e237]
                      - paragraph [ref=e238]: 배송도 엄청 빠르고 안전하게 배송되어서 넘 좋아요! 이번에 처음 주문했었는데 만족합니다.
                    - generic [ref=e239]:
                      - img [ref=e240]
                      - img [ref=e242]
                      - img [ref=e244]
                      - img [ref=e246]
                      - img [ref=e248]
                      - generic [ref=e250]: 2026-12-14
                - article "Review 5 of 16" [ref=e251] [cursor=pointer]:
                  - generic [ref=e252]:
                    - img "윤지****" [ref=e253]
                    - img "AI-generated image" [ref=e254]
                  - generic [ref=e255]:
                    - generic [ref=e256]:
                      - heading "윤지****" [level=3] [ref=e258]
                      - paragraph [ref=e259]: 주문 간편하고 발송 빠르고 퀄리티 좋아요 또 스티커 필요할 거 같은데 그때 다시 주문하러 올게요
                    - generic [ref=e260]:
                      - img [ref=e261]
                      - img [ref=e263]
                      - img [ref=e265]
                      - img [ref=e267]
                      - img [ref=e269]
                      - generic [ref=e271]: 2026-12-14
                - article "Review 6 of 16" [ref=e272] [cursor=pointer]:
                  - generic [ref=e273]:
                    - img "정정****" [ref=e274]
                    - img "AI-generated image" [ref=e275]
                  - generic [ref=e276]:
                    - generic [ref=e277]:
                      - heading "정정****" [level=3] [ref=e279]
                      - paragraph [ref=e280]: 오토바이 타면서 뭔가 남기고 싶어서 스티커 주문했습니다. 너무 만족스럽고 이쁘게 잘 나와서 좋습니다.
                    - generic [ref=e281]:
                      - img [ref=e282]
                      - img [ref=e284]
                      - img [ref=e286]
                      - img [ref=e288]
                      - img [ref=e290]
                      - generic [ref=e292]: 2026-12-12
                - article "Review 7 of 16" [ref=e293] [cursor=pointer]:
                  - img "조옥****" [ref=e295]
                  - generic [ref=e296]:
                    - generic [ref=e297]:
                      - heading "조옥****" [level=3] [ref=e299]
                      - paragraph [ref=e300]: 주문하기 쉬웠고 적은 갯수도 주문할 수 있어서 만족스러워요.
                    - generic [ref=e301]:
                      - img [ref=e302]
                      - img [ref=e304]
                      - img [ref=e306]
                      - img [ref=e308]
                      - img [ref=e310]
                      - generic [ref=e312]: 2026-12-12
                - article "Review 8 of 16" [ref=e313] [cursor=pointer]:
                  - img "다경" [ref=e315]
                  - generic [ref=e316]:
                    - generic [ref=e317]:
                      - heading "다경" [level=3] [ref=e319]
                      - paragraph [ref=e320]: 아이가 그린 그림으로 스티커를 만들어봤는데요, 생각보다 퀄리티가 너무 좋아서 대만족이에요. 아이도 엄청 뿌듯해하구요^^ 그림 아웃라인을 따라 배경을 삭제하는 편집 기능을 이용했는데, 좋으면서도, 그림에 따라 색상이 함께 빠져버려서 아쉽기도 했어요.
                    - generic [ref=e321]:
                      - img [ref=e322]
                      - img [ref=e324]
                      - img [ref=e326]
                      - img [ref=e328]
                      - generic [ref=e330]: 2026-12-11
                - article "Review 9 of 16" [ref=e331] [cursor=pointer]:
                  - generic [ref=e332]:
                    - img "소운" [ref=e333]
                    - img "AI-generated image" [ref=e334]
                  - generic [ref=e335]:
                    - generic [ref=e336]:
                      - heading "소운" [level=3] [ref=e338]
                      - paragraph [ref=e339]: 두개요청해서 같이왔어요 좋은품질 빠른배손 감사합니다~!
                    - generic [ref=e340]:
                      - img [ref=e341]
                      - img [ref=e343]
                      - img [ref=e345]
                      - img [ref=e347]
                      - img [ref=e349]
                      - generic [ref=e351]: 2026-12-11
                - article "Review 10 of 16" [ref=e352] [cursor=pointer]:
                  - generic [ref=e353]:
                    - img "소운" [ref=e354]
                    - img "AI-generated image" [ref=e355]
                  - generic [ref=e356]:
                    - generic [ref=e357]:
                      - heading "소운" [level=3] [ref=e359]
                      - paragraph [ref=e360]: 너무이쁘게 잘나왔어요 요청드렸던 개수보다 더 와가지구 사내분들에게 나눠드리기 편했습니다~! 좋은품질 빠른배송 감사합니다!
                    - generic [ref=e361]:
                      - img [ref=e362]
                      - img [ref=e364]
                      - img [ref=e366]
                      - img [ref=e368]
                      - img [ref=e370]
                      - generic [ref=e372]: 2026-12-11
                - article "Review 11 of 16" [ref=e373] [cursor=pointer]:
                  - generic [ref=e374]:
                    - img "이수****" [ref=e375]
                    - img "AI-generated image" [ref=e376]
                  - generic [ref=e377]:
                    - generic [ref=e378]:
                      - heading "이수****" [level=3] [ref=e380]
                      - paragraph [ref=e381]: 주문 과정도 간편하고 배송도 정말 빨라서 마음에 쏙 들었어요. 걱정했던 인쇄 품질도 화면에서 본 시안과 똑같이 아주 선명하게 잘 나와서 가격 대비 정말 만족스러워요. 다음에도 스티커 필요할 때 꼭 다시 찾게 될 것 같아요.
                    - generic [ref=e382]:
                      - img [ref=e383]
                      - img [ref=e385]
                      - img [ref=e387]
                      - img [ref=e389]
                      - img [ref=e391]
                      - generic [ref=e393]: 2026-12-11
                - article "Review 12 of 16" [ref=e394] [cursor=pointer]:
                  - img "박가****" [ref=e396]
                  - generic [ref=e397]:
                    - generic [ref=e398]:
                      - heading "박가****" [level=3] [ref=e400]
                      - paragraph [ref=e401]: 주문 과정도 엄청 매끄러웠고 배송도 굉장히 빠르고 스티커 퀄리티도 정말 좋아요! 기대이상입니다:) 머스티커 잘될 이유밖에 없네요!
                    - generic [ref=e402]:
                      - img [ref=e403]
                      - img [ref=e405]
                      - img [ref=e407]
                      - img [ref=e409]
                      - img [ref=e411]
                      - generic [ref=e413]: 2026-12-10
                - article "Review 13 of 16" [ref=e414] [cursor=pointer]:
                  - generic [ref=e415]:
                    - img "신우****" [ref=e416]
                    - img "AI-generated image" [ref=e417]
                  - generic [ref=e418]:
                    - generic [ref=e419]:
                      - heading "신우****" [level=3] [ref=e421]
                      - paragraph [ref=e422]: 색상이 반투명이네요? 불투명 색상 구현은 안되나요?
                    - generic [ref=e423]:
                      - img [ref=e424]
                      - generic [ref=e426]: 2026-12-09
                - article "Review 14 of 16" [ref=e427] [cursor=pointer]:
                  - generic [ref=e428]:
                    - img "김동****" [ref=e429]
                    - img "AI-generated image" [ref=e430]
                  - generic [ref=e431]:
                    - generic [ref=e432]:
                      - heading "김동****" [level=3] [ref=e434]
                      - paragraph [ref=e435]: 너무 만족스럽게 사용했습니다. 다소 촉박한 일정으로 제작하게 되었는데 예정대로 배송도 잘 받았고 스티커도 예쁘게 잘 인쇄되었어요!
                    - generic [ref=e436]:
                      - img [ref=e437]
                      - img [ref=e439]
                      - img [ref=e441]
                      - img [ref=e443]
                      - img [ref=e445]
                      - generic [ref=e447]: 2026-12-07
                - article "Review 15 of 16" [ref=e448] [cursor=pointer]:
                  - img "안휘****" [ref=e450]
                  - generic [ref=e451]:
                    - generic [ref=e452]:
                      - heading "안휘****" [level=3] [ref=e454]
                      - paragraph [ref=e455]: 웹사이트에서 원하던 대로 주문하는 방법이 복잡하지 않아 편했고 빠르게 받아볼 수 있었습니다. 모니터로 보던 시안 그대로 색감이 또렷하게 잘 나왔고 소재 자체가 잘 찢어지지 않는 소재라 아주 튼튼합니다. 가격이 상당히 싸서 크게 기대 하지 않고 소량만 주문 했는데 더 주문해도 됐었을 거 같아요. 가격도 착하고 퀄리티도 너무 좋습니다.
                    - generic [ref=e456]:
                      - img [ref=e457]
                      - img [ref=e459]
                      - img [ref=e461]
                      - img [ref=e463]
                      - img [ref=e465]
                      - generic [ref=e467]: 2026-12-06
                - article "Review 16 of 16" [ref=e468] [cursor=pointer]:
                  - img "Se****" [ref=e470]
                  - generic [ref=e471]:
                    - generic [ref=e472]:
                      - heading "Se****" [level=3] [ref=e474]
                      - paragraph [ref=e475]: 결과물도 배송도 정말 감사합니다 친절한 상담덕분에 잘나온것같습니다
                    - generic [ref=e476]:
                      - img [ref=e477]
                      - img [ref=e479]
                      - img [ref=e481]
                      - img [ref=e483]
                      - img [ref=e485]
                      - generic [ref=e487]: 2026-12-05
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
        - button "무료샘플팩" [ref=e528] [cursor=pointer]:
          - generic [ref=e529]: 무료샘플팩
    - generic [ref=e532]:
      - generic [ref=e533]:
        - generic [ref=e534]:
          - generic [ref=e535]:
            - paragraph [ref=e536]: 제품
            - list [ref=e537]:
              - listitem [ref=e538]:
                - link "스티커" [ref=e539] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e540]:
                - link "롤스티커" [ref=e541] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e542]:
                - link "판스티커" [ref=e543] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e544]:
                - link "홀로그램 스티커" [ref=e545] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e546]:
                - link "글자 커팅 스티커" [ref=e547] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e548]:
            - paragraph [ref=e549]: 주문 안내
            - list [ref=e550]:
              - listitem [ref=e551]:
                - link "주문 방법" [ref=e552] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e553]:
                - link "파일 가이드" [ref=e554] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e555]:
                - link "배송 안내" [ref=e556] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e557]:
                - link "재인쇄ㆍ환불안내" [ref=e558] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e559]:
                - link "자주 묻는 질문" [ref=e560] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e561]:
            - paragraph [ref=e562]: 혜택·지원
            - list [ref=e563]:
              - listitem [ref=e564]:
                - link "학교·공공기관 주문" [ref=e565] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e566]:
                - link "대량주문·기업 견적" [ref=e567] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e568]:
                - link "제휴·파트너십 문의" [ref=e569] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e570]:
            - paragraph [ref=e571]: 회사
            - list [ref=e572]:
              - listitem [ref=e573]:
                - link "브랜드 소개" [ref=e574] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e575]:
                - link "공지사항" [ref=e576] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e577]:
                - link "인재채용" [ref=e578] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e579]:
                - button "고객리뷰" [ref=e580] [cursor=pointer]
        - generic [ref=e581]:
          - generic [ref=e582]:
            - img "musticker logo" [ref=e583]
            - generic [ref=e584]: / 머스티커
          - generic [ref=e585]:
            - paragraph [ref=e586]: 고객센터
            - link "1899-5529" [ref=e587] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e588]:
              - paragraph [ref=e589]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e590]:
                - generic [ref=e591]: 구매 문의
                - link "sales@musticker.com" [ref=e592] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e593]:
            - link "Instagram" [ref=e594] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e596] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e598] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e600]:
        - separator [ref=e601]
        - generic [ref=e602]:
          - generic [ref=e604]:
            - paragraph [ref=e605]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e606]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e607]:
              - link "이용약관" [ref=e608] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e609] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e610] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e611] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e612]: © 2026 GLOPHICS Corp. All rights reserved.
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