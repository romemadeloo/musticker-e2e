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
              - heading "사진 후기 380개, 만족도는 이미 증명됐어요" [level=2] [ref=e156]:
                - text: 사진 후기 380개,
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
                  - img "유지****" [ref=e170]
                  - generic [ref=e171]:
                    - generic [ref=e172]:
                      - heading "유지****" [level=3] [ref=e174]
                      - paragraph [ref=e175]: 택배발송이 매우 빠릅니다! 상당히 만족스럽고요, 방수력이 있는지는 모르겠으나 오래 유지되면 좋겠네요 주문하는방법도 엄청 쉬워요! 맘에듭니다.
                    - generic [ref=e176]:
                      - img [ref=e177]
                      - img [ref=e179]
                      - img [ref=e181]
                      - img [ref=e183]
                      - img [ref=e185]
                      - generic [ref=e187]: 2026-12-18
                - article "Review 2 of 16" [ref=e188] [cursor=pointer]:
                  - img "유지****" [ref=e190]
                  - generic [ref=e191]:
                    - generic [ref=e192]:
                      - heading "유지****" [level=3] [ref=e194]
                      - paragraph [ref=e195]: 물에 강한지는 모르겠으나. 실제와 똑같고 편집도 주문도 상당히 쉬었습니다!
                    - generic [ref=e196]:
                      - img [ref=e197]
                      - img [ref=e199]
                      - img [ref=e201]
                      - img [ref=e203]
                      - img [ref=e205]
                      - generic [ref=e207]: 2026-12-18
                - article "Review 3 of 16" [ref=e208] [cursor=pointer]:
                  - img "이정****" [ref=e210]
                  - generic [ref=e211]:
                    - generic [ref=e212]:
                      - heading "이정****" [level=3] [ref=e214]
                      - paragraph [ref=e215]: 주문 과정이 정말 간편해서 순조롭게 진행할 수 있었고, 배송까지 빠르게 도착해서 너무 만족스러웠습니다. 작고 동그란 원형 스티커 마감도 깔끔하고 완벽해서 다음에도 꼭 다시 이용하고 싶습니다.
                    - generic [ref=e216]:
                      - img [ref=e217]
                      - img [ref=e219]
                      - img [ref=e221]
                      - img [ref=e223]
                      - img [ref=e225]
                      - generic [ref=e227]: 2026-12-18
                - article "Review 4 of 16" [ref=e228] [cursor=pointer]:
                  - generic [ref=e229]:
                    - img "임송****" [ref=e230]
                    - img "AI-generated image" [ref=e231]
                  - generic [ref=e232]:
                    - generic [ref=e233]:
                      - heading "임송****" [level=3] [ref=e235]
                      - paragraph [ref=e236]: 상담해주신분 너무너무 친절하시고 요청사항대로 만들어주신 수고도 너무 감사해요 !! 또 이용할게요 감사합니다
                    - generic [ref=e237]:
                      - img [ref=e238]
                      - img [ref=e240]
                      - img [ref=e242]
                      - img [ref=e244]
                      - img [ref=e246]
                      - generic [ref=e248]: 2026-12-17
                - article "Review 5 of 16" [ref=e249] [cursor=pointer]:
                  - img "어지****" [ref=e251]
                  - generic [ref=e252]:
                    - generic [ref=e253]:
                      - heading "어지****" [level=3] [ref=e255]
                      - paragraph [ref=e256]: 여러 이유로 실패해 마지막으로 믿어보자 주문한 스티커집입니다. 배송/개별컷/도련조절까지 너무너무 좋았는데 색상이 너무 연해서 이거 딱 하나 제일 큰게 아쉬웠습니다....똑같은 파일로 주문해도 다 다르게 온 스티커 때문에 차이가 있을거라 예상은 했는데 너므 연하게 와서 같이 제출할 책이랑 색감차이가 많이 나서 속상했네요...그래도 색상빼곤 다 좋았습니다.
                    - generic [ref=e257]:
                      - img [ref=e258]
                      - img [ref=e260]
                      - img [ref=e262]
                      - img [ref=e264]
                      - generic [ref=e266]: 2026-12-17
                - article "Review 6 of 16" [ref=e267] [cursor=pointer]:
                  - generic [ref=e268]:
                    - img "한미****" [ref=e269]
                    - img "AI-generated image" [ref=e270]
                  - generic [ref=e271]:
                    - generic [ref=e272]:
                      - heading "한미****" [level=3] [ref=e274]
                      - paragraph [ref=e275]: 일요일에 주문 및 최종시안 확인 후 화요일에 배송되었습니다. 준비해둔 상품에 붙이려고 했던거라 기한이 촉박할까봐 걱정했었는데 너무 빨리와서 깜짝놀랐어요 기존에 원했던 색감에 스티커 붙어있는 종이 조차도 약간 두껍고 빳빳해서 스티커 종이가 말리지않아요.스티커 종이 재질도 좀 다른거 같은데, 그렇다보니 색감이 그대로 살아있습니다.200퍼센트 마음에듭니다. 원하는 시안대로 이렇게 스티커를 만들수 있다는게 엄청 매력적이네요
                    - generic [ref=e276]:
                      - img [ref=e277]
                      - img [ref=e279]
                      - img [ref=e281]
                      - img [ref=e283]
                      - img [ref=e285]
                      - generic [ref=e287]: 2026-12-16
                - article "Review 7 of 16" [ref=e288] [cursor=pointer]:
                  - generic [ref=e289]:
                    - img "김지****" [ref=e290]
                    - img "AI-generated image" [ref=e291]
                  - generic [ref=e292]:
                    - generic [ref=e293]:
                      - heading "김지****" [level=3] [ref=e295]
                      - paragraph [ref=e296]: 급하게 주문을 넣었는데 시안도 금방 확인해주시고 배송도 하루만에 와서 바로 사용할 수 있었습니다! 앞으로도 스티커 주문은 머스티커에서 할 것 같아요!!
                    - generic [ref=e297]:
                      - img [ref=e298]
                      - img [ref=e300]
                      - img [ref=e302]
                      - img [ref=e304]
                      - img [ref=e306]
                      - generic [ref=e308]: 2026-12-16
                - article "Review 8 of 16" [ref=e309] [cursor=pointer]:
                  - generic [ref=e310]:
                    - img "김민****" [ref=e311]
                    - img "AI-generated image" [ref=e312]
                  - generic [ref=e313]:
                    - generic [ref=e314]:
                      - heading "김민****" [level=3] [ref=e316]
                      - paragraph [ref=e317]: 시스템이 너무 잘 갖춰진 거 같아요! 주문 후 수정 사항도 마이페이지에 바로바로 반영되어서 깜짝 놀랐어요! 배송도 완전 빨랐구요! 너무 만족합니당
                    - generic [ref=e318]:
                      - img [ref=e319]
                      - img [ref=e321]
                      - img [ref=e323]
                      - img [ref=e325]
                      - img [ref=e327]
                      - generic [ref=e329]: 2026-12-15
                - article "Review 9 of 16" [ref=e330] [cursor=pointer]:
                  - img "김효****" [ref=e332]
                  - generic [ref=e333]:
                    - generic [ref=e334]:
                      - heading "김효****" [level=3] [ref=e336]
                      - paragraph [ref=e337]: 배송도 엄청 빠르고 안전하게 배송되어서 넘 좋아요! 이번에 처음 주문했었는데 만족합니다.
                    - generic [ref=e338]:
                      - img [ref=e339]
                      - img [ref=e341]
                      - img [ref=e343]
                      - img [ref=e345]
                      - img [ref=e347]
                      - generic [ref=e349]: 2026-12-14
                - article "Review 10 of 16" [ref=e350] [cursor=pointer]:
                  - generic [ref=e351]:
                    - img "윤지****" [ref=e352]
                    - img "AI-generated image" [ref=e353]
                  - generic [ref=e354]:
                    - generic [ref=e355]:
                      - heading "윤지****" [level=3] [ref=e357]
                      - paragraph [ref=e358]: 주문 간편하고 발송 빠르고 퀄리티 좋아요 또 스티커 필요할 거 같은데 그때 다시 주문하러 올게요
                    - generic [ref=e359]:
                      - img [ref=e360]
                      - img [ref=e362]
                      - img [ref=e364]
                      - img [ref=e366]
                      - img [ref=e368]
                      - generic [ref=e370]: 2026-12-14
                - article "Review 11 of 16" [ref=e371] [cursor=pointer]:
                  - generic [ref=e372]:
                    - img "정정****" [ref=e373]
                    - img "AI-generated image" [ref=e374]
                  - generic [ref=e375]:
                    - generic [ref=e376]:
                      - heading "정정****" [level=3] [ref=e378]
                      - paragraph [ref=e379]: 오토바이 타면서 뭔가 남기고 싶어서 스티커 주문했습니다. 너무 만족스럽고 이쁘게 잘 나와서 좋습니다.
                    - generic [ref=e380]:
                      - img [ref=e381]
                      - img [ref=e383]
                      - img [ref=e385]
                      - img [ref=e387]
                      - img [ref=e389]
                      - generic [ref=e391]: 2026-12-12
                - article "Review 12 of 16" [ref=e392] [cursor=pointer]:
                  - img "조옥****" [ref=e394]
                  - generic [ref=e395]:
                    - generic [ref=e396]:
                      - heading "조옥****" [level=3] [ref=e398]
                      - paragraph [ref=e399]: 주문하기 쉬웠고 적은 갯수도 주문할 수 있어서 만족스러워요.
                    - generic [ref=e400]:
                      - img [ref=e401]
                      - img [ref=e403]
                      - img [ref=e405]
                      - img [ref=e407]
                      - img [ref=e409]
                      - generic [ref=e411]: 2026-12-12
                - article "Review 13 of 16" [ref=e412] [cursor=pointer]:
                  - img "다경" [ref=e414]
                  - generic [ref=e415]:
                    - generic [ref=e416]:
                      - heading "다경" [level=3] [ref=e418]
                      - paragraph [ref=e419]: 아이가 그린 그림으로 스티커를 만들어봤는데요, 생각보다 퀄리티가 너무 좋아서 대만족이에요. 아이도 엄청 뿌듯해하구요^^ 그림 아웃라인을 따라 배경을 삭제하는 편집 기능을 이용했는데, 좋으면서도, 그림에 따라 색상이 함께 빠져버려서 아쉽기도 했어요.
                    - generic [ref=e420]:
                      - img [ref=e421]
                      - img [ref=e423]
                      - img [ref=e425]
                      - img [ref=e427]
                      - generic [ref=e429]: 2026-12-11
                - article "Review 14 of 16" [ref=e430] [cursor=pointer]:
                  - generic [ref=e431]:
                    - img "소운" [ref=e432]
                    - img "AI-generated image" [ref=e433]
                  - generic [ref=e434]:
                    - generic [ref=e435]:
                      - heading "소운" [level=3] [ref=e437]
                      - paragraph [ref=e438]: 두개요청해서 같이왔어요 좋은품질 빠른배손 감사합니다~!
                    - generic [ref=e439]:
                      - img [ref=e440]
                      - img [ref=e442]
                      - img [ref=e444]
                      - img [ref=e446]
                      - img [ref=e448]
                      - generic [ref=e450]: 2026-12-11
                - article "Review 15 of 16" [ref=e451] [cursor=pointer]:
                  - generic [ref=e452]:
                    - img "소운" [ref=e453]
                    - img "AI-generated image" [ref=e454]
                  - generic [ref=e455]:
                    - generic [ref=e456]:
                      - heading "소운" [level=3] [ref=e458]
                      - paragraph [ref=e459]: 너무이쁘게 잘나왔어요 요청드렸던 개수보다 더 와가지구 사내분들에게 나눠드리기 편했습니다~! 좋은품질 빠른배송 감사합니다!
                    - generic [ref=e460]:
                      - img [ref=e461]
                      - img [ref=e463]
                      - img [ref=e465]
                      - img [ref=e467]
                      - img [ref=e469]
                      - generic [ref=e471]: 2026-12-11
                - article "Review 16 of 16" [ref=e472] [cursor=pointer]:
                  - generic [ref=e473]:
                    - img "이수****" [ref=e474]
                    - img "AI-generated image" [ref=e475]
                  - generic [ref=e476]:
                    - generic [ref=e477]:
                      - heading "이수****" [level=3] [ref=e479]
                      - paragraph [ref=e480]: 주문 과정도 간편하고 배송도 정말 빨라서 마음에 쏙 들었어요. 걱정했던 인쇄 품질도 화면에서 본 시안과 똑같이 아주 선명하게 잘 나와서 가격 대비 정말 만족스러워요. 다음에도 스티커 필요할 때 꼭 다시 찾게 될 것 같아요.
                    - generic [ref=e481]:
                      - img [ref=e482]
                      - img [ref=e484]
                      - img [ref=e486]
                      - img [ref=e488]
                      - img [ref=e490]
                      - generic [ref=e492]: 2026-12-11
        - generic [ref=e494]:
          - article [ref=e495]:
            - img "100% 품질 보장" [ref=e497]
            - generic [ref=e498]:
              - heading "100% 품질 보장" [level=3] [ref=e499]
              - paragraph [ref=e500]: 문제가 생기면 변명하지 않습니다 재인쇄 또는 환불까지 끝까지 책임집니다
          - article [ref=e501]:
            - img "오늘 제작 · 내일 발송" [ref=e503]
            - generic [ref=e504]:
              - heading "오늘 제작 · 내일 발송" [level=3] [ref=e505]
              - paragraph [ref=e506]: 디자인 승인 후 바로 제작이 시작되며, 승인이 빠를수록 다음 날 바로 출고됩니다
          - article [ref=e507]:
            - img "5만원 이상 무료배송" [ref=e509]
            - generic [ref=e510]:
              - heading "5만원 이상 무료배송" [level=3] [ref=e511]
              - paragraph [ref=e512]: 기본 배송비는 3,000원이며, 5만원 이상 주문 시 무료배송입니다
    - navigation "네이버 톡톡으로 문의하기" [ref=e513]:
      - link "카카오채널로 문의하기" [ref=e514] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e516]
      - link "네이버 톡톡 으로 문의하기" [ref=e517] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e519]
      - button "이메일로 문의하기" [ref=e520] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e522]
  - contentinfo [ref=e523]:
    - generic [ref=e526]:
      - heading "처음 주문해도 걱정할 필요 없어요" [level=2] [ref=e527]
      - generic [ref=e528]:
        - button "제작 문의하기" [ref=e529] [cursor=pointer]:
          - generic [ref=e530]: 제작 문의하기
        - button "바로 주문하기" [ref=e531] [cursor=pointer]:
          - generic [ref=e532]: 바로 주문하기
        - button "무료샘플팩" [ref=e533] [cursor=pointer]:
          - generic [ref=e534]: 무료샘플팩
    - generic [ref=e537]:
      - generic [ref=e538]:
        - generic [ref=e539]:
          - generic [ref=e540]:
            - paragraph [ref=e541]: 제품
            - list [ref=e542]:
              - listitem [ref=e543]:
                - link "스티커" [ref=e544] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e545]:
                - link "롤스티커" [ref=e546] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e547]:
                - link "판스티커" [ref=e548] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e549]:
                - link "홀로그램 스티커" [ref=e550] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e551]:
                - link "글자 커팅 스티커" [ref=e552] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e553]:
            - paragraph [ref=e554]: 주문 안내
            - list [ref=e555]:
              - listitem [ref=e556]:
                - link "주문 방법" [ref=e557] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e558]:
                - link "파일 가이드" [ref=e559] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e560]:
                - link "배송 안내" [ref=e561] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e562]:
                - link "재인쇄ㆍ환불안내" [ref=e563] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e564]:
                - link "자주 묻는 질문" [ref=e565] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e566]:
            - paragraph [ref=e567]: 혜택·지원
            - list [ref=e568]:
              - listitem [ref=e569]:
                - link "학교·공공기관 주문" [ref=e570] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e571]:
                - link "대량주문·기업 견적" [ref=e572] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e573]:
                - link "제휴·파트너십 문의" [ref=e574] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e575]:
            - paragraph [ref=e576]: 회사
            - list [ref=e577]:
              - listitem [ref=e578]:
                - link "브랜드 소개" [ref=e579] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e580]:
                - link "공지사항" [ref=e581] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e582]:
                - link "인재채용" [ref=e583] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e584]:
                - button "고객리뷰" [ref=e585] [cursor=pointer]
        - generic [ref=e586]:
          - generic [ref=e587]:
            - img "musticker logo" [ref=e588]
            - generic [ref=e589]: / 머스티커
          - generic [ref=e590]:
            - paragraph [ref=e591]: 고객센터
            - link "1899-5529" [ref=e592] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e593]:
              - paragraph [ref=e594]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e595]:
                - generic [ref=e596]: 구매 문의
                - link "sales@musticker.com" [ref=e597] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e598]:
            - link "Instagram" [ref=e599] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e601] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e603] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e605]:
        - separator [ref=e606]
        - generic [ref=e607]:
          - generic [ref=e609]:
            - paragraph [ref=e610]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e611]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e612]:
              - link "이용약관" [ref=e613] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e614] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e615] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e616] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e617]: © 2026 GLOPHICS Corp. All rights reserved.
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