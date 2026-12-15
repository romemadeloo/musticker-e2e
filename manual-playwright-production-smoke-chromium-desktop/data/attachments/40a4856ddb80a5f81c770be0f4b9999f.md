# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/discovery/category-discovery.spec.ts >> Category discovery >> MS-DSC-001 sticker category lists expected product links
- Location: tests/e2e/storefront/discovery/category-discovery.spec.ts:8:3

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
          - link "스티커" [ref=e31]:
            - /url: javascript:;
          - link "롤스티커" [ref=e32] [cursor=pointer]:
            - /url: javascript:;
          - link "판스티커" [ref=e33] [cursor=pointer]:
            - /url: javascript:;
        - link "스튜디오 에디터" [ref=e34] [cursor=pointer]:
          - /url: /kr/studio
  - main [ref=e35]:
    - generic [ref=e36]:
      - generic [ref=e39]:
        - generic [ref=e40]:
          - generic [ref=e41]:
            - heading "스티커" [level=1] [ref=e42]
            - paragraph [ref=e43]: 다양한 스타일의 커스텀 스티커를 만들어보세요. 오래 사용할 수 있는 프리미엄 소재로 제작합니다. 브랜드, 비즈니스, 크리에이터 모두에게 잘 어울리며, 빠른 시안 확인과 신속한 제작·배송으로 편리하게 주문할 수 있습니다.
          - generic [ref=e44]:
            - generic [ref=e47]:
              - generic [ref=e48]:
                - paragraph [ref=e49]: 300+
                - generic [ref=e50]:
                  - generic [ref=e51]: "4.9"
                  - img [ref=e52]
              - paragraph [ref=e54]: 고객 리뷰
            - link "샘플 신청하기" [ref=e56] [cursor=pointer]:
              - /url: /kr/sample-pack
              - generic [ref=e57]: 샘플 신청하기
        - img "스티커" [ref=e59]
      - navigation [ref=e62]:
        - link "자유형 조각스티커" [active] [ref=e63] [cursor=pointer]:
          - /url: /kr/stickers/die-cut-sticker
          - paragraph [ref=e65]: 자유형 조각스티커
        - link "원형 스티커" [ref=e66] [cursor=pointer]:
          - /url: /kr/stickers/circle-sticker
          - paragraph [ref=e68]: 원형 스티커
        - link "직사각형 스티커" [ref=e69] [cursor=pointer]:
          - /url: /kr/stickers/rectangle-sticker
          - paragraph [ref=e71]: 직사각형 스티커
        - link "정사각형 스티커" [ref=e72] [cursor=pointer]:
          - /url: /kr/stickers/square-sticker
          - paragraph [ref=e74]: 정사각형 스티커
        - link "타원형 스티커" [ref=e75] [cursor=pointer]:
          - /url: /kr/stickers/oval-sticker
          - paragraph [ref=e77]: 타원형 스티커
        - link "둥근 사각 스티커" [ref=e78] [cursor=pointer]:
          - /url: /kr/stickers/rounded-sticker
          - paragraph [ref=e80]: 둥근 사각 스티커
        - link "도무송 스티커" [ref=e81] [cursor=pointer]:
          - /url: /kr/stickers/kiss-cut-sticker
          - paragraph [ref=e83]: 도무송 스티커
        - link "판스티커" [ref=e84] [cursor=pointer]:
          - /url: /kr/stickers/sticker-sheet
          - paragraph [ref=e86]: 판스티커
        - link "투명 스티커" [ref=e87] [cursor=pointer]:
          - /url: /kr/stickers/clear-sticker
          - paragraph [ref=e89]: 투명 스티커
        - link "홀로그램 스티커" [ref=e90] [cursor=pointer]:
          - /url: /kr/stickers/hologram-sticker
          - paragraph [ref=e92]: 홀로그램 스티커
        - link "풀 컬러 레터링 스티커" [ref=e93] [cursor=pointer]:
          - /url: /kr/stickers/transfer-sticker
          - paragraph [ref=e95]: 풀 컬러 레터링 스티커
        - link "글자 커팅 스티커" [ref=e96] [cursor=pointer]:
          - /url: /kr/stickers/vinyl-lettering
          - paragraph [ref=e98]: 글자 커팅 스티커
      - generic [ref=e100]:
        - article [ref=e101]:
          - generic [ref=e104]:
            - heading "색감은 생생하게, 내구성은 완벽하게" [level=2] [ref=e105]
            - paragraph [ref=e106]: 고품질 인쇄와 두꺼운 소재로 구현한 화려하고 선명한 색감. 비, 햇빛, 고온에도 쉽게 흐려지지 않는 뛰어난 내구성. 붙이는 순간부터 오래도록 변하지 않는 품질을 느껴보세요.
        - article [ref=e107]:
          - generic [ref=e110]:
            - heading "쉽게 붙이고, 깔끔하게 제거" [level=2] [ref=e111]
            - paragraph [ref=e112]: 매끄럽게 부착되고, 흔적 없이 깔끔하게 떨어집니다. 접착은 강력하지만, 표면은 안전하게 보호합니다. 필요할 땐 단번에 제거되고, 남는 건 깔끔함뿐입니다.
        - article [ref=e113]:
          - generic [ref=e116]:
            - heading "디자인에 맞게 정확하게 컷팅" [level=2] [ref=e117]
            - paragraph [ref=e118]: 로고, 일러스트, 사진을 업로드하면 컷팅선에 맞춰 정밀하게 스티커로 제작됩니다. 복잡한 패턴도 머스티커의 고유한 절단 기술로 완벽하게 표현됩니다.
      - generic [ref=e121]:
        - generic [ref=e122]:
          - generic [ref=e123]:
            - heading "사진만 올리면, 스티커 완성" [level=2] [ref=e124]
            - paragraph [ref=e125]: 사진을 올리면 스티커 모양을 바로 확인할 수 있어요. 크기와 커팅라인도 원하는 대로 조절하고, 완성된 모습 그대로 주문하세요.
          - button "주문 방법 보기" [ref=e126] [cursor=pointer]:
            - generic [ref=e127]: 주문 방법 보기
            - img [ref=e128]
        - img "가을 공원 잔디밭에서 하얀 강아지와 함께 뛰어오는 아이를 스마트폰으로 촬영하는 여성" [ref=e131]
      - generic [ref=e133]:
        - generic [ref=e134]:
          - generic [ref=e135]:
            - generic [ref=e136]: 좋아요 😀
            - img "4.9 out of 5" [ref=e137]:
              - img [ref=e138]
              - img [ref=e140]
              - img [ref=e142]
              - img [ref=e144]
              - img [ref=e146]
            - generic [ref=e148]: "4.9"
          - heading "372개 사진 후기가 보장해요" [level=2] [ref=e149]
          - paragraph [ref=e150]: 직접 사용한 고객들의 생생한 리뷰를 확인해보세요. 리얼 사용 이미지와 함께 실제 만족도를 보여드립니다.
          - generic [ref=e151]:
            - button "이전 리뷰" [disabled] [ref=e152] [cursor=pointer]:
              - img [ref=e153]
              - generic [ref=e155]: 이전 리뷰
            - button "다음 리뷰" [ref=e156] [cursor=pointer]:
              - img [ref=e157]
              - generic [ref=e159]: 다음 리뷰
        - generic [ref=e161]:
          - article [ref=e163] [cursor=pointer]:
            - generic [ref=e164]:
              - img "김효****" [ref=e166]
              - paragraph [ref=e168]: 배송도 엄청 빠르고 안전하게 배송되어서 넘 좋아요! 이번에 처음 주문했었는데 만족합니다.
            - generic [ref=e169]:
              - generic [ref=e170]:
                - generic [ref=e171]: 김
                - generic [ref=e172]:
                  - strong [ref=e173]: 김효****
                  - generic [ref=e174]: 2026-12-14
              - generic [ref=e175]:
                - img [ref=e176]
                - img [ref=e178]
                - img [ref=e180]
                - img [ref=e182]
                - img [ref=e184]
          - article [ref=e187] [cursor=pointer]:
            - generic [ref=e188]:
              - generic [ref=e189]:
                - img "윤지****" [ref=e190]
                - img "AI-generated image" [ref=e191]
              - paragraph [ref=e193]: 주문 간편하고 발송 빠르고 퀄리티 좋아요 또 스티커 필요할 거 같은데 그때 다시 주문하러 올게요
            - generic [ref=e194]:
              - generic [ref=e195]:
                - generic [ref=e196]: 윤
                - generic [ref=e197]:
                  - strong [ref=e198]: 윤지****
                  - generic [ref=e199]: 2026-12-14
              - generic [ref=e200]:
                - img [ref=e201]
                - img [ref=e203]
                - img [ref=e205]
                - img [ref=e207]
                - img [ref=e209]
          - article [ref=e212] [cursor=pointer]:
            - generic [ref=e213]:
              - generic [ref=e214]:
                - img "정정****" [ref=e215]
                - img "AI-generated image" [ref=e216]
              - paragraph [ref=e218]: 오토바이 타면서 뭔가 남기고 싶어서 스티커 주문했습니다. 너무 만족스럽고 이쁘게 잘 나와서 좋습니다.
            - generic [ref=e219]:
              - generic [ref=e220]:
                - generic [ref=e221]: 정
                - generic [ref=e222]:
                  - strong [ref=e223]: 정정****
                  - generic [ref=e224]: 2026-12-12
              - generic [ref=e225]:
                - img [ref=e226]
                - img [ref=e228]
                - img [ref=e230]
                - img [ref=e232]
                - img [ref=e234]
          - article [ref=e237] [cursor=pointer]:
            - generic [ref=e238]:
              - img "조옥****" [ref=e240]
              - paragraph [ref=e242]: 주문하기 쉬웠고 적은 갯수도 주문할 수 있어서 만족스러워요.
            - generic [ref=e243]:
              - generic [ref=e244]:
                - generic [ref=e245]: 조
                - generic [ref=e246]:
                  - strong [ref=e247]: 조옥****
                  - generic [ref=e248]: 2026-12-12
              - generic [ref=e249]:
                - img [ref=e250]
                - img [ref=e252]
                - img [ref=e254]
                - img [ref=e256]
                - img [ref=e258]
          - article [ref=e261] [cursor=pointer]:
            - generic [ref=e262]:
              - img "다경" [ref=e264]
              - paragraph [ref=e266]: 아이가 그린 그림으로 스티커를 만들어봤는데요, 생각보다 퀄리티가 너무 좋아서 대만족이에요. 아이도 엄청 뿌듯해하구요^^ 그림 아웃라인을 따라 배경을 삭제하는 편집 기능을 이용했는데, 좋으면서도, 그림에 따라 색상이 함께 빠져버려서 아쉽기도 했어요.
            - generic [ref=e267]:
              - generic [ref=e268]:
                - generic [ref=e269]: 다
                - generic [ref=e270]:
                  - strong [ref=e271]: 다경
                  - generic [ref=e272]: 2026-12-11
              - generic [ref=e273]:
                - img [ref=e274]
                - img [ref=e276]
                - img [ref=e278]
                - img [ref=e280]
          - article [ref=e283] [cursor=pointer]:
            - generic [ref=e284]:
              - generic [ref=e285]:
                - img "소운" [ref=e286]
                - img "AI-generated image" [ref=e287]
              - paragraph [ref=e289]: 두개요청해서 같이왔어요 좋은품질 빠른배손 감사합니다~!
            - generic [ref=e290]:
              - generic [ref=e291]:
                - generic [ref=e292]: 소
                - generic [ref=e293]:
                  - strong [ref=e294]: 소운
                  - generic [ref=e295]: 2026-12-11
              - generic [ref=e296]:
                - img [ref=e297]
                - img [ref=e299]
                - img [ref=e301]
                - img [ref=e303]
                - img [ref=e305]
          - article [ref=e308] [cursor=pointer]:
            - generic [ref=e309]:
              - generic [ref=e310]:
                - img "소운" [ref=e311]
                - img "AI-generated image" [ref=e312]
              - paragraph [ref=e314]: 너무이쁘게 잘나왔어요 요청드렸던 개수보다 더 와가지구 사내분들에게 나눠드리기 편했습니다~! 좋은품질 빠른배송 감사합니다!
            - generic [ref=e315]:
              - generic [ref=e316]:
                - generic [ref=e317]: 소
                - generic [ref=e318]:
                  - strong [ref=e319]: 소운
                  - generic [ref=e320]: 2026-12-11
              - generic [ref=e321]:
                - img [ref=e322]
                - img [ref=e324]
                - img [ref=e326]
                - img [ref=e328]
                - img [ref=e330]
          - article [ref=e333] [cursor=pointer]:
            - generic [ref=e334]:
              - generic [ref=e335]:
                - img "이수****" [ref=e336]
                - img "AI-generated image" [ref=e337]
              - paragraph [ref=e339]: 주문 과정도 간편하고 배송도 정말 빨라서 마음에 쏙 들었어요. 걱정했던 인쇄 품질도 화면에서 본 시안과 똑같이 아주 선명하게 잘 나와서 가격 대비 정말 만족스러워요. 다음에도 스티커 필요할 때 꼭 다시 찾게 될 것 같아요.
            - generic [ref=e340]:
              - generic [ref=e341]:
                - generic [ref=e342]: 이
                - generic [ref=e343]:
                  - strong [ref=e344]: 이수****
                  - generic [ref=e345]: 2026-12-11
              - generic [ref=e346]:
                - img [ref=e347]
                - img [ref=e349]
                - img [ref=e351]
                - img [ref=e353]
                - img [ref=e355]
          - article [ref=e358] [cursor=pointer]:
            - generic [ref=e359]:
              - img "박가****" [ref=e361]
              - paragraph [ref=e363]: 주문 과정도 엄청 매끄러웠고 배송도 굉장히 빠르고 스티커 퀄리티도 정말 좋아요! 기대이상입니다:) 머스티커 잘될 이유밖에 없네요!
            - generic [ref=e364]:
              - generic [ref=e365]:
                - generic [ref=e366]: 박
                - generic [ref=e367]:
                  - strong [ref=e368]: 박가****
                  - generic [ref=e369]: 2026-12-10
              - generic [ref=e370]:
                - img [ref=e371]
                - img [ref=e373]
                - img [ref=e375]
                - img [ref=e377]
                - img [ref=e379]
          - article [ref=e382] [cursor=pointer]:
            - generic [ref=e383]:
              - generic [ref=e384]:
                - img "신우****" [ref=e385]
                - img "AI-generated image" [ref=e386]
              - paragraph [ref=e388]: 색상이 반투명이네요? 불투명 색상 구현은 안되나요?
            - generic [ref=e389]:
              - generic [ref=e390]:
                - generic [ref=e391]: 신
                - generic [ref=e392]:
                  - strong [ref=e393]: 신우****
                  - generic [ref=e394]: 2026-12-09
              - img [ref=e396]
          - article [ref=e399] [cursor=pointer]:
            - generic [ref=e400]:
              - generic [ref=e401]:
                - img "김동****" [ref=e402]
                - img "AI-generated image" [ref=e403]
              - paragraph [ref=e405]: 너무 만족스럽게 사용했습니다. 다소 촉박한 일정으로 제작하게 되었는데 예정대로 배송도 잘 받았고 스티커도 예쁘게 잘 인쇄되었어요!
            - generic [ref=e406]:
              - generic [ref=e407]:
                - generic [ref=e408]: 김
                - generic [ref=e409]:
                  - strong [ref=e410]: 김동****
                  - generic [ref=e411]: 2026-12-07
              - generic [ref=e412]:
                - img [ref=e413]
                - img [ref=e415]
                - img [ref=e417]
                - img [ref=e419]
                - img [ref=e421]
          - article [ref=e424] [cursor=pointer]:
            - generic [ref=e425]:
              - img "안휘****" [ref=e427]
              - paragraph [ref=e429]: 웹사이트에서 원하던 대로 주문하는 방법이 복잡하지 않아 편했고 빠르게 받아볼 수 있었습니다. 모니터로 보던 시안 그대로 색감이 또렷하게 잘 나왔고 소재 자체가 잘 찢어지지 않는 소재라 아주 튼튼합니다. 가격이 상당히 싸서 크게 기대 하지 않고 소량만 주문 했는데 더 주문해도 됐었을 거 같아요. 가격도 착하고 퀄리티도 너무 좋습니다.
            - generic [ref=e430]:
              - generic [ref=e431]:
                - generic [ref=e432]: 안
                - generic [ref=e433]:
                  - strong [ref=e434]: 안휘****
                  - generic [ref=e435]: 2026-12-06
              - generic [ref=e436]:
                - img [ref=e437]
                - img [ref=e439]
                - img [ref=e441]
                - img [ref=e443]
                - img [ref=e445]
          - article [ref=e448] [cursor=pointer]:
            - generic [ref=e449]:
              - img "Se****" [ref=e451]
              - paragraph [ref=e453]: 결과물도 배송도 정말 감사합니다 친절한 상담덕분에 잘나온것같습니다
            - generic [ref=e454]:
              - generic [ref=e455]:
                - generic [ref=e456]: S
                - generic [ref=e457]:
                  - strong [ref=e458]: Se****
                  - generic [ref=e459]: 2026-12-05
              - generic [ref=e460]:
                - img [ref=e461]
                - img [ref=e463]
                - img [ref=e465]
                - img [ref=e467]
                - img [ref=e469]
          - article [ref=e472] [cursor=pointer]:
            - generic [ref=e473]:
              - img "박정****" [ref=e475]
              - paragraph [ref=e477]: 잘 받았습니다 너무 감사합니다~
            - generic [ref=e478]:
              - generic [ref=e479]:
                - img "박정**** avatar" [ref=e480]
                - generic [ref=e481]:
                  - strong [ref=e482]: 박정****
                  - generic [ref=e483]: 2026-12-05
              - generic [ref=e484]:
                - img [ref=e485]
                - img [ref=e487]
                - img [ref=e489]
                - img [ref=e491]
                - img [ref=e493]
          - article [ref=e496] [cursor=pointer]:
            - generic [ref=e497]:
              - generic [ref=e498]:
                - img "강선****" [ref=e499]
                - img "AI-generated image" [ref=e500]
              - paragraph [ref=e502]: 파일 규격 검토도 해주시고 직접 칼선도 넣어주셔서 처음 해보는데도 만족스러운 결과물을 받았어요. 제가 견적 여러군데 해봤는데 가격도 제일 합리적이었습니다. 강력 추천합니다.
            - generic [ref=e503]:
              - generic [ref=e504]:
                - generic [ref=e505]: 강
                - generic [ref=e506]:
                  - strong [ref=e507]: 강선****
                  - generic [ref=e508]: 2026-12-05
              - generic [ref=e509]:
                - img [ref=e510]
                - img [ref=e512]
                - img [ref=e514]
                - img [ref=e516]
                - img [ref=e518]
          - article [ref=e521] [cursor=pointer]:
            - generic [ref=e522]:
              - img "서승****" [ref=e524]
              - paragraph [ref=e526]: 일주일도 안되는 기간에 스티커 주문제작 해주는 데가 잘 없어서 좀 난감했는데 여기는 되게 빠른것 같아서 주문했어요. 실제로 엄청 빨리왔습니다 정말 감사합니다~ 시안 확정도 직접 빠르게 할 수 있어서 정말 편했어요!!
            - generic [ref=e527]:
              - generic [ref=e528]:
                - generic [ref=e529]: 서
                - generic [ref=e530]:
                  - strong [ref=e531]: 서승****
                  - generic [ref=e532]: 2026-12-04
              - generic [ref=e533]:
                - img [ref=e534]
                - img [ref=e536]
                - img [ref=e538]
                - img [ref=e540]
                - img [ref=e542]
      - generic [ref=e545]:
        - generic [ref=e546]:
          - img "text" [ref=e547]
          - generic [ref=e548]:
            - heading "스티커 FAQ" [level=2] [ref=e549]
            - paragraph [ref=e550]:
              - text: 멤버십, 주문, 디자인 파일 업로드, 인쇄, 결제, 반품·환불에 대한 자세한 내용은 자주 묻는
              - link "질문(FAQ) 페이지에서 확인해 주세요" [ref=e551] [cursor=pointer]:
                - /url: https://www.musticker.com/faq
              - text: .
        - generic [ref=e552]:
          - generic [ref=e553]:
            - generic [ref=e554] [cursor=pointer]:
              - heading "어떤 종류의 스티커를 제작할 수 있나요?" [level=3] [ref=e555]
              - paragraph [ref=e558]: 머스티커에서는 자유형 스티커, 도무송 스티커, 투명 스티커, 홀로그램 스티커, 레터링 스티커, 종이 스티커 등 다양한 종류의 스티커를 제작할 수 있습니다. 원하는 모양, 소재, 사이즈를 선택하여 용도에 맞게 제작해 보세요.
            - button [ref=e559] [cursor=pointer]:
              - img [ref=e560]
          - generic [ref=e562]:
            - generic [ref=e563] [cursor=pointer]:
              - heading "어떤 스티커를 선택해야 하나요?" [level=3] [ref=e564]
              - paragraph [ref=e565]: 사용 목적에 따라 적합한 스티커가 달라집니다. 부착할 곳, 원하는 느낌, 내구성 등을 고려하여 용도에 맞는 제품을 선택해 주세요. 머스티커에서는 자유형 스티커, 키스컷 스티커, 시트 스티커, 롤 스티커 등 다양한 형태의 스티커를 제공합니다.
            - button [ref=e566] [cursor=pointer]:
              - img [ref=e567]
          - generic [ref=e569]:
            - generic [ref=e570] [cursor=pointer]:
              - heading "머스티커의 스티커는 방수 기능이 있나요?" [level=3] [ref=e571]
              - paragraph [ref=e572]: 네. 대부분의 스티커는 방수 기능과 뛰어난 내구성을 갖추고 있어 실내외에서 모두 사용할 수 있습니다. 다만, 아트지 롤 스티커는 실내 사용을 권장합니다.
            - button [ref=e573] [cursor=pointer]:
              - img [ref=e574]
          - generic [ref=e576]:
            - generic [ref=e577] [cursor=pointer]:
              - heading "원하는 사이즈와 모양으로 제작할 수 있나요?" [level=3] [ref=e578]
              - paragraph [ref=e579]: 네. 대부분의 스티커는 원하는 모양과 사이즈로 제작할 수 있습니다. 빠르게 주문할 수 있도록 다양한 규격 사이즈도 제공합니다.
            - button [ref=e580] [cursor=pointer]:
              - img [ref=e581]
          - generic [ref=e583]:
            - generic [ref=e584] [cursor=pointer]:
              - heading "스티커의 최소 주문 수량은 어떻게 되나요?" [level=3] [ref=e585]
              - paragraph [ref=e586]: 스티커는 디자인별 최소 10개부터 주문할 수 있습니다. 샘플 제작, 홍보용 스티커, 제품 라벨 등 필요한 수량만 부담 없이 제작할 수 있습니다.
            - button [ref=e587] [cursor=pointer]:
              - img [ref=e588]
        - generic [ref=e590]:
          - generic [ref=e591]:
            - heading "궁금한 점이 더 있으신가요?" [level=4] [ref=e592]
            - paragraph [ref=e593]: 원하시는 답변을 찾지 못하셨다면 언제든지 문의해 주세요.
          - button "문의하기" [ref=e594] [cursor=pointer]:
            - generic [ref=e595]: 문의하기
    - navigation "네이버 톡톡으로 문의하기" [ref=e596]:
      - link "카카오채널로 문의하기" [ref=e597] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e599]
      - link "네이버 톡톡 으로 문의하기" [ref=e600] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e602]
      - button "이메일로 문의하기" [ref=e603] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e605]
  - contentinfo [ref=e606]:
    - generic [ref=e609]:
      - generic [ref=e610]:
        - generic [ref=e611]:
          - generic [ref=e612]:
            - paragraph [ref=e613]: 제품
            - list [ref=e614]:
              - listitem [ref=e615]:
                - link "스티커" [ref=e616] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e617]:
                - link "롤스티커" [ref=e618] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e619]:
                - link "판스티커" [ref=e620] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e621]:
                - link "홀로그램 스티커" [ref=e622] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e623]:
                - link "글자 커팅 스티커" [ref=e624] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e625]:
            - paragraph [ref=e626]: 주문 안내
            - list [ref=e627]:
              - listitem [ref=e628]:
                - link "주문 방법" [ref=e629] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e630]:
                - link "파일 가이드" [ref=e631] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e632]:
                - link "배송 안내" [ref=e633] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e634]:
                - link "재인쇄ㆍ환불안내" [ref=e635] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e636]:
                - link "자주 묻는 질문" [ref=e637] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e638]:
            - paragraph [ref=e639]: 혜택·지원
            - list [ref=e640]:
              - listitem [ref=e641]:
                - link "학교·공공기관 주문" [ref=e642] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e643]:
                - link "대량주문·기업 견적" [ref=e644] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e645]:
                - link "제휴·파트너십 문의" [ref=e646] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e647]:
            - paragraph [ref=e648]: 회사
            - list [ref=e649]:
              - listitem [ref=e650]:
                - link "브랜드 소개" [ref=e651] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e652]:
                - link "공지사항" [ref=e653] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e654]:
                - link "인재채용" [ref=e655] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e656]:
                - button "고객리뷰" [ref=e657] [cursor=pointer]
        - generic [ref=e658]:
          - generic [ref=e659]:
            - img "musticker logo" [ref=e660]
            - generic [ref=e661]: / 머스티커
          - generic [ref=e662]:
            - paragraph [ref=e663]: 고객센터
            - link "1899-5529" [ref=e664] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e665]:
              - paragraph [ref=e666]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e667]:
                - generic [ref=e668]: 구매 문의
                - link "sales@musticker.com" [ref=e669] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e670]:
            - link "Instagram" [ref=e671] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e673] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e675] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e677]:
        - separator [ref=e678]
        - generic [ref=e679]:
          - generic [ref=e681]:
            - paragraph [ref=e682]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e683]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e684]:
              - link "이용약관" [ref=e685] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e686] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e687] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e688] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e689]: © 2026 GLOPHICS Corp. All rights reserved.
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