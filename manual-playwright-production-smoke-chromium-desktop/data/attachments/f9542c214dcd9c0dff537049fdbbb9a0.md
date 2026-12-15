# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: storefront/navigation/storefront-smoke.spec.ts >> Storefront smoke >> MS-NAV-002 header navigation opens each category product menu
- Location: tests/e2e/storefront/navigation/storefront-smoke.spec.ts:22:3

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
    - generic [ref=e36]:
      - generic [ref=e41]:
        - generic [ref=e44]:
          - generic [ref=e45]:
            - generic [ref=e46]:
              - heading "자유형 롤 스티커" [level=1] [ref=e47]
              - generic [ref=e48]:
                - generic [ref=e49]:
                  - img "4.9 out of 5" [ref=e50]:
                    - img [ref=e51]
                    - img [ref=e53]
                    - img [ref=e55]
                    - img [ref=e57]
                    - img [ref=e59]
                  - generic [ref=e61]: "4.9"
                - link "리뷰 372개" [ref=e63] [cursor=pointer]:
                  - /url: "#reviews"
                  - generic [ref=e64]: 리뷰 372개
            - paragraph [ref=e65]: 정밀 재단으로 빠른 부착과 편리한 사용이 가능한 롤 스티커
          - img "자유형 롤 스티커 preview poster" [ref=e68]
          - generic [ref=e70]:
            - button "소형 30x30 A6 105x148 작고 귀여운 크기로 휴대폰 케이스나 헬멧에 딱!" [ref=e71] [cursor=pointer]:
              - heading "소형 30x30" [level=4] [ref=e72]
              - img "A6 105x148" [ref=e73]
              - paragraph [ref=e74]: 작고 귀여운 크기로 휴대폰 케이스나 헬멧에 딱!
            - button "중형 70x70 A5 148x210 텀블러·노트북에 잘 어울려요. 가장 인기 있는 사이즈예요." [ref=e75] [cursor=pointer]:
              - heading "중형 70x70" [level=4] [ref=e76]
              - img "A5 148x210" [ref=e77]
              - paragraph [ref=e78]: 텀블러·노트북에 잘 어울려요. 가장 인기 있는 사이즈예요.
            - button "대형 100x100 A4 210x297 보드나 캐리어에 붙이면 눈에 잘 띄는 크기예요." [ref=e79] [cursor=pointer]:
              - heading "대형 100x100" [level=4] [ref=e80]
              - img "A4 210x297" [ref=e81]
              - paragraph [ref=e82]: 보드나 캐리어에 붙이면 눈에 잘 띄는 크기예요.
            - button "초대형 130x130 72x170 차·아이스박스·공구함에도 딱 맞는 넉넉한 크기예요." [ref=e83] [cursor=pointer]:
              - heading "초대형 130x130" [level=4] [ref=e84]
              - img "72x170" [ref=e85]
              - paragraph [ref=e86]: 차·아이스박스·공구함에도 딱 맞는 넉넉한 크기예요.
        - complementary [ref=e89]:
          - generic [ref=e90]:
            - generic [ref=e91]:
              - heading "사이즈를 선택하세요" [level=3] [ref=e92]
              - generic [ref=e93]: (단위:mm)
            - generic [ref=e94]:
              - button "소형 30x30" [ref=e95] [cursor=pointer]:
                - generic [ref=e96]: 소형
                - generic [ref=e97]: 30x30
              - button "중형 70x70" [ref=e98] [cursor=pointer]:
                - generic [ref=e99]: 중형
                - generic [ref=e100]: 70x70
              - button "대형 100x100" [ref=e101] [cursor=pointer]:
                - generic [ref=e102]: 대형
                - generic [ref=e103]: 100x100
              - button "초대형 130x130" [ref=e104] [cursor=pointer]:
                - generic [ref=e105]: 초대형
                - generic [ref=e106]: 130x130
              - button "원하는 크기 입력 15-190 × 15-300mm" [ref=e107] [cursor=pointer]:
                - generic [ref=e108]:
                  - img [ref=e109]
                  - paragraph [ref=e111]: 원하는 크기 입력
                - generic [ref=e112]: 15-190 × 15-300mm
          - generic [ref=e113]:
            - generic [ref=e114]:
              - heading "수량을 선택하세요" [level=3] [ref=e115]
              - button "Open quantity information" [ref=e118] [cursor=pointer]:
                - img [ref=e119]
            - 'button "원하는 수량 입력 주문 가능 수량: 10-100,000개" [ref=e122] [cursor=pointer]':
              - generic [ref=e123]:
                - img [ref=e124]
                - paragraph [ref=e126]: 원하는 수량 입력
              - generic [ref=e127]: "주문 가능 수량: 10-100,000개"
          - button "다음 단계" [disabled] [ref=e129]:
            - generic [ref=e130]: 다음 단계
          - list [ref=e132]:
            - listitem [ref=e133]: 5만원 이상 무료배송
            - listitem [ref=e134]: 12시 이전 시안 확정 시 당일배송
            - listitem [ref=e135]: "발송 예정일: 12.16 (수) · CJ 대한통운"
            - listitem [ref=e136]: 시안 승인 후 평균 1~3일 내 배송됩니다. (주말·공휴일 제외)
      - generic [ref=e138]:
        - article [ref=e139]:
          - img "오늘제작, 내일발송" [ref=e140]
          - heading "오늘제작, 내일발송" [level=4] [ref=e141]
          - paragraph [ref=e142]: 디자인 승인 즉시 제작이 시작됩니다 평균 1~2일 안에 당신의 손에 도착하죠
        - article [ref=e143]:
          - img "빠른 시안 피드백" [ref=e144]
          - heading "빠른 시안 피드백" [level=4] [ref=e145]
          - paragraph [ref=e146]: 결제 후 곧바로 시안을 받아보세요 마음이 ‘예스’ 할 때까지 수정 가능합니다
        - article [ref=e147]:
          - img "간편한 라벨 부착" [ref=e148]
          - heading "간편한 라벨 부착" [level=4] [ref=e149]
          - paragraph [ref=e150]: 롤에서 쉽게 떼어낼 수 있어 필요한 곳에 빠르고 편리하게 부착할 수 있습니다.
      - generic [ref=e152]:
        - article [ref=e153]:
          - generic [ref=e156]:
            - heading "색감은 생생하게, 내구성은 완벽하게" [level=2] [ref=e157]
            - paragraph [ref=e158]: 고품질 인쇄와 두꺼운 소재로 구현한 화려하고 선명한 색감. 비, 햇빛, 고온에도 쉽게 흐려지지 않는 뛰어난 내구성. 붙이는 순간부터 오래도록 변하지 않는 품질을 느껴보세요.
        - article [ref=e159]:
          - generic [ref=e162]:
            - heading "쉽게 붙이고, 깔끔하게 제거" [level=2] [ref=e163]
            - paragraph [ref=e164]: 매끄럽게 부착되고, 흔적 없이 깔끔하게 떨어집니다. 접착은 강력하지만, 표면은 안전하게 보호합니다. 필요할 땐 단번에 제거되고, 남는 건 깔끔함뿐입니다.
        - article [ref=e165]:
          - generic [ref=e168]:
            - heading "디자인에 맞게 정확하게 컷팅" [level=2] [ref=e169]
            - paragraph [ref=e170]: 로고, 일러스트, 사진을 업로드하면 컷팅선에 맞춰 정밀하게 스티커로 제작됩니다. 복잡한 패턴도 머스티커의 고유한 절단 기술로 완벽하게 표현됩니다.
      - generic [ref=e173]:
        - generic [ref=e174]:
          - generic [ref=e175]:
            - heading "사진만 올리면, 스티커 완성" [level=2] [ref=e176]
            - paragraph [ref=e177]: 사진을 올리면 스티커 모양을 바로 확인할 수 있어요. 크기와 커팅라인도 원하는 대로 조절하고, 완성된 모습 그대로 주문하세요.
          - button "주문 방법 보기" [ref=e178] [cursor=pointer]:
            - generic [ref=e179]: 주문 방법 보기
            - img [ref=e180]
        - img "가을 공원 잔디밭에서 하얀 강아지와 함께 뛰어오는 아이를 스마트폰으로 촬영하는 여성" [ref=e183]
      - generic [ref=e185]:
        - generic [ref=e186]:
          - generic [ref=e187]:
            - generic [ref=e188]: 좋아요 😀
            - img "4.9 out of 5" [ref=e189]:
              - img [ref=e190]
              - img [ref=e192]
              - img [ref=e194]
              - img [ref=e196]
              - img [ref=e198]
            - generic [ref=e200]: "4.9"
          - heading "372개 사진 후기가 보장해요" [level=2] [ref=e201]
          - paragraph [ref=e202]: 직접 사용한 고객들의 생생한 리뷰를 확인해보세요. 리얼 사용 이미지와 함께 실제 만족도를 보여드립니다.
          - generic [ref=e203]:
            - button "이전 리뷰" [disabled] [ref=e204] [cursor=pointer]:
              - img [ref=e205]
              - generic [ref=e207]: 이전 리뷰
            - button "다음 리뷰" [ref=e208] [cursor=pointer]:
              - img [ref=e209]
              - generic [ref=e211]: 다음 리뷰
        - generic [ref=e213]:
          - article [ref=e215] [cursor=pointer]:
            - generic [ref=e216]:
              - img "김효****" [ref=e218]
              - paragraph [ref=e220]: 배송도 엄청 빠르고 안전하게 배송되어서 넘 좋아요! 이번에 처음 주문했었는데 만족합니다.
            - generic [ref=e221]:
              - generic [ref=e222]:
                - generic [ref=e223]: 김
                - generic [ref=e224]:
                  - strong [ref=e225]: 김효****
                  - generic [ref=e226]: 2026-12-14
              - generic [ref=e227]:
                - img [ref=e228]
                - img [ref=e230]
                - img [ref=e232]
                - img [ref=e234]
                - img [ref=e236]
          - article [ref=e239] [cursor=pointer]:
            - generic [ref=e240]:
              - generic [ref=e241]:
                - img "윤지****" [ref=e242]
                - img "AI-generated image" [ref=e243]
              - paragraph [ref=e245]: 주문 간편하고 발송 빠르고 퀄리티 좋아요 또 스티커 필요할 거 같은데 그때 다시 주문하러 올게요
            - generic [ref=e246]:
              - generic [ref=e247]:
                - generic [ref=e248]: 윤
                - generic [ref=e249]:
                  - strong [ref=e250]: 윤지****
                  - generic [ref=e251]: 2026-12-14
              - generic [ref=e252]:
                - img [ref=e253]
                - img [ref=e255]
                - img [ref=e257]
                - img [ref=e259]
                - img [ref=e261]
          - article [ref=e264] [cursor=pointer]:
            - generic [ref=e265]:
              - generic [ref=e266]:
                - img "정정****" [ref=e267]
                - img "AI-generated image" [ref=e268]
              - paragraph [ref=e270]: 오토바이 타면서 뭔가 남기고 싶어서 스티커 주문했습니다. 너무 만족스럽고 이쁘게 잘 나와서 좋습니다.
            - generic [ref=e271]:
              - generic [ref=e272]:
                - generic [ref=e273]: 정
                - generic [ref=e274]:
                  - strong [ref=e275]: 정정****
                  - generic [ref=e276]: 2026-12-12
              - generic [ref=e277]:
                - img [ref=e278]
                - img [ref=e280]
                - img [ref=e282]
                - img [ref=e284]
                - img [ref=e286]
          - article [ref=e289] [cursor=pointer]:
            - generic [ref=e290]:
              - img "조옥****" [ref=e292]
              - paragraph [ref=e294]: 주문하기 쉬웠고 적은 갯수도 주문할 수 있어서 만족스러워요.
            - generic [ref=e295]:
              - generic [ref=e296]:
                - generic [ref=e297]: 조
                - generic [ref=e298]:
                  - strong [ref=e299]: 조옥****
                  - generic [ref=e300]: 2026-12-12
              - generic [ref=e301]:
                - img [ref=e302]
                - img [ref=e304]
                - img [ref=e306]
                - img [ref=e308]
                - img [ref=e310]
          - article [ref=e313] [cursor=pointer]:
            - generic [ref=e314]:
              - img "다경" [ref=e316]
              - paragraph [ref=e318]: 아이가 그린 그림으로 스티커를 만들어봤는데요, 생각보다 퀄리티가 너무 좋아서 대만족이에요. 아이도 엄청 뿌듯해하구요^^ 그림 아웃라인을 따라 배경을 삭제하는 편집 기능을 이용했는데, 좋으면서도, 그림에 따라 색상이 함께 빠져버려서 아쉽기도 했어요.
            - generic [ref=e319]:
              - generic [ref=e320]:
                - generic [ref=e321]: 다
                - generic [ref=e322]:
                  - strong [ref=e323]: 다경
                  - generic [ref=e324]: 2026-12-11
              - generic [ref=e325]:
                - img [ref=e326]
                - img [ref=e328]
                - img [ref=e330]
                - img [ref=e332]
          - article [ref=e335] [cursor=pointer]:
            - generic [ref=e336]:
              - generic [ref=e337]:
                - img "소운" [ref=e338]
                - img "AI-generated image" [ref=e339]
              - paragraph [ref=e341]: 두개요청해서 같이왔어요 좋은품질 빠른배손 감사합니다~!
            - generic [ref=e342]:
              - generic [ref=e343]:
                - generic [ref=e344]: 소
                - generic [ref=e345]:
                  - strong [ref=e346]: 소운
                  - generic [ref=e347]: 2026-12-11
              - generic [ref=e348]:
                - img [ref=e349]
                - img [ref=e351]
                - img [ref=e353]
                - img [ref=e355]
                - img [ref=e357]
          - article [ref=e360] [cursor=pointer]:
            - generic [ref=e361]:
              - generic [ref=e362]:
                - img "소운" [ref=e363]
                - img "AI-generated image" [ref=e364]
              - paragraph [ref=e366]: 너무이쁘게 잘나왔어요 요청드렸던 개수보다 더 와가지구 사내분들에게 나눠드리기 편했습니다~! 좋은품질 빠른배송 감사합니다!
            - generic [ref=e367]:
              - generic [ref=e368]:
                - generic [ref=e369]: 소
                - generic [ref=e370]:
                  - strong [ref=e371]: 소운
                  - generic [ref=e372]: 2026-12-11
              - generic [ref=e373]:
                - img [ref=e374]
                - img [ref=e376]
                - img [ref=e378]
                - img [ref=e380]
                - img [ref=e382]
          - article [ref=e385] [cursor=pointer]:
            - generic [ref=e386]:
              - generic [ref=e387]:
                - img "이수****" [ref=e388]
                - img "AI-generated image" [ref=e389]
              - paragraph [ref=e391]: 주문 과정도 간편하고 배송도 정말 빨라서 마음에 쏙 들었어요. 걱정했던 인쇄 품질도 화면에서 본 시안과 똑같이 아주 선명하게 잘 나와서 가격 대비 정말 만족스러워요. 다음에도 스티커 필요할 때 꼭 다시 찾게 될 것 같아요.
            - generic [ref=e392]:
              - generic [ref=e393]:
                - generic [ref=e394]: 이
                - generic [ref=e395]:
                  - strong [ref=e396]: 이수****
                  - generic [ref=e397]: 2026-12-11
              - generic [ref=e398]:
                - img [ref=e399]
                - img [ref=e401]
                - img [ref=e403]
                - img [ref=e405]
                - img [ref=e407]
          - article [ref=e410] [cursor=pointer]:
            - generic [ref=e411]:
              - img "박가****" [ref=e413]
              - paragraph [ref=e415]: 주문 과정도 엄청 매끄러웠고 배송도 굉장히 빠르고 스티커 퀄리티도 정말 좋아요! 기대이상입니다:) 머스티커 잘될 이유밖에 없네요!
            - generic [ref=e416]:
              - generic [ref=e417]:
                - generic [ref=e418]: 박
                - generic [ref=e419]:
                  - strong [ref=e420]: 박가****
                  - generic [ref=e421]: 2026-12-10
              - generic [ref=e422]:
                - img [ref=e423]
                - img [ref=e425]
                - img [ref=e427]
                - img [ref=e429]
                - img [ref=e431]
          - article [ref=e434] [cursor=pointer]:
            - generic [ref=e435]:
              - generic [ref=e436]:
                - img "신우****" [ref=e437]
                - img "AI-generated image" [ref=e438]
              - paragraph [ref=e440]: 색상이 반투명이네요? 불투명 색상 구현은 안되나요?
            - generic [ref=e441]:
              - generic [ref=e442]:
                - generic [ref=e443]: 신
                - generic [ref=e444]:
                  - strong [ref=e445]: 신우****
                  - generic [ref=e446]: 2026-12-09
              - img [ref=e448]
          - article [ref=e451] [cursor=pointer]:
            - generic [ref=e452]:
              - generic [ref=e453]:
                - img "김동****" [ref=e454]
                - img "AI-generated image" [ref=e455]
              - paragraph [ref=e457]: 너무 만족스럽게 사용했습니다. 다소 촉박한 일정으로 제작하게 되었는데 예정대로 배송도 잘 받았고 스티커도 예쁘게 잘 인쇄되었어요!
            - generic [ref=e458]:
              - generic [ref=e459]:
                - generic [ref=e460]: 김
                - generic [ref=e461]:
                  - strong [ref=e462]: 김동****
                  - generic [ref=e463]: 2026-12-07
              - generic [ref=e464]:
                - img [ref=e465]
                - img [ref=e467]
                - img [ref=e469]
                - img [ref=e471]
                - img [ref=e473]
          - article [ref=e476] [cursor=pointer]:
            - generic [ref=e477]:
              - img "안휘****" [ref=e479]
              - paragraph [ref=e481]: 웹사이트에서 원하던 대로 주문하는 방법이 복잡하지 않아 편했고 빠르게 받아볼 수 있었습니다. 모니터로 보던 시안 그대로 색감이 또렷하게 잘 나왔고 소재 자체가 잘 찢어지지 않는 소재라 아주 튼튼합니다. 가격이 상당히 싸서 크게 기대 하지 않고 소량만 주문 했는데 더 주문해도 됐었을 거 같아요. 가격도 착하고 퀄리티도 너무 좋습니다.
            - generic [ref=e482]:
              - generic [ref=e483]:
                - generic [ref=e484]: 안
                - generic [ref=e485]:
                  - strong [ref=e486]: 안휘****
                  - generic [ref=e487]: 2026-12-06
              - generic [ref=e488]:
                - img [ref=e489]
                - img [ref=e491]
                - img [ref=e493]
                - img [ref=e495]
                - img [ref=e497]
          - article [ref=e500] [cursor=pointer]:
            - generic [ref=e501]:
              - img "Se****" [ref=e503]
              - paragraph [ref=e505]: 결과물도 배송도 정말 감사합니다 친절한 상담덕분에 잘나온것같습니다
            - generic [ref=e506]:
              - generic [ref=e507]:
                - generic [ref=e508]: S
                - generic [ref=e509]:
                  - strong [ref=e510]: Se****
                  - generic [ref=e511]: 2026-12-05
              - generic [ref=e512]:
                - img [ref=e513]
                - img [ref=e515]
                - img [ref=e517]
                - img [ref=e519]
                - img [ref=e521]
          - article [ref=e524] [cursor=pointer]:
            - generic [ref=e525]:
              - img "박정****" [ref=e527]
              - paragraph [ref=e529]: 잘 받았습니다 너무 감사합니다~
            - generic [ref=e530]:
              - generic [ref=e531]:
                - img "박정**** avatar" [ref=e532]
                - generic [ref=e533]:
                  - strong [ref=e534]: 박정****
                  - generic [ref=e535]: 2026-12-05
              - generic [ref=e536]:
                - img [ref=e537]
                - img [ref=e539]
                - img [ref=e541]
                - img [ref=e543]
                - img [ref=e545]
          - article [ref=e548] [cursor=pointer]:
            - generic [ref=e549]:
              - generic [ref=e550]:
                - img "강선****" [ref=e551]
                - img "AI-generated image" [ref=e552]
              - paragraph [ref=e554]: 파일 규격 검토도 해주시고 직접 칼선도 넣어주셔서 처음 해보는데도 만족스러운 결과물을 받았어요. 제가 견적 여러군데 해봤는데 가격도 제일 합리적이었습니다. 강력 추천합니다.
            - generic [ref=e555]:
              - generic [ref=e556]:
                - generic [ref=e557]: 강
                - generic [ref=e558]:
                  - strong [ref=e559]: 강선****
                  - generic [ref=e560]: 2026-12-05
              - generic [ref=e561]:
                - img [ref=e562]
                - img [ref=e564]
                - img [ref=e566]
                - img [ref=e568]
                - img [ref=e570]
          - article [ref=e573] [cursor=pointer]:
            - generic [ref=e574]:
              - img "서승****" [ref=e576]
              - paragraph [ref=e578]: 일주일도 안되는 기간에 스티커 주문제작 해주는 데가 잘 없어서 좀 난감했는데 여기는 되게 빠른것 같아서 주문했어요. 실제로 엄청 빨리왔습니다 정말 감사합니다~ 시안 확정도 직접 빠르게 할 수 있어서 정말 편했어요!!
            - generic [ref=e579]:
              - generic [ref=e580]:
                - generic [ref=e581]: 서
                - generic [ref=e582]:
                  - strong [ref=e583]: 서승****
                  - generic [ref=e584]: 2026-12-04
              - generic [ref=e585]:
                - img [ref=e586]
                - img [ref=e588]
                - img [ref=e590]
                - img [ref=e592]
                - img [ref=e594]
      - generic [ref=e597]:
        - generic [ref=e598]:
          - img "text" [ref=e599]
          - generic [ref=e600]:
            - heading "자유형 롤 스티커 FAQ" [level=2] [ref=e601]
            - paragraph [ref=e602]:
              - text: 멤버십, 주문, 디자인 파일 업로드, 인쇄, 결제, 반품·환불에 대한 자세한 내용은 자주 묻는
              - link "질문(FAQ) 페이지에서 확인해 주세요" [ref=e603] [cursor=pointer]:
                - /url: https://www.musticker.com/faq
              - text: .
        - generic [ref=e604]:
          - generic [ref=e605]:
            - generic [ref=e606] [cursor=pointer]:
              - heading "자유형 롤 스티커란 무엇인가요?" [level=3] [ref=e607]
              - paragraph [ref=e610]: 자유형 롤 스티커는 원하는 모양으로 커팅된 스티커를 롤 형태로 제작한 제품입니다. 자유로운 모양을 그대로 유지하면서도 보관과 작업이 편리해 대량 작업에 적합합니다.
            - button [ref=e611] [cursor=pointer]:
              - img [ref=e612]
          - generic [ref=e614]:
            - generic [ref=e615] [cursor=pointer]:
              - heading "언제 자유형 롤 스티커를 선택하면 좋나요?" [level=3] [ref=e616]
              - paragraph [ref=e617]: 제품, 포장, 판매 상품 등에 라벨을 자주 부착하거나 대량 작업이 필요한 경우 자유형 롤 스티커를 추천합니다. 롤 형태라 보관이 편리하고 반복적인 부착 작업도 빠르게 진행할 수 있습니다.
            - button [ref=e618] [cursor=pointer]:
              - img [ref=e619]
          - generic [ref=e621]:
            - generic [ref=e622] [cursor=pointer]:
              - heading "자유형 롤 스티커도 원하는 모양으로 제작할 수 있나요?" [level=3] [ref=e623]
              - paragraph [ref=e624]: 네. 디자인의 외곽선을 따라 원하는 모양으로 제작할 수 있습니다.
            - button [ref=e625] [cursor=pointer]:
              - img [ref=e626]
          - generic [ref=e628]:
            - generic [ref=e629] [cursor=pointer]:
              - heading "자유형 롤 스티커는 롤 디스펜서와 함께 사용할 수 있나요?" [level=3] [ref=e630]
              - paragraph [ref=e631]: 네. 자유형 롤 스티커는 대부분의 롤 디스펜서와 호환되어 포장 작업 시 더욱 빠르고 편리하게 사용할 수 있습니다.
            - button [ref=e632] [cursor=pointer]:
              - img [ref=e633]
          - generic [ref=e635]:
            - generic [ref=e636] [cursor=pointer]:
              - heading "자유형 롤 스티커는 한 장씩 떼어 사용할 수 있나요?" [level=3] [ref=e637]
              - paragraph [ref=e638]: 네. 각 스티커를 롤에서 한 장씩 쉽게 떼어 사용할 수 있어 포장 작업이나 라벨 부착 시 더욱 편리합니다.
            - button [ref=e639] [cursor=pointer]:
              - img [ref=e640]
        - generic [ref=e642]:
          - generic [ref=e643]:
            - heading "궁금한 점이 더 있으신가요?" [level=4] [ref=e644]
            - paragraph [ref=e645]: 원하시는 답변을 찾지 못하셨다면 언제든지 문의해 주세요.
          - button "문의하기" [ref=e646] [cursor=pointer]:
            - generic [ref=e647]: 문의하기
    - navigation "네이버 톡톡으로 문의하기" [ref=e648]:
      - link "카카오채널로 문의하기" [ref=e649] [cursor=pointer]:
        - /url: https://pf.kakao.com/_nJxnTX/chat
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 카카오채널로 문의하기
        - img [ref=e651]
      - link "네이버 톡톡 으로 문의하기" [ref=e652] [cursor=pointer]:
        - /url: https://talk.naver.com/ct/w2luxqo
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 네이버 톡톡 으로 문의하기
        - img [ref=e654]
      - button "이메일로 문의하기" [ref=e655] [cursor=pointer]:
        - generic:
          - generic:
            - generic:
              - img
            - paragraph: 이메일로 문의하기
        - img [ref=e657]
  - contentinfo [ref=e658]:
    - generic [ref=e661]:
      - generic [ref=e662]:
        - generic [ref=e663]:
          - generic [ref=e664]:
            - paragraph [ref=e665]: 제품
            - list [ref=e666]:
              - listitem [ref=e667]:
                - link "스티커" [ref=e668] [cursor=pointer]:
                  - /url: /kr/stickers
              - listitem [ref=e669]:
                - link "롤스티커" [ref=e670] [cursor=pointer]:
                  - /url: /kr/roll-stickers
              - listitem [ref=e671]:
                - link "판스티커" [ref=e672] [cursor=pointer]:
                  - /url: /kr/sheet-stickers
              - listitem [ref=e673]:
                - link "홀로그램 스티커" [ref=e674] [cursor=pointer]:
                  - /url: /kr/stickers/hologram-sticker
              - listitem [ref=e675]:
                - link "글자 커팅 스티커" [ref=e676] [cursor=pointer]:
                  - /url: /kr/stickers/vinyl-lettering
          - generic [ref=e677]:
            - paragraph [ref=e678]: 주문 안내
            - list [ref=e679]:
              - listitem [ref=e680]:
                - link "주문 방법" [ref=e681] [cursor=pointer]:
                  - /url: /kr/faq?topic=order
              - listitem [ref=e682]:
                - link "파일 가이드" [ref=e683] [cursor=pointer]:
                  - /url: /kr/faq?topic=artwork
              - listitem [ref=e684]:
                - link "배송 안내" [ref=e685] [cursor=pointer]:
                  - /url: /kr/faq?topic=order&question=shippingStart
              - listitem [ref=e686]:
                - link "재인쇄ㆍ환불안내" [ref=e687] [cursor=pointer]:
                  - /url: /kr/faq?topic=refund
              - listitem [ref=e688]:
                - link "자주 묻는 질문" [ref=e689] [cursor=pointer]:
                  - /url: /kr/faq
          - generic [ref=e690]:
            - paragraph [ref=e691]: 혜택·지원
            - list [ref=e692]:
              - listitem [ref=e693]:
                - link "학교·공공기관 주문" [ref=e694] [cursor=pointer]:
                  - /url: /kr/institutions
              - listitem [ref=e695]:
                - link "대량주문·기업 견적" [ref=e696] [cursor=pointer]:
                  - /url: /kr/business
              - listitem [ref=e697]:
                - link "제휴·파트너십 문의" [ref=e698] [cursor=pointer]:
                  - /url: /kr/partnership
          - generic [ref=e699]:
            - paragraph [ref=e700]: 회사
            - list [ref=e701]:
              - listitem [ref=e702]:
                - link "브랜드 소개" [ref=e703] [cursor=pointer]:
                  - /url: /kr/about
              - listitem [ref=e704]:
                - link "공지사항" [ref=e705] [cursor=pointer]:
                  - /url: /kr/announcements
              - listitem [ref=e706]:
                - link "인재채용" [ref=e707] [cursor=pointer]:
                  - /url: /kr/careers
              - listitem [ref=e708]:
                - button "고객리뷰" [ref=e709] [cursor=pointer]
        - generic [ref=e710]:
          - generic [ref=e711]:
            - img "musticker logo" [ref=e712]
            - generic [ref=e713]: / 머스티커
          - generic [ref=e714]:
            - paragraph [ref=e715]: 고객센터
            - link "1899-5529" [ref=e716] [cursor=pointer]:
              - /url: tel:1899-5529
            - generic [ref=e717]:
              - paragraph [ref=e718]: 평일 09:00 – 18:00 · 토·일·공휴일 휴무
              - paragraph [ref=e719]:
                - generic [ref=e720]: 구매 문의
                - link "sales@musticker.com" [ref=e721] [cursor=pointer]:
                  - /url: mailto:sales@musticker.com
          - generic [ref=e722]:
            - link "Instagram" [ref=e723] [cursor=pointer]:
              - /url: https://www.instagram.com/musticker_official/
            - link "Naver Blog" [ref=e725] [cursor=pointer]:
              - /url: https://blog.naver.com/musticker
            - link "KakaoTalk Channel" [ref=e727] [cursor=pointer]:
              - /url: https://pf.kakao.com/_nJxnTX/chat
      - generic [ref=e729]:
        - separator [ref=e730]
        - generic [ref=e731]:
          - generic [ref=e733]:
            - paragraph [ref=e734]: (주)글로픽스 · 대표 여일석 · 사업자번호 877-88-03313 · 통신판매업신고 2026-부산해운대-0792호
            - paragraph [ref=e735]: 부산광역시 해운대구 해운대해변로 203 오션타워 1014호 · 호스팅 Amazon Web Services
            - paragraph [ref=e736]:
              - link "이용약관" [ref=e737] [cursor=pointer]:
                - /url: /kr/terms-of-use
              - text: ·
              - link "개인정보처리방침" [ref=e738] [cursor=pointer]:
                - /url: /kr/privacy-policy
              - text: ·
              - button "사업자정보확인" [ref=e739] [cursor=pointer]
              - text: ·
              - link "오픈소스고지" [ref=e740] [cursor=pointer]:
                - /url: /kr/open-source-licenses
          - paragraph [ref=e741]: © 2026 GLOPHICS Corp. All rights reserved.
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