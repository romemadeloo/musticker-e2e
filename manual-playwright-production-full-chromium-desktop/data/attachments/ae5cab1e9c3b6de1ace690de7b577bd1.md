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
          - link "무료샘플팩" [ref=e34] [cursor=pointer]:
            - /url: /kr/sample-pack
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
                - heading "사진 후기 347개, 만족도는 이미 증명됐어요" [level=2] [ref=e84]:
                  - text: 사진 후기 347개,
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
                    - img "이시****" [ref=e98]
                    - generic [ref=e99]:
                      - generic [ref=e100]:
                        - heading "이시****" [level=3] [ref=e102]
                        - paragraph [ref=e103]: 배송 빠르고 다 좋아요!!
                      - generic [ref=e104]:
                        - img [ref=e105]
                        - img [ref=e107]
                        - img [ref=e109]
                        - img [ref=e111]
                        - img [ref=e113]
                        - generic [ref=e115]: 2026-12-02
                  - article "Review 2 of 16" [ref=e116] [cursor=pointer]:
                    - generic [ref=e117]:
                      - img "광양****" [ref=e118]
                      - img "AI-generated image" [ref=e119]
                    - generic [ref=e120]:
                      - generic [ref=e121]:
                        - heading "광양****" [level=3] [ref=e123]
                        - paragraph [ref=e124]: 만족합니다.
                      - generic [ref=e125]:
                        - img [ref=e126]
                        - img [ref=e128]
                        - img [ref=e130]
                        - img [ref=e132]
                        - img [ref=e134]
                        - generic [ref=e136]: 2026-12-01
                  - article "Review 3 of 16" [ref=e137] [cursor=pointer]:
                    - img "조예****" [ref=e139]
                    - generic [ref=e140]:
                      - generic [ref=e141]:
                        - heading "조예****" [level=3] [ref=e143]
                        - paragraph [ref=e144]: 인쇄 품질이 정말 선명하고 제가 보낸 시안과 색감이 똑같이 나와서 깜짝 놀랐어요. 배송도 생각보다 훨씬 빠르게 도착해서 아주 만족스럽게 잘 받았습니다. 다음에도 필요할 때 망설임 없이 여기서 다시 주문할 것 같아요.
                      - generic [ref=e145]:
                        - img [ref=e146]
                        - img [ref=e148]
                        - img [ref=e150]
                        - img [ref=e152]
                        - img [ref=e154]
                        - generic [ref=e156]: 2026-12-01
                  - article "Review 4 of 16" [ref=e157] [cursor=pointer]:
                    - img "김동****" [ref=e159]
                    - generic [ref=e160]:
                      - generic [ref=e161]:
                        - heading "김동****" [level=3] [ref=e163]
                        - paragraph [ref=e164]: 회사 로고 스티커를 주문했는데, 인쇄가 선명하고 받아본 스티커도 시안과 거의 똑같아서 마음에 들었어요. 소재도 튼튼하고, 주문 과정이 간편한 데다 배송까지 빨라서 편했습니다. 가격 대비 품질이 좋아서 만족스러운 주문이었어요!
                      - generic [ref=e165]:
                        - img [ref=e166]
                        - img [ref=e168]
                        - img [ref=e170]
                        - img [ref=e172]
                        - img [ref=e174]
                        - generic [ref=e176]: 2026-11-30
                  - article "Review 5 of 16" [ref=e177] [cursor=pointer]:
                    - img "안서****" [ref=e179]
                    - generic [ref=e180]:
                      - generic [ref=e181]:
                        - heading "안서****" [level=3] [ref=e183]
                        - paragraph [ref=e184]: 처음으로 주문한 스티커 입니다. 그 때 사이즈도 제가 원하는 대로 커스텀이 가능하고 절취선도 자유롭게 조절 가능해서 엄청 편했습니다. 그래서 추가 주문도 했고 앞으로 자주 애용하겠습니다!
                      - generic [ref=e185]:
                        - img [ref=e186]
                        - img [ref=e188]
                        - img [ref=e190]
                        - img [ref=e192]
                        - img [ref=e194]
                        - generic [ref=e196]: 2026-11-30
                  - article "Review 6 of 16" [ref=e197] [cursor=pointer]:
                    - img "안서****" [ref=e199]
                    - generic [ref=e200]:
                      - generic [ref=e201]:
                        - heading "안서****" [level=3] [ref=e203]
                        - paragraph [ref=e204]: 저번에 스티커 주문한 것 잘 받았습니다. 색감도 선명하고 케이스 등에 붙일 정도로 튼튼하네요. 앞으로도 자주 애용하겠습니다!
                      - generic [ref=e205]:
                        - img [ref=e206]
                        - img [ref=e208]
                        - img [ref=e210]
                        - img [ref=e212]
                        - img [ref=e214]
                        - generic [ref=e216]: 2026-11-30
                  - article "Review 7 of 16" [ref=e217] [cursor=pointer]:
                    - img "Jo****" [ref=e219]
                    - generic [ref=e220]:
                      - generic [ref=e221]:
                        - heading "Jo****" [level=3] [ref=e223]
                        - paragraph [ref=e224]: 주문 과정이 정말 간편해서 마음에 쏙 들었어요. 도착한 스티커를 보니 인쇄 품질도 선명하고 소재가 튼튼해서 오랫동안 잘 쓸 수 있을 것 같아요. 다음에도 필요할 때 고민 없이 여기서 다시 주문할게요.
                      - generic [ref=e225]:
                        - img [ref=e226]
                        - img [ref=e228]
                        - img [ref=e230]
                        - img [ref=e232]
                        - img [ref=e234]
                        - generic [ref=e236]: 2026-11-30
                  - article "Review 8 of 16" [ref=e237] [cursor=pointer]:
                    - img "정희****" [ref=e239]
                    - generic [ref=e240]:
                      - generic [ref=e241]:
                        - heading "정희****" [level=3] [ref=e243]
                        - paragraph [ref=e244]: 스티커를 처음 주문해보는데 정말 잘 선택한 것 같아요! 퀄리티도 너무 좋고 제작하기도 간편하고.. 그리고 또 배송이 너무 빨라서 놀랐습니다!! 앞으로도 자주 이용할 것 같아요~ 감사합니다><//
                      - generic [ref=e245]:
                        - img [ref=e246]
                        - img [ref=e248]
                        - img [ref=e250]
                        - img [ref=e252]
                        - img [ref=e254]
                        - generic [ref=e256]: 2026-11-30
                  - article "Review 9 of 16" [ref=e257] [cursor=pointer]:
                    - generic [ref=e258]:
                      - generic:
                        - img
                    - generic [ref=e260]:
                      - generic [ref=e261]:
                        - heading "오태****" [level=3] [ref=e263]
                        - paragraph [ref=e264]: 급하게 주문했는데, 다음날 바로 배송되어서 너무감사했습니다!!
                      - generic [ref=e265]:
                        - img [ref=e266]
                        - img [ref=e268]
                        - img [ref=e270]
                        - img [ref=e272]
                        - img [ref=e274]
                        - generic [ref=e276]: 2026-11-29
                  - article "Review 10 of 16" [ref=e277] [cursor=pointer]:
                    - img "박정****" [ref=e279]
                    - generic [ref=e280]:
                      - generic [ref=e281]:
                        - heading "박정****" [level=3] [ref=e283]
                        - paragraph [ref=e284]: 포장도 꼼꼼하게 해주시고, 품질좋게 제작해주셨습니다~! 급하게 필요했는데 너무 좋았어요! 감사합니다
                      - generic [ref=e285]:
                        - img [ref=e286]
                        - img [ref=e288]
                        - img [ref=e290]
                        - img [ref=e292]
                        - img [ref=e294]
                        - generic [ref=e296]: 2026-11-27
                  - article "Review 11 of 16" [ref=e297] [cursor=pointer]:
                    - img "권제****" [ref=e299]
                    - generic [ref=e300]:
                      - generic [ref=e301]:
                        - heading "권제****" [level=3] [ref=e303]
                        - paragraph [ref=e304]: 이 캐릭터가 제일 인기 많앗어요! 색감도 별로 다른 것 같지 않아요 ㅎㅎㅎ이쁘게 뽑아주셔서 감사합니다
                      - generic [ref=e305]:
                        - img [ref=e306]
                        - img [ref=e308]
                        - img [ref=e310]
                        - img [ref=e312]
                        - img [ref=e314]
                        - generic [ref=e316]: 2026-11-27
                  - article "Review 12 of 16" [ref=e317] [cursor=pointer]:
                    - img "권제****" [ref=e319]
                    - generic [ref=e320]:
                      - generic [ref=e321]:
                        - heading "권제****" [level=3] [ref=e323]
                        - paragraph [ref=e324]: 너무 이뻐요!!!! 다음에도 캐릭터 스티커로 뽑을 때 여기 사용할 거에요 ㅠ 홀로그램 스티커도 뽑아보구 싶네요
                      - generic [ref=e325]:
                        - img [ref=e326]
                        - img [ref=e328]
                        - img [ref=e330]
                        - img [ref=e332]
                        - img [ref=e334]
                        - generic [ref=e336]: 2026-11-27
                  - article "Review 13 of 16" [ref=e337] [cursor=pointer]:
                    - img "권제****" [ref=e339]
                    - generic [ref=e340]:
                      - generic [ref=e341]:
                        - heading "권제****" [level=3] [ref=e343]
                        - paragraph [ref=e344]: 귀여웡요 조각스티커하길 잘한것같애요
                      - generic [ref=e345]:
                        - img [ref=e346]
                        - img [ref=e348]
                        - img [ref=e350]
                        - img [ref=e352]
                        - img [ref=e354]
                        - generic [ref=e356]: 2026-11-27
                  - article "Review 14 of 16" [ref=e357] [cursor=pointer]:
                    - img "권제****" [ref=e359]
                    - generic [ref=e360]:
                      - generic [ref=e361]:
                        - heading "권제****" [level=3] [ref=e363]
                        - paragraph [ref=e364]: 너무너문귀여워요 또 살거에요ㅠㅠ 너무 많이 소진됐어요
                      - generic [ref=e365]:
                        - img [ref=e366]
                        - img [ref=e368]
                        - img [ref=e370]
                        - img [ref=e372]
                        - img [ref=e374]
                        - generic [ref=e376]: 2026-11-27
                  - article "Review 15 of 16" [ref=e377] [cursor=pointer]:
                    - img "정혜****" [ref=e379]
                    - generic [ref=e380]:
                      - generic [ref=e381]:
                        - heading "정혜****" [level=3] [ref=e383]
                        - paragraph [ref=e384]: 선명한 인쇄 품질 빠른 배송 모두 좋은데 떼서 붙이기가 힘들었어요. 한 장 한 장 떼는데 잘 벌어지지 않아서 시간이 좀 걸렸어요. 떼기 쉽게 테두리가 있게 제작되면 좋은데 한 장씩 모양 그대로 재단이 되어 사용하기 불편해요.
                      - generic [ref=e385]:
                        - img [ref=e386]
                        - img [ref=e388]
                        - img [ref=e390]
                        - generic [ref=e392]: 2026-11-27
                  - article "Review 16 of 16" [ref=e393] [cursor=pointer]:
                    - img "권제****" [ref=e395]
                    - generic [ref=e396]:
                      - generic [ref=e397]:
                        - heading "권제****" [level=3] [ref=e399]
                        - paragraph [ref=e400]: 당장 내일 전시회때문에 굿즈가 필요한 상황이었는데 솔직히 전시 중간에 배송올 줄 알았고 시켰거든요 근데 배송이 진짜 빨라요 24시간 안에 받은 듯 조각스티커<< 사려면 앞으로 여기서 사려구요..ㅎㅎ 세어봤는데 조금 더 넣어주신 것 같아요 감사합니다!!
                      - generic [ref=e401]:
                        - img [ref=e402]
                        - img [ref=e404]
                        - img [ref=e406]
                        - img [ref=e408]
                        - img [ref=e410]
                        - generic [ref=e412]: 2026-11-26
          - generic [ref=e414]:
            - article [ref=e415]:
              - img "100% 품질 보장" [ref=e417]
              - generic [ref=e418]:
                - heading "100% 품질 보장" [level=3] [ref=e419]
                - paragraph [ref=e420]: 문제가 생기면 변명하지 않습니다 재인쇄 또는 환불까지 끝까지 책임집니다
            - article [ref=e421]:
              - img "오늘 제작 · 내일 발송" [ref=e423]
              - generic [ref=e424]:
                - heading "오늘 제작 · 내일 발송" [level=3] [ref=e425]
                - paragraph [ref=e426]: 디자인 승인 후 바로 제작이 시작되며, 승인이 빠를수록 다음 날 바로 출고됩니다
            - article [ref=e427]:
              - img "5만원 이상 무료배송" [ref=e429]
              - generic [ref=e430]:
                - heading "5만원 이상 무료배송" [level=3] [ref=e431]
                - paragraph [ref=e432]: 기본 배송비는 3,000원이며, 5만원 이상 주문 시 무료배송입니다
      - navigation "네이버 톡톡으로 문의하기" [ref=e433]:
        - link "카카오채널로 문의하기" [ref=e434] [cursor=pointer]:
          - /url: https://pf.kakao.com/_nJxnTX/chat
          - generic:
            - generic:
              - generic:
                - img
              - paragraph: 카카오채널로 문의하기
          - img [ref=e436]
        - link "네이버 톡톡 으로 문의하기" [ref=e437] [cursor=pointer]:
          - /url: https://talk.naver.com/ct/w2luxqo
          - generic:
            - generic:
              - generic:
                - img
              - paragraph: 네이버 톡톡 으로 문의하기
          - img [ref=e439]
        - button "이메일로 문의하기" [ref=e440] [cursor=pointer]:
          - generic:
            - generic:
              - generic:
                - img
              - paragraph: 이메일로 문의하기
          - img [ref=e442]
      - button [ref=e443] [cursor=pointer]:
        - img [ref=e444]
    - contentinfo [ref=e446]:
      - generic [ref=e449]:
        - heading "처음 주문해도 걱정할 필요 없어요" [level=2] [ref=e450]
        - generic [ref=e451]:
          - button "제작 문의하기" [active] [ref=e452] [cursor=pointer]:
            - generic [ref=e453]: 제작 문의하기
          - button "바로 주문하기" [ref=e454] [cursor=pointer]:
            - generic [ref=e455]: 바로 주문하기
      - generic [ref=e458]:
        - generic [ref=e459]:
          - generic [ref=e460]:
            - generic [ref=e461]:
              - paragraph [ref=e462]: 제품
              - list [ref=e463]:
                - listitem [ref=e464]:
                  - link "스티커" [ref=e465] [cursor=pointer]:
                    - /url: /kr/stickers
                - listitem [ref=e466]:
                  - link "롤스티커" [ref=e467] [cursor=pointer]:
                    - /url: /kr/roll-stickers
                - listitem [ref=e468]:
                  - link "판스티커" [ref=e469] [cursor=pointer]:
                    - /url: /kr/sheet-stickers
                - listitem [ref=e470]:
                  - link "홀로그램 스티커" [ref=e471] [cursor=pointer]:
                    - /url: /kr/stickers/hologram-sticker
                - listitem [ref=e472]:
                  - link "글자 커팅 스티커" [ref=e473] [cursor=pointer]:
                    - /url: /kr/stickers/vinyl-lettering
            - generic [ref=e474]:
              - paragraph [ref=e475]: 주문 안내
              - list [ref=e476]:
                - listitem [ref=e477]:
                  - link "주문 방법" [ref=e478] [cursor=pointer]:
                    - /url: /kr/faq?topic=order
                - listitem [ref=e479]:
                  - link "파일 가이드" [ref=e480] [cursor=pointer]:
                    - /url: /kr/faq?topic=artwork
                - listitem [ref=e481]:
                  - link "배송 안내" [ref=e482] [cursor=pointer]:
                    - /url: /kr/faq?topic=order&question=shippingStart
                - listitem [ref=e483]:
                  - link "재인쇄ㆍ환불안내" [ref=e484] [cursor=pointer]:
                    - /url: /kr/faq?topic=refund
                - listitem [ref=e485]:
                  - link "자주 묻는 질문" [ref=e486] [cursor=pointer]:
                    - /url: /kr/faq
            - generic [ref=e487]:
              - paragraph [ref=e488]: 혜택·지원
              - list [ref=e489]:
                - listitem [ref=e490]:
                  - link "학교·공공기관 주문" [ref=e491] [cursor=pointer]:
                    - /url: /kr/institutions
                - listitem [ref=e492]:
                  - link "대량주문·기업 견적" [ref=e493] [cursor=pointer]:
                    - /url: /kr/business
                - listitem [ref=e494]:
                  - link "제휴·파트너십 문의" [ref=e495] [cursor=pointer]:
                    - /url: /kr/partnership
            - generic [ref=e496]:
              - paragraph [ref=e497]: 회사
              - list [ref=e498]:
                - listitem [ref=e499]:
                  - link "브랜드 소개" [ref=e500] [cursor=pointer]:
                    - /url: /kr/about
                - listitem [ref=e501]:
                  - link "공지사항" [ref=e502] [cursor=pointer]:
                    - /url: /kr/announcements
                - listitem [ref=e503]:
                  - link "인재채용" [ref=e504] [cursor=pointer]:
                    - /url: /kr/careers
                - listitem [ref=e505]:
                  - button "고객리뷰" [ref=e506] [cursor=pointer]
          - generic [ref=e507]:
            - generic [ref=e508]:
              - img "musticker logo" [ref=e509]
              - generic [ref=e510]: / 머스티커
            - generic [ref=e511]:
              - paragraph [ref=e512]: 고객센터
              - link "1899-5529" [ref=e513] [cursor=pointer]:
                - /url: tel:1899-5529
              - generic [ref=e514]:
                - paragraph [ref=e515]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
                - paragraph [ref=e516]:
                  - generic [ref=e517]: 구매 문의
                  - link "sales@musticker.com" [ref=e518] [cursor=pointer]:
                    - /url: mailto:sales@musticker.com
            - generic [ref=e519]:
              - link "Instagram" [ref=e520] [cursor=pointer]:
                - /url: https://www.instagram.com/musticker_official/
              - link "Naver Blog" [ref=e522] [cursor=pointer]:
                - /url: https://blog.naver.com/musticker
              - link "KakaoTalk Channel" [ref=e524] [cursor=pointer]:
                - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic [ref=e526]:
          - separator [ref=e527]
          - generic [ref=e528]:
            - generic [ref=e530]:
              - paragraph [ref=e531]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
              - paragraph [ref=e532]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
              - paragraph [ref=e533]:
                - link "이용약관" [ref=e534] [cursor=pointer]:
                  - /url: /kr/terms-of-use
                - text: ·
                - link "개인정보처리방침" [ref=e535] [cursor=pointer]:
                  - /url: /kr/privacy-policy
                - text: ·
                - button "사업자정보확인" [ref=e536] [cursor=pointer]
                - text: ·
                - link "오픈소스고지" [ref=e537] [cursor=pointer]:
                  - /url: /kr/open-source-licenses
            - paragraph [ref=e538]: © 2026 GLOPHICS Corp. All rights reserved.
  - generic [ref=e539]:
    - img [ref=e541] [cursor=pointer]
    - generic [ref=e543]:
      - img "inquiry chat bubbles" [ref=e544]
      - generic [ref=e545]:
        - heading "문의" [level=5] [ref=e546]
        - paragraph [ref=e547]: 궁금한 점이 있으신가요? 제품이나 서비스에 대해 문의사항이 있으시면 언제든 메시지를 보내주세요.
    - generic [ref=e548]:
      - generic [ref=e550]:
        - generic [ref=e552]: 문의 유형
        - button "선택" [ref=e554] [cursor=pointer]:
          - generic [ref=e555]: 선택
          - img [ref=e556]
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
      - generic [ref=e558]:
        - generic [ref=e560] [cursor=pointer]: 성함
        - textbox "성함" [ref=e562]:
          - /placeholder: 성함을 입력해 주세요.
      - generic [ref=e563]:
        - generic [ref=e565] [cursor=pointer]: 이메일 주소
        - textbox "이메일 주소" [ref=e567]:
          - /placeholder: 이메일 주소를 입력해 주세요.
      - generic [ref=e568]:
        - generic [ref=e570]: 문의 내용
        - textbox "여기에 문의하실 내용을 입력해 주세요." [ref=e572]
      - generic [ref=e574]:
        - generic [ref=e576]: 첨부파일
        - generic [ref=e577]:
          - generic [ref=e578]:
            - generic [ref=e579]:
              - img [ref=e580]
              - paragraph [ref=e582]: 업로드할 파일을 이곳에 끌어서 올려주세요.
            - paragraph [ref=e583]: "허용되는 파일 : .eps, .ai, .psd, .pdf, .tif, .tiff, .zip, .png, .jpg, and .jpeg. 최대 4개 파일 / 총 50MB까지 업로드 가능"
          - button "파일 선택" [ref=e584] [cursor=pointer]:
            - generic [ref=e585]: 파일 선택
    - generic [ref=e586]:
      - button "취소" [ref=e587] [cursor=pointer]:
        - generic [ref=e588]: 취소
      - button "문의하기" [ref=e589] [cursor=pointer]:
        - generic [ref=e590]: 문의하기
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