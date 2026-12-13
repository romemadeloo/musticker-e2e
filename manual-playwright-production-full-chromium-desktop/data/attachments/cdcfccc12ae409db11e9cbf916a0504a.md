# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/navigation/footer.spec.ts >> Footer >> MS-NAV-019 footer inquiry form is announced as a dialog, takes focus and closes on Escape
- Location: tests/e2e/storefront/navigation/footer.spec.ts:111:3

# Error details

```
Error: the form must be exposed as a named dialog

expect(locator).toBeVisible() failed

Locator: getByRole('dialog', { name: '문의' })
Expected: visible
Timeout: 3000ms
Error: element(s) not found

Call log:
  - the form must be exposed as a named dialog with timeout 3000ms
  - waiting for getByRole('dialog', { name: '문의' })

```

# Page snapshot

```yaml
- generic [ref=e1]:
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
                  - slider "재생 위치"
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
                - heading "사진 후기 371개, 만족도는 이미 증명됐어요" [level=2] [ref=e84]:
                  - text: 사진 후기 371개,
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
                      - img "윤지****" [ref=e98]
                      - img "AI-generated image" [ref=e99]
                    - generic [ref=e100]:
                      - generic [ref=e101]:
                        - heading "윤지****" [level=3] [ref=e103]
                        - paragraph [ref=e104]: 주문 간편하고 발송 빠르고 퀄리티 좋아요 또 스티커 필요할 거 같은데 그때 다시 주문하러 올게요
                      - generic [ref=e105]:
                        - img [ref=e106]
                        - img [ref=e108]
                        - img [ref=e110]
                        - img [ref=e112]
                        - img [ref=e114]
                        - generic [ref=e116]: 2026-12-14
                  - article "Review 2 of 16" [ref=e117] [cursor=pointer]:
                    - generic [ref=e118]:
                      - img "정정****" [ref=e119]
                      - img "AI-generated image" [ref=e120]
                    - generic [ref=e121]:
                      - generic [ref=e122]:
                        - heading "정정****" [level=3] [ref=e124]
                        - paragraph [ref=e125]: 오토바이 타면서 뭔가 남기고 싶어서 스티커 주문했습니다. 너무 만족스럽고 이쁘게 잘 나와서 좋습니다.
                      - generic [ref=e126]:
                        - img [ref=e127]
                        - img [ref=e129]
                        - img [ref=e131]
                        - img [ref=e133]
                        - img [ref=e135]
                        - generic [ref=e137]: 2026-12-12
                  - article "Review 3 of 16" [ref=e138] [cursor=pointer]:
                    - img "조옥****" [ref=e140]
                    - generic [ref=e141]:
                      - generic [ref=e142]:
                        - heading "조옥****" [level=3] [ref=e144]
                        - paragraph [ref=e145]: 주문하기 쉬웠고 적은 갯수도 주문할 수 있어서 만족스러워요.
                      - generic [ref=e146]:
                        - img [ref=e147]
                        - img [ref=e149]
                        - img [ref=e151]
                        - img [ref=e153]
                        - img [ref=e155]
                        - generic [ref=e157]: 2026-12-12
                  - article "Review 4 of 16" [ref=e158] [cursor=pointer]:
                    - img "다경" [ref=e160]
                    - generic [ref=e161]:
                      - generic [ref=e162]:
                        - heading "다경" [level=3] [ref=e164]
                        - paragraph [ref=e165]: 아이가 그린 그림으로 스티커를 만들어봤는데요, 생각보다 퀄리티가 너무 좋아서 대만족이에요. 아이도 엄청 뿌듯해하구요^^ 그림 아웃라인을 따라 배경을 삭제하는 편집 기능을 이용했는데, 좋으면서도, 그림에 따라 색상이 함께 빠져버려서 아쉽기도 했어요.
                      - generic [ref=e166]:
                        - img [ref=e167]
                        - img [ref=e169]
                        - img [ref=e171]
                        - img [ref=e173]
                        - generic [ref=e175]: 2026-12-11
                  - article "Review 5 of 16" [ref=e176] [cursor=pointer]:
                    - generic [ref=e177]:
                      - img "소운" [ref=e178]
                      - img "AI-generated image" [ref=e179]
                    - generic [ref=e180]:
                      - generic [ref=e181]:
                        - heading "소운" [level=3] [ref=e183]
                        - paragraph [ref=e184]: 두개요청해서 같이왔어요 좋은품질 빠른배손 감사합니다~!
                      - generic [ref=e185]:
                        - img [ref=e186]
                        - img [ref=e188]
                        - img [ref=e190]
                        - img [ref=e192]
                        - img [ref=e194]
                        - generic [ref=e196]: 2026-12-11
                  - article "Review 6 of 16" [ref=e197] [cursor=pointer]:
                    - generic [ref=e198]:
                      - img "소운" [ref=e199]
                      - img "AI-generated image" [ref=e200]
                    - generic [ref=e201]:
                      - generic [ref=e202]:
                        - heading "소운" [level=3] [ref=e204]
                        - paragraph [ref=e205]: 너무이쁘게 잘나왔어요 요청드렸던 개수보다 더 와가지구 사내분들에게 나눠드리기 편했습니다~! 좋은품질 빠른배송 감사합니다!
                      - generic [ref=e206]:
                        - img [ref=e207]
                        - img [ref=e209]
                        - img [ref=e211]
                        - img [ref=e213]
                        - img [ref=e215]
                        - generic [ref=e217]: 2026-12-11
                  - article "Review 7 of 16" [ref=e218] [cursor=pointer]:
                    - generic [ref=e219]:
                      - img "이수****" [ref=e220]
                      - img "AI-generated image" [ref=e221]
                    - generic [ref=e222]:
                      - generic [ref=e223]:
                        - heading "이수****" [level=3] [ref=e225]
                        - paragraph [ref=e226]: 주문 과정도 간편하고 배송도 정말 빨라서 마음에 쏙 들었어요. 걱정했던 인쇄 품질도 화면에서 본 시안과 똑같이 아주 선명하게 잘 나와서 가격 대비 정말 만족스러워요. 다음에도 스티커 필요할 때 꼭 다시 찾게 될 것 같아요.
                      - generic [ref=e227]:
                        - img [ref=e228]
                        - img [ref=e230]
                        - img [ref=e232]
                        - img [ref=e234]
                        - img [ref=e236]
                        - generic [ref=e238]: 2026-12-11
                  - article "Review 8 of 16" [ref=e239] [cursor=pointer]:
                    - img "박가****" [ref=e241]
                    - generic [ref=e242]:
                      - generic [ref=e243]:
                        - heading "박가****" [level=3] [ref=e245]
                        - paragraph [ref=e246]: 주문 과정도 엄청 매끄러웠고 배송도 굉장히 빠르고 스티커 퀄리티도 정말 좋아요! 기대이상입니다:) 머스티커 잘될 이유밖에 없네요!
                      - generic [ref=e247]:
                        - img [ref=e248]
                        - img [ref=e250]
                        - img [ref=e252]
                        - img [ref=e254]
                        - img [ref=e256]
                        - generic [ref=e258]: 2026-12-10
                  - article "Review 9 of 16" [ref=e259] [cursor=pointer]:
                    - generic [ref=e260]:
                      - img "신우****" [ref=e261]
                      - img "AI-generated image" [ref=e262]
                    - generic [ref=e263]:
                      - generic [ref=e264]:
                        - heading "신우****" [level=3] [ref=e266]
                        - paragraph [ref=e267]: 색상이 반투명이네요? 불투명 색상 구현은 안되나요?
                      - generic [ref=e268]:
                        - img [ref=e269]
                        - generic [ref=e271]: 2026-12-09
                  - article "Review 10 of 16" [ref=e272] [cursor=pointer]:
                    - generic [ref=e273]:
                      - img "김동****" [ref=e274]
                      - img "AI-generated image" [ref=e275]
                    - generic [ref=e276]:
                      - generic [ref=e277]:
                        - heading "김동****" [level=3] [ref=e279]
                        - paragraph [ref=e280]: 너무 만족스럽게 사용했습니다. 다소 촉박한 일정으로 제작하게 되었는데 예정대로 배송도 잘 받았고 스티커도 예쁘게 잘 인쇄되었어요!
                      - generic [ref=e281]:
                        - img [ref=e282]
                        - img [ref=e284]
                        - img [ref=e286]
                        - img [ref=e288]
                        - img [ref=e290]
                        - generic [ref=e292]: 2026-12-07
                  - article "Review 11 of 16" [ref=e293] [cursor=pointer]:
                    - img "안휘****" [ref=e295]
                    - generic [ref=e296]:
                      - generic [ref=e297]:
                        - heading "안휘****" [level=3] [ref=e299]
                        - paragraph [ref=e300]: 웹사이트에서 원하던 대로 주문하는 방법이 복잡하지 않아 편했고 빠르게 받아볼 수 있었습니다. 모니터로 보던 시안 그대로 색감이 또렷하게 잘 나왔고 소재 자체가 잘 찢어지지 않는 소재라 아주 튼튼합니다. 가격이 상당히 싸서 크게 기대 하지 않고 소량만 주문 했는데 더 주문해도 됐었을 거 같아요. 가격도 착하고 퀄리티도 너무 좋습니다.
                      - generic [ref=e301]:
                        - img [ref=e302]
                        - img [ref=e304]
                        - img [ref=e306]
                        - img [ref=e308]
                        - img [ref=e310]
                        - generic [ref=e312]: 2026-12-06
                  - article "Review 12 of 16" [ref=e313] [cursor=pointer]:
                    - img "Se****" [ref=e315]
                    - generic [ref=e316]:
                      - generic [ref=e317]:
                        - heading "Se****" [level=3] [ref=e319]
                        - paragraph [ref=e320]: 결과물도 배송도 정말 감사합니다 친절한 상담덕분에 잘나온것같습니다
                      - generic [ref=e321]:
                        - img [ref=e322]
                        - img [ref=e324]
                        - img [ref=e326]
                        - img [ref=e328]
                        - img [ref=e330]
                        - generic [ref=e332]: 2026-12-05
                  - article "Review 13 of 16" [ref=e333] [cursor=pointer]:
                    - img "박정****" [ref=e335]
                    - generic [ref=e336]:
                      - generic [ref=e337]:
                        - heading "박정****" [level=3] [ref=e339]
                        - paragraph [ref=e340]: 잘 받았습니다 너무 감사합니다~
                      - generic [ref=e341]:
                        - img [ref=e342]
                        - img [ref=e344]
                        - img [ref=e346]
                        - img [ref=e348]
                        - img [ref=e350]
                        - generic [ref=e352]: 2026-12-05
                  - article "Review 14 of 16" [ref=e353] [cursor=pointer]:
                    - generic [ref=e354]:
                      - img "강선****" [ref=e355]
                      - img "AI-generated image" [ref=e356]
                    - generic [ref=e357]:
                      - generic [ref=e358]:
                        - heading "강선****" [level=3] [ref=e360]
                        - paragraph [ref=e361]: 파일 규격 검토도 해주시고 직접 칼선도 넣어주셔서 처음 해보는데도 만족스러운 결과물을 받았어요. 제가 견적 여러군데 해봤는데 가격도 제일 합리적이었습니다. 강력 추천합니다.
                      - generic [ref=e362]:
                        - img [ref=e363]
                        - img [ref=e365]
                        - img [ref=e367]
                        - img [ref=e369]
                        - img [ref=e371]
                        - generic [ref=e373]: 2026-12-05
                  - article "Review 15 of 16" [ref=e374] [cursor=pointer]:
                    - img "서승****" [ref=e376]
                    - generic [ref=e377]:
                      - generic [ref=e378]:
                        - heading "서승****" [level=3] [ref=e380]
                        - paragraph [ref=e381]: 일주일도 안되는 기간에 스티커 주문제작 해주는 데가 잘 없어서 좀 난감했는데 여기는 되게 빠른것 같아서 주문했어요. 실제로 엄청 빨리왔습니다 정말 감사합니다~ 시안 확정도 직접 빠르게 할 수 있어서 정말 편했어요!!
                      - generic [ref=e382]:
                        - img [ref=e383]
                        - img [ref=e385]
                        - img [ref=e387]
                        - img [ref=e389]
                        - img [ref=e391]
                        - generic [ref=e393]: 2026-12-04
                  - article "Review 16 of 16" [ref=e394] [cursor=pointer]:
                    - img "최예****" [ref=e396]
                    - generic [ref=e397]:
                      - generic [ref=e398]:
                        - heading "최예****" [level=3] [ref=e400]
                        - paragraph [ref=e401]: 생각보다 예쁘게 나와서 졸전 기프트로 잘 썼습니다!
                      - generic [ref=e402]:
                        - img [ref=e403]
                        - img [ref=e405]
                        - img [ref=e407]
                        - img [ref=e409]
                        - img [ref=e411]
                        - generic [ref=e413]: 2026-12-04
          - generic [ref=e415]:
            - article [ref=e416]:
              - img "100% 품질 보장" [ref=e418]
              - generic [ref=e419]:
                - heading "100% 품질 보장" [level=3] [ref=e420]
                - paragraph [ref=e421]: 문제가 생기면 변명하지 않습니다 재인쇄 또는 환불까지 끝까지 책임집니다
            - article [ref=e422]:
              - img "오늘 제작 · 내일 발송" [ref=e424]
              - generic [ref=e425]:
                - heading "오늘 제작 · 내일 발송" [level=3] [ref=e426]
                - paragraph [ref=e427]: 디자인 승인 후 바로 제작이 시작되며, 승인이 빠를수록 다음 날 바로 출고됩니다
            - article [ref=e428]:
              - img "5만원 이상 무료배송" [ref=e430]
              - generic [ref=e431]:
                - heading "5만원 이상 무료배송" [level=3] [ref=e432]
                - paragraph [ref=e433]: 기본 배송비는 3,000원이며, 5만원 이상 주문 시 무료배송입니다
      - navigation "네이버 톡톡으로 문의하기" [ref=e434]:
        - link "카카오채널로 문의하기" [ref=e435] [cursor=pointer]:
          - /url: https://pf.kakao.com/_nJxnTX/chat
          - generic:
            - generic:
              - generic:
                - img
              - paragraph: 카카오채널로 문의하기
          - img [ref=e437]
        - link "네이버 톡톡 으로 문의하기" [ref=e438] [cursor=pointer]:
          - /url: https://talk.naver.com/ct/w2luxqo
          - generic:
            - generic:
              - generic:
                - img
              - paragraph: 네이버 톡톡 으로 문의하기
          - img [ref=e440]
        - button "이메일로 문의하기" [ref=e441] [cursor=pointer]:
          - generic:
            - generic:
              - generic:
                - img
              - paragraph: 이메일로 문의하기
          - img [ref=e443]
      - button [ref=e444] [cursor=pointer]:
        - img [ref=e445]
    - contentinfo [ref=e447]:
      - generic [ref=e450]:
        - heading "처음 주문해도 걱정할 필요 없어요" [level=2] [ref=e451]
        - generic [ref=e452]:
          - button "제작 문의하기" [active] [ref=e453] [cursor=pointer]:
            - generic [ref=e454]: 제작 문의하기
          - button "바로 주문하기" [ref=e455] [cursor=pointer]:
            - generic [ref=e456]: 바로 주문하기
          - button "무료샘플팩" [ref=e457] [cursor=pointer]:
            - generic [ref=e458]: 무료샘플팩
      - generic [ref=e461]:
        - generic [ref=e462]:
          - generic [ref=e463]:
            - generic [ref=e464]:
              - paragraph [ref=e465]: 제품
              - list [ref=e466]:
                - listitem [ref=e467]:
                  - link "스티커" [ref=e468] [cursor=pointer]:
                    - /url: /kr/stickers
                - listitem [ref=e469]:
                  - link "롤스티커" [ref=e470] [cursor=pointer]:
                    - /url: /kr/roll-stickers
                - listitem [ref=e471]:
                  - link "판스티커" [ref=e472] [cursor=pointer]:
                    - /url: /kr/sheet-stickers
                - listitem [ref=e473]:
                  - link "홀로그램 스티커" [ref=e474] [cursor=pointer]:
                    - /url: /kr/stickers/hologram-sticker
                - listitem [ref=e475]:
                  - link "글자 커팅 스티커" [ref=e476] [cursor=pointer]:
                    - /url: /kr/stickers/vinyl-lettering
            - generic [ref=e477]:
              - paragraph [ref=e478]: 주문 안내
              - list [ref=e479]:
                - listitem [ref=e480]:
                  - link "주문 방법" [ref=e481] [cursor=pointer]:
                    - /url: /kr/faq?topic=order
                - listitem [ref=e482]:
                  - link "파일 가이드" [ref=e483] [cursor=pointer]:
                    - /url: /kr/faq?topic=artwork
                - listitem [ref=e484]:
                  - link "배송 안내" [ref=e485] [cursor=pointer]:
                    - /url: /kr/faq?topic=order&question=shippingStart
                - listitem [ref=e486]:
                  - link "재인쇄ㆍ환불안내" [ref=e487] [cursor=pointer]:
                    - /url: /kr/faq?topic=refund
                - listitem [ref=e488]:
                  - link "자주 묻는 질문" [ref=e489] [cursor=pointer]:
                    - /url: /kr/faq
            - generic [ref=e490]:
              - paragraph [ref=e491]: 혜택·지원
              - list [ref=e492]:
                - listitem [ref=e493]:
                  - link "학교·공공기관 주문" [ref=e494] [cursor=pointer]:
                    - /url: /kr/institutions
                - listitem [ref=e495]:
                  - link "대량주문·기업 견적" [ref=e496] [cursor=pointer]:
                    - /url: /kr/business
                - listitem [ref=e497]:
                  - link "제휴·파트너십 문의" [ref=e498] [cursor=pointer]:
                    - /url: /kr/partnership
            - generic [ref=e499]:
              - paragraph [ref=e500]: 회사
              - list [ref=e501]:
                - listitem [ref=e502]:
                  - link "브랜드 소개" [ref=e503] [cursor=pointer]:
                    - /url: /kr/about
                - listitem [ref=e504]:
                  - link "공지사항" [ref=e505] [cursor=pointer]:
                    - /url: /kr/announcements
                - listitem [ref=e506]:
                  - link "인재채용" [ref=e507] [cursor=pointer]:
                    - /url: /kr/careers
                - listitem [ref=e508]:
                  - button "고객리뷰" [ref=e509] [cursor=pointer]
          - generic [ref=e510]:
            - generic [ref=e511]:
              - img "musticker logo" [ref=e512]
              - generic [ref=e513]: / 머스티커
            - generic [ref=e514]:
              - paragraph [ref=e515]: 고객센터
              - link "1899-5529" [ref=e516] [cursor=pointer]:
                - /url: tel:1899-5529
              - generic [ref=e517]:
                - paragraph [ref=e518]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
                - paragraph [ref=e519]:
                  - generic [ref=e520]: 구매 문의
                  - link "sales@musticker.com" [ref=e521] [cursor=pointer]:
                    - /url: mailto:sales@musticker.com
            - generic [ref=e522]:
              - link "Instagram" [ref=e523] [cursor=pointer]:
                - /url: https://www.instagram.com/musticker_official/
              - link "Naver Blog" [ref=e525] [cursor=pointer]:
                - /url: https://blog.naver.com/musticker
              - link "KakaoTalk Channel" [ref=e527] [cursor=pointer]:
                - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic [ref=e529]:
          - separator [ref=e530]
          - generic [ref=e531]:
            - generic [ref=e533]:
              - paragraph [ref=e534]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
              - paragraph [ref=e535]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
              - paragraph [ref=e536]:
                - link "이용약관" [ref=e537] [cursor=pointer]:
                  - /url: /kr/terms-of-use
                - text: ·
                - link "개인정보처리방침" [ref=e538] [cursor=pointer]:
                  - /url: /kr/privacy-policy
                - text: ·
                - button "사업자정보확인" [ref=e539] [cursor=pointer]
                - text: ·
                - link "오픈소스고지" [ref=e540] [cursor=pointer]:
                  - /url: /kr/open-source-licenses
            - paragraph [ref=e541]: © 2026 GLOPHICS Corp. All rights reserved.
  - generic [ref=e542]:
    - img [ref=e544] [cursor=pointer]
    - generic [ref=e546]:
      - img "inquiry chat bubbles" [ref=e547]
      - generic [ref=e548]:
        - heading "문의" [level=5] [ref=e549]
        - paragraph [ref=e550]: 궁금한 점이 있으신가요? 제품이나 서비스에 대해 문의사항이 있으시면 언제든 메시지를 보내주세요.
    - generic [ref=e551]:
      - generic [ref=e553]:
        - generic [ref=e555]: 문의 유형
        - button "선택" [ref=e557] [cursor=pointer]:
          - generic [ref=e558]: 선택
          - img [ref=e559]
        - generic:
          - generic:
            - list:
              - listitem:
                - link "상품":
                  - /url: javascript:;
              - listitem:
                - link "디자인 파일 업로드":
                  - /url: javascript:;
              - listitem:
                - link "결제":
                  - /url: javascript:;
              - listitem:
                - link "배송":
                  - /url: javascript:;
              - listitem:
                - link "교환/환불/취소":
                  - /url: javascript:;
              - listitem:
                - link "회원가입/멤버십":
                  - /url: javascript:;
              - listitem:
                - link "기타":
                  - /url: javascript:;
      - generic [ref=e561]:
        - generic [ref=e563] [cursor=pointer]: 성함
        - textbox "성함" [ref=e565]:
          - /placeholder: 성함을 입력해 주세요.
      - generic [ref=e566]:
        - generic [ref=e568] [cursor=pointer]: 이메일 주소
        - textbox "이메일 주소" [ref=e570]:
          - /placeholder: 이메일 주소를 입력해 주세요.
      - generic [ref=e571]:
        - generic [ref=e573]: 문의 내용
        - textbox "여기에 문의하실 내용을 입력해 주세요." [ref=e575]
      - generic [ref=e577]:
        - generic [ref=e579]: 첨부파일
        - generic [ref=e580]:
          - generic [ref=e581]:
            - generic [ref=e582]:
              - img [ref=e583]
              - paragraph [ref=e585]: 업로드할 파일을 이곳에 끌어서 올려주세요.
            - paragraph [ref=e586]: "허용되는 파일 : .eps, .ai, .psd, .pdf, .tif, .tiff, .zip, .png, .jpg, and .jpeg. 최대 4개 파일 / 총 50MB까지 업로드 가능"
          - button "파일 선택" [ref=e587] [cursor=pointer]:
            - generic [ref=e588]: 파일 선택
    - generic [ref=e589]:
      - button "취소" [ref=e590] [cursor=pointer]:
        - generic [ref=e591]: 취소
      - button "문의하기" [ref=e592] [cursor=pointer]:
        - generic [ref=e593]: 문의하기
```

# Test source

```ts
  65  |     await tab.waitForURL((url) => url.href !== 'about:blank', { waitUntil: 'domcontentloaded' });
  66  |     return tab;
  67  |   }
  68  | 
  69  |   async expectContactDetails(): Promise<void> {
  70  |     await expect(this.root.getByText(footerContact.supportLabel, { exact: true })).toBeVisible();
  71  |     await expect(this.link(footerContact.phone)).toHaveAttribute('href', `tel:${footerContact.phone}`);
  72  |     await expect(this.root.getByText(footerContact.hours, { exact: true })).toBeVisible();
  73  |     await expect(this.root.getByText(footerContact.salesLabel)).toBeVisible();
  74  |     await expect(this.link(footerContact.salesEmail)).toHaveAttribute('href', `mailto:${footerContact.salesEmail}`);
  75  |   }
  76  | 
  77  |   async expectSocialLinks(): Promise<void> {
  78  |     for (const social of footerSocialLinks) {
  79  |       await this.expectLinkTarget(this.link(social.name), social.href, true);
  80  |     }
  81  |   }
  82  | 
  83  |   async expectBusinessDetails(): Promise<void> {
  84  |     for (const detail of [
  85  |       footerBusiness.company,
  86  |       footerBusiness.representative,
  87  |       footerBusiness.registration,
  88  |       footerBusiness.mailOrderNumber,
  89  |       footerBusiness.address
  90  |     ]) {
  91  |       await expect(this.root).toContainText(detail);
  92  |     }
  93  |     await expect(this.root.getByText(footerBusiness.copyright)).toBeVisible();
  94  |   }
  95  | 
  96  |   /**
  97  |    * Opens the FTC registration lookup and returns its tab. The government page itself is stubbed:
  98  |    * what the footer owns is the URL it opens, and a third-party site's uptime is not this suite's to
  99  |    * test.
  100 |    */
  101 |   async openBusinessInfo(): Promise<Page> {
  102 |     await this.page.context().route(`${footerBusiness.ftcLookupUrl}**`, (route) =>
  103 |       route.fulfill({ contentType: 'text/html; charset=utf-8', body: '<title>FTC lookup (stubbed)</title>' })
  104 |     );
  105 |     await waitForNuxtHydration(this.page);
  106 | 
  107 |     const [tab] = await Promise.all([
  108 |       this.page.waitForEvent('popup'),
  109 |       this.root.getByRole('button', { name: footerBusiness.businessInfoButton, exact: true }).click()
  110 |     ]);
  111 |     await tab.waitForURL((url) => url.href !== 'about:blank', { waitUntil: 'domcontentloaded' });
  112 |     return tab;
  113 |   }
  114 | 
  115 |   /** 고객리뷰 is a button, not a link: on home it scrolls, elsewhere it opens home at #reviews. */
  116 |   async openReviews(): Promise<void> {
  117 |     await waitForNuxtHydration(this.page);
  118 |     await this.root.getByRole('button', { name: footerReviews.button, exact: true }).click();
  119 |     await expect.poll(() => currentPath(this.page)).toBe(appPath());
  120 |     await expect(this.page.getByRole('heading', { name: footerReviews.sectionHeading })).toBeInViewport();
  121 |   }
  122 | 
  123 |   async expectCtaBand(): Promise<void> {
  124 |     await expect(this.root.getByRole('heading', { level: 2, name: footerCta.heading })).toBeVisible();
  125 |     await expect(this.ctaButton(footerCta.inquiry)).toBeVisible();
  126 |     await expect(this.ctaButton(footerCta.order)).toBeVisible();
  127 |   }
  128 | 
  129 |   async expectNoCtaBand(): Promise<void> {
  130 |     await expect(this.root.getByRole('heading', { name: footerCta.heading })).toHaveCount(0);
  131 |     await expect(this.ctaButton(footerCta.order)).toHaveCount(0);
  132 |   }
  133 | 
  134 |   async orderNow(): Promise<void> {
  135 |     await waitForNuxtHydration(this.page);
  136 |     await this.ctaButton(footerCta.order).click();
  137 |     await expect.poll(() => currentPath(this.page)).toBe(appPath(footerCta.orderPath));
  138 |     await expect(this.page.getByRole('heading', { level: 1, name: footerCta.orderHeading })).toBeVisible();
  139 |   }
  140 | 
  141 |   /**
  142 |    * Opens the inquiry form. It has no dialog role, accessible name or test id (MUS-QA-026), so it is
  143 |    * found by its CSS class -- the documented last resort.
  144 |    */
  145 |   async openInquiry(): Promise<Locator> {
  146 |     await waitForNuxtHydration(this.page);
  147 |     const form = this.page.locator('.inquiry-modal');
  148 |     await this.ctaButton(footerCta.inquiry).click();
  149 |     await expect(form).toBeVisible();
  150 |     await expect(form.getByRole('heading', { name: footerCta.inquiryHeading, exact: true })).toBeVisible();
  151 |     return form;
  152 |   }
  153 | 
  154 |   async cancelInquiry(form: Locator): Promise<void> {
  155 |     await form.getByRole('button', { name: footerCta.inquiryCancel, exact: true }).click();
  156 |     await expect(form).toBeHidden();
  157 |   }
  158 | 
  159 |   /**
  160 |    * What an accessible modal would offer: a named dialog that takes focus, closes on Escape and
  161 |    * hands focus back to its trigger. Bounded short because MS-NAV-019 expects this to fail today.
  162 |    */
  163 |   async expectInquiryIsAccessibleDialog(): Promise<void> {
  164 |     const dialog = this.page.getByRole('dialog', { name: footerCta.inquiryHeading });
> 165 |     await expect(dialog, 'the form must be exposed as a named dialog').toBeVisible({ timeout: 3_000 });
      |                                                                        ^ Error: the form must be exposed as a named dialog
  166 |     await expect(dialog.locator(':focus'), 'focus must move into the dialog').toHaveCount(1, { timeout: 3_000 });
  167 | 
  168 |     await this.page.keyboard.press('Escape');
  169 |     await expect(dialog).toBeHidden({ timeout: 3_000 });
  170 |     await expect(this.ctaButton(footerCta.inquiry), 'focus must return to the button that opened it').toBeFocused();
  171 |   }
  172 | 
  173 |   private ctaButton(name: string): Locator {
  174 |     return this.root.getByRole('button', { name, exact: true });
  175 |   }
  176 | 
  177 |   private async expectLinkTarget(link: Locator, href: string, newTab: boolean): Promise<void> {
  178 |     await expect(link).toHaveAttribute('href', href);
  179 | 
  180 |     if (newTab) {
  181 |       await expect(link).toHaveAttribute('target', '_blank');
  182 |       await expect(link).toHaveAttribute('rel', NEW_TAB_REL);
  183 |     } else {
  184 |       await expect(link).not.toHaveAttribute('target', '_blank');
  185 |     }
  186 |   }
  187 | }
  188 | 
```