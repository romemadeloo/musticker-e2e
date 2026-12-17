# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/navigation/storefront-smoke.spec.ts >> Storefront smoke >> MS-NAV-001 homepage loads with critical public content
- Location: tests/e2e/storefront/navigation/storefront-smoke.spec.ts:11:3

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
  - main [ref=e35]:
    - main [ref=e36]:
      - generic [ref=e38]:
        - generic:
          - img "스티커ㅋㅋㅋ, 이유가 있구나"
        - generic [ref=e39]:
          - generic [ref=e40]:
            - heading "스티커ㅋㅋㅋ, 이유가 있구나" [level=1] [ref=e41]:
              - text: 스티커ㅋㅋㅋ,
              - generic [ref=e42]: 이유가 있구나
            - paragraph [ref=e43]: 빠른데, 퀄리티까지 미쳤다
          - button "빠른 주문" [ref=e44] [cursor=pointer]:
            - generic [ref=e45]: 빠른 주문
      - generic [ref=e46]:
        - generic [ref=e48]:
          - link "스티커" [ref=e49] [cursor=pointer]:
            - /url: /kr/stickers/die-cut-sticker
            - img [ref=e51]
            - paragraph [ref=e52]: 스티커
          - link "롤스티커" [ref=e53] [cursor=pointer]:
            - /url: /kr/roll-stickers/die-cut-roll
            - img [ref=e55]
            - paragraph [ref=e56]: 롤스티커
          - link "판스티커" [ref=e57] [cursor=pointer]:
            - /url: /kr/stickers/sticker-sheet
            - img [ref=e59]
            - paragraph [ref=e60]: 판스티커
          - link "홀로그램" [ref=e61] [cursor=pointer]:
            - /url: /kr/stickers/hologram-sticker
            - img [ref=e63]
            - paragraph [ref=e64]: 홀로그램
          - link "글자 커팅 스티커" [ref=e65] [cursor=pointer]:
            - /url: /kr/stickers/vinyl-lettering
            - img [ref=e67]
            - paragraph [ref=e68]: 글자 커팅 스티커
        - generic [ref=e70]:
          - dialog "급해서 맡겼는데, 퀄리티 때문에 기억나는 스티커" [ref=e72]:
            - generic [ref=e73]:
              - button "음소거 해제" [ref=e75] [cursor=pointer]:
                - img [ref=e76]
              - generic:
                - slider "재생 위치" [disabled]
                - button "전체화면":
                  - img
          - generic [ref=e78]:
            - heading "급해서 맡겼는데, 퀄리티 때문에 기억나는 스티커" [level=2] [ref=e79]:
              - text: 급해서 맡겼는데,
              - text: 퀄리티 때문에 기억나는 스티커
            - paragraph [ref=e80]: 파일만 첨부하면 시안이 전달되고, 승인 즉시 제작이 시작됩니다. 급한 작업이어도 색감·라인·마감까지 정교해 “여기 또 써야겠다”는 말이 나올 거예요. 우리는 빨리 만드는 게 아니라, 빠르게 ‘잘’ 만드는 것을 목표로 합니다.
        - region "고객 리뷰 캐러셀" [ref=e81]:
          - generic [ref=e82]:
            - generic [ref=e83]:
              - heading "사진 후기 377개, 만족도는 이미 증명됐어요" [level=2] [ref=e84]:
                - text: 사진 후기 377개,
                - text: 만족도는 이미 증명됐어요
              - generic [ref=e85]:
                - button "이전 리뷰로 이동" [disabled] [ref=e86]:
                  - img [ref=e87]
                  - generic [ref=e89]: 이전 리뷰로 이동
                - button "다음 리뷰로 이동" [ref=e90] [cursor=pointer]:
                  - img [ref=e91]
                  - generic [ref=e93]: 다음 리뷰로 이동
            - region "고객 리뷰 캐러셀" [ref=e94]:
              - generic [ref=e95]:
                - article "Review 1 of 16" [ref=e96] [cursor=pointer]:
                  - generic [ref=e97]:
                    - img "임송****" [ref=e98]
                    - img "AI-generated image" [ref=e99]
                  - generic [ref=e100]:
                    - generic [ref=e101]:
                      - heading "임송****" [level=3] [ref=e103]
                      - paragraph [ref=e104]: 상담해주신분 너무너무 친절하시고 요청사항대로 만들어주신 수고도 너무 감사해요 !! 또 이용할게요 감사합니다
                    - generic [ref=e105]:
                      - img [ref=e106]
                      - img [ref=e108]
                      - img [ref=e110]
                      - img [ref=e112]
                      - img [ref=e114]
                      - generic [ref=e116]: 2026-12-17
                - article "Review 2 of 16" [ref=e117] [cursor=pointer]:
                  - img "어지****" [ref=e119]
                  - generic [ref=e120]:
                    - generic [ref=e121]:
                      - heading "어지****" [level=3] [ref=e123]
                      - paragraph [ref=e124]: 여러 이유로 실패해 마지막으로 믿어보자 주문한 스티커집입니다. 배송/개별컷/도련조절까지 너무너무 좋았는데 색상이 너무 연해서 이거 딱 하나 제일 큰게 아쉬웠습니다....똑같은 파일로 주문해도 다 다르게 온 스티커 때문에 차이가 있을거라 예상은 했는데 너므 연하게 와서 같이 제출할 책이랑 색감차이가 많이 나서 속상했네요...그래도 색상빼곤 다 좋았습니다.
                    - generic [ref=e125]:
                      - img [ref=e126]
                      - img [ref=e128]
                      - img [ref=e130]
                      - img [ref=e132]
                      - generic [ref=e134]: 2026-12-17
                - article "Review 3 of 16" [ref=e135] [cursor=pointer]:
                  - generic [ref=e136]:
                    - img "한미****" [ref=e137]
                    - img "AI-generated image" [ref=e138]
                  - generic [ref=e139]:
                    - generic [ref=e140]:
                      - heading "한미****" [level=3] [ref=e142]
                      - paragraph [ref=e143]: 일요일에 주문 및 최종시안 확인 후 화요일에 배송되었습니다. 준비해둔 상품에 붙이려고 했던거라 기한이 촉박할까봐 걱정했었는데 너무 빨리와서 깜짝놀랐어요 기존에 원했던 색감에 스티커 붙어있는 종이 조차도 약간 두껍고 빳빳해서 스티커 종이가 말리지않아요.스티커 종이 재질도 좀 다른거 같은데, 그렇다보니 색감이 그대로 살아있습니다.200퍼센트 마음에듭니다. 원하는 시안대로 이렇게 스티커를 만들수 있다는게 엄청 매력적이네요
                    - generic [ref=e144]:
                      - img [ref=e145]
                      - img [ref=e147]
                      - img [ref=e149]
                      - img [ref=e151]
                      - img [ref=e153]
                      - generic [ref=e155]: 2026-12-16
                - article "Review 4 of 16" [ref=e156] [cursor=pointer]:
                  - generic [ref=e157]:
                    - img "김지****" [ref=e158]
                    - img "AI-generated image" [ref=e159]
                  - generic [ref=e160]:
                    - generic [ref=e161]:
                      - heading "김지****" [level=3] [ref=e163]
                      - paragraph [ref=e164]: 급하게 주문을 넣었는데 시안도 금방 확인해주시고 배송도 하루만에 와서 바로 사용할 수 있었습니다! 앞으로도 스티커 주문은 머스티커에서 할 것 같아요!!
                    - generic [ref=e165]:
                      - img [ref=e166]
                      - img [ref=e168]
                      - img [ref=e170]
                      - img [ref=e172]
                      - img [ref=e174]
                      - generic [ref=e176]: 2026-12-16
                - article "Review 5 of 16" [ref=e177] [cursor=pointer]:
                  - generic [ref=e178]:
                    - img "김민****" [ref=e179]
                    - img "AI-generated image" [ref=e180]
                  - generic [ref=e181]:
                    - generic [ref=e182]:
                      - heading "김민****" [level=3] [ref=e184]
                      - paragraph [ref=e185]: 시스템이 너무 잘 갖춰진 거 같아요! 주문 후 수정 사항도 마이페이지에 바로바로 반영되어서 깜짝 놀랐어요! 배송도 완전 빨랐구요! 너무 만족합니당
                    - generic [ref=e186]:
                      - img [ref=e187]
                      - img [ref=e189]
                      - img [ref=e191]
                      - img [ref=e193]
                      - img [ref=e195]
                      - generic [ref=e197]: 2026-12-15
                - article "Review 6 of 16" [ref=e198] [cursor=pointer]:
                  - img "김효****" [ref=e200]
                  - generic [ref=e201]:
                    - generic [ref=e202]:
                      - heading "김효****" [level=3] [ref=e204]
                      - paragraph [ref=e205]: 배송도 엄청 빠르고 안전하게 배송되어서 넘 좋아요! 이번에 처음 주문했었는데 만족합니다.
                    - generic [ref=e206]:
                      - img [ref=e207]
                      - img [ref=e209]
                      - img [ref=e211]
                      - img [ref=e213]
                      - img [ref=e215]
                      - generic [ref=e217]: 2026-12-14
                - article "Review 7 of 16" [ref=e218] [cursor=pointer]:
                  - generic [ref=e219]:
                    - img "윤지****" [ref=e220]
                    - img "AI-generated image" [ref=e221]
                  - generic [ref=e222]:
                    - generic [ref=e223]:
                      - heading "윤지****" [level=3] [ref=e225]
                      - paragraph [ref=e226]: 주문 간편하고 발송 빠르고 퀄리티 좋아요 또 스티커 필요할 거 같은데 그때 다시 주문하러 올게요
                    - generic [ref=e227]:
                      - img [ref=e228]
                      - img [ref=e230]
                      - img [ref=e232]
                      - img [ref=e234]
                      - img [ref=e236]
                      - generic [ref=e238]: 2026-12-14
                - article "Review 8 of 16" [ref=e239] [cursor=pointer]:
                  - generic [ref=e240]:
                    - img "정정****" [ref=e241]
                    - img "AI-generated image" [ref=e242]
                  - generic [ref=e243]:
                    - generic [ref=e244]:
                      - heading "정정****" [level=3] [ref=e246]
                      - paragraph [ref=e247]: 오토바이 타면서 뭔가 남기고 싶어서 스티커 주문했습니다. 너무 만족스럽고 이쁘게 잘 나와서 좋습니다.
                    - generic [ref=e248]:
                      - img [ref=e249]
                      - img [ref=e251]
                      - img [ref=e253]
                      - img [ref=e255]
                      - img [ref=e257]
                      - generic [ref=e259]: 2026-12-12
                - article "Review 9 of 16" [ref=e260] [cursor=pointer]:
                  - img "조옥****" [ref=e262]
                  - generic [ref=e263]:
                    - generic [ref=e264]:
                      - heading "조옥****" [level=3] [ref=e266]
                      - paragraph [ref=e267]: 주문하기 쉬웠고 적은 갯수도 주문할 수 있어서 만족스러워요.
                    - generic [ref=e268]:
                      - img [ref=e269]
                      - img [ref=e271]
                      - img [ref=e273]
                      - img [ref=e275]
                      - img [ref=e277]
                      - generic [ref=e279]: 2026-12-12
                - article "Review 10 of 16" [ref=e280] [cursor=pointer]:
                  - img "다경" [ref=e282]
                  - generic [ref=e283]:
                    - generic [ref=e284]:
                      - heading "다경" [level=3] [ref=e286]
                      - paragraph [ref=e287]: 아이가 그린 그림으로 스티커를 만들어봤는데요, 생각보다 퀄리티가 너무 좋아서 대만족이에요. 아이도 엄청 뿌듯해하구요^^ 그림 아웃라인을 따라 배경을 삭제하는 편집 기능을 이용했는데, 좋으면서도, 그림에 따라 색상이 함께 빠져버려서 아쉽기도 했어요.
                    - generic [ref=e288]:
                      - img [ref=e289]
                      - img [ref=e291]
                      - img [ref=e293]
                      - img [ref=e295]
                      - generic [ref=e297]: 2026-12-11
                - article "Review 11 of 16" [ref=e298] [cursor=pointer]:
                  - generic [ref=e299]:
                    - img "소운" [ref=e300]
                    - img "AI-generated image" [ref=e301]
                  - generic [ref=e302]:
                    - generic [ref=e303]:
                      - heading "소운" [level=3] [ref=e305]
                      - paragraph [ref=e306]: 두개요청해서 같이왔어요 좋은품질 빠른배손 감사합니다~!
                    - generic [ref=e307]:
                      - img [ref=e308]
                      - img [ref=e310]
                      - img [ref=e312]
                      - img [ref=e314]
                      - img [ref=e316]
                      - generic [ref=e318]: 2026-12-11
                - article "Review 12 of 16" [ref=e319] [cursor=pointer]:
                  - generic [ref=e320]:
                    - img "소운" [ref=e321]
                    - img "AI-generated image" [ref=e322]
                  - generic [ref=e323]:
                    - generic [ref=e324]:
                      - heading "소운" [level=3] [ref=e326]
                      - paragraph [ref=e327]: 너무이쁘게 잘나왔어요 요청드렸던 개수보다 더 와가지구 사내분들에게 나눠드리기 편했습니다~! 좋은품질 빠른배송 감사합니다!
                    - generic [ref=e328]:
                      - img [ref=e329]
                      - img [ref=e331]
                      - img [ref=e333]
                      - img [ref=e335]
                      - img [ref=e337]
                      - generic [ref=e339]: 2026-12-11
                - article "Review 13 of 16" [ref=e340] [cursor=pointer]:
                  - generic [ref=e341]:
                    - img "이수****" [ref=e342]
                    - img "AI-generated image" [ref=e343]
                  - generic [ref=e344]:
                    - generic [ref=e345]:
                      - heading "이수****" [level=3] [ref=e347]
                      - paragraph [ref=e348]: 주문 과정도 간편하고 배송도 정말 빨라서 마음에 쏙 들었어요. 걱정했던 인쇄 품질도 화면에서 본 시안과 똑같이 아주 선명하게 잘 나와서 가격 대비 정말 만족스러워요. 다음에도 스티커 필요할 때 꼭 다시 찾게 될 것 같아요.
                    - generic [ref=e349]:
                      - img [ref=e350]
                      - img [ref=e352]
                      - img [ref=e354]
                      - img [ref=e356]
                      - img [ref=e358]
                      - generic [ref=e360]: 2026-12-11
                - article "Review 14 of 16" [ref=e361] [cursor=pointer]:
                  - img "박가****" [ref=e363]
                  - generic [ref=e364]:
                    - generic [ref=e365]:
                      - heading "박가****" [level=3] [ref=e367]
                      - paragraph [ref=e368]: 주문 과정도 엄청 매끄러웠고 배송도 굉장히 빠르고 스티커 퀄리티도 정말 좋아요! 기대이상입니다:) 머스티커 잘될 이유밖에 없네요!
                    - generic [ref=e369]:
                      - img [ref=e370]
                      - img [ref=e372]
                      - img [ref=e374]
                      - img [ref=e376]
                      - img [ref=e378]
                      - generic [ref=e380]: 2026-12-10
                - article "Review 15 of 16" [ref=e381] [cursor=pointer]:
                  - generic [ref=e382]:
                    - img "신우****" [ref=e383]
                    - img "AI-generated image" [ref=e384]
                  - generic [ref=e385]:
                    - generic [ref=e386]:
                      - heading "신우****" [level=3] [ref=e388]
                      - paragraph [ref=e389]: 색상이 반투명이네요? 불투명 색상 구현은 안되나요?
                    - generic [ref=e390]:
                      - img [ref=e391]
                      - generic [ref=e393]: 2026-12-09
                - article "Review 16 of 16" [ref=e394] [cursor=pointer]:
                  - generic [ref=e395]:
                    - img "김동****" [ref=e396]
                    - img "AI-generated image" [ref=e397]
                  - generic [ref=e398]:
                    - generic [ref=e399]:
                      - heading "김동****" [level=3] [ref=e401]
                      - paragraph [ref=e402]: 너무 만족스럽게 사용했습니다. 다소 촉박한 일정으로 제작하게 되었는데 예정대로 배송도 잘 받았고 스티커도 예쁘게 잘 인쇄되었어요!
                    - generic [ref=e403]:
                      - img [ref=e404]
                      - img [ref=e406]
                      - img [ref=e408]
                      - img [ref=e410]
                      - img [ref=e412]
                      - generic [ref=e414]: 2026-12-07
        - generic [ref=e416]:
          - article [ref=e417]:
            - img "100% 품질 보장" [ref=e419]
            - generic [ref=e420]:
              - heading "100% 품질 보장" [level=3] [ref=e421]
              - paragraph [ref=e422]: 문제가 생기면 변명하지 않습니다 재인쇄 또는 환불까지 끝까지 책임집니다
          - article [ref=e423]:
            - img "오늘 제작 · 내일 발송" [ref=e425]
            - generic [ref=e426]:
              - heading "오늘 제작 · 내일 발송" [level=3] [ref=e427]
              - paragraph [ref=e428]: 디자인 승인 후 바로 제작이 시작되며, 승인이 빠를수록 다음 날 바로 출고됩니다
          - article [ref=e429]:
            - img "5만원 이상 무료배송" [ref=e431]
            - generic [ref=e432]:
              - heading "5만원 이상 무료배송" [level=3] [ref=e433]
              - paragraph [ref=e434]: 기본 배송비는 3,000원이며, 5만원 이상 주문 시 무료배송입니다
    - navigation "네이버 톡톡으로 문의하기" [ref=e435]:
      - link "카카오채널로 문의하기" [ref=e436] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e438]
      - link "네이버 톡톡 으로 문의하기" [ref=e439] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e441]
      - button "이메일로 문의하기" [ref=e442] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e444]
  - contentinfo [ref=e445]:
    - generic [ref=e448]:
      - heading "처음 주문해도 걱정할 필요 없어요" [level=2] [ref=e449]
      - generic [ref=e450]:
        - button "제작 문의하기" [ref=e451] [cursor=pointer]:
          - generic [ref=e452]: 제작 문의하기
        - button "바로 주문하기" [ref=e453] [cursor=pointer]:
          - generic [ref=e454]: 바로 주문하기
        - button "무료샘플팩" [ref=e455] [cursor=pointer]:
          - generic [ref=e456]: 무료샘플팩
    - generic [ref=e459]:
      - generic [ref=e460]:
        - generic [ref=e461]:
          - generic [ref=e462]:
            - paragraph [ref=e463]: 제품
            - list [ref=e464]:
              - listitem [ref=e465]:
                - link "스티커" [ref=e466] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e467]:
                - link "롤스티커" [ref=e468] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e469]:
                - link "판스티커" [ref=e470] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e471]:
                - link "홀로그램 스티커" [ref=e472] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e473]:
                - link "글자 커팅 스티커" [ref=e474] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e475]:
            - paragraph [ref=e476]: 주문 안내
            - list [ref=e477]:
              - listitem [ref=e478]:
                - link "주문 방법" [ref=e479] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e480]:
                - link "파일 가이드" [ref=e481] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e482]:
                - link "배송 안내" [ref=e483] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e484]:
                - link "재인쇄ㆍ환불안내" [ref=e485] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e486]:
                - link "자주 묻는 질문" [ref=e487] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e488]:
            - paragraph [ref=e489]: 혜택·지원
            - list [ref=e490]:
              - listitem [ref=e491]:
                - link "학교·공공기관 주문" [ref=e492] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e493]:
                - link "대량주문·기업 견적" [ref=e494] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e495]:
                - link "제휴·파트너십 문의" [ref=e496] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e497]:
            - paragraph [ref=e498]: 회사
            - list [ref=e499]:
              - listitem [ref=e500]:
                - link "브랜드 소개" [ref=e501] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e502]:
                - link "공지사항" [ref=e503] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e504]:
                - link "인재채용" [ref=e505] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e506]:
                - button "고객리뷰" [ref=e507] [cursor=pointer]
        - generic [ref=e508]:
          - generic [ref=e509]:
            - img "musticker logo" [ref=e510]
            - generic [ref=e511]: / 머스티커
          - generic [ref=e512]:
            - paragraph [ref=e513]: 고객센터
            - link "1899-5529" [ref=e514] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e515]:
              - paragraph [ref=e516]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e517]:
                - generic [ref=e518]: 구매 문의
                - link "sales@musticker.com" [ref=e519] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e520]:
            - link "Instagram" [ref=e521] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e523] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e525] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e527]:
        - separator [ref=e528]
        - generic [ref=e529]:
          - generic [ref=e531]:
            - paragraph [ref=e532]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e533]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e534]:
              - link "이용약관" [ref=e535] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e536] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e537] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e538] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e539]: © 2026 GLOPHICS Corp. All rights reserved.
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