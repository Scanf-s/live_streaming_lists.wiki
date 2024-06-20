데이터 스크래핑을 할 때 Selenium과 Playwright 중 어떤 툴이 더 효율적일지 비교한 글입니다.

## Selenium + BeautifulSoup

먼저 셀레니움과 BeautifulSoup을 사용한 버전입니다. 병렬 프로그래밍을 하지 않고 동기적으로 진행됩니다. 아프리카tv에서 긁어오는게 끝이나면, 다음 url로 이동하는 방법이라. 효율이 떨어집니다.

![병렬아닌헤드리스+no헤드](https://github.com/Scanf-s/live_streaming_lists/assets/66784492/642738f3-425b-4529-a4d5-df671adcff56)

### MultiProcessing

파이썬 내부에서 제공하는 멀티프로세싱을 사용해서 개선해보겠습니다.

![병렬헤드리스](https://github.com/Scanf-s/live_streaming_lists/assets/66784492/40265367-1e50-4d96-834e-d31134fc6bc0)

실행하는 쪽에 크롤링 하는 함수를 인자로 할당하고, 해당 함수가 인자를 포함하고 있다면 뒤에 맞는 값들을 넣어줍니다. 지금 같은 경우에는, 모든 크롤링 내부에서 BeautifulSoup을 import 해오기 보다는 클래스 자체를 넘겨서 import는 하나의 파일에서만 하도록 구현하였습니다.

이 방법의 단점으로는, 셀레니움 동작방식이 탭을 사용하지는 않다보니, 브라우저 창이 3개가 띄워지고 각각 움직이는데 컴퓨터에 과부하가 좀 생기는 점 입니다. cpu 사용률이 80퍼가 넘어가기도 해서,, 좀 다른 프로그램 영향도 있겠지만 url 이 많아지면 많아질수록 문제가 될거라 생각합니다.

추가로, 코드 내부의 time.sleep() 부분을 적당히 줄여서 최종적인 결과값입니다.

![병렬헤드리스타임감소](https://github.com/Scanf-s/live_streaming_lists/assets/66784492/d941cfc6-b1e0-4f63-bbf8-25725a94488d)

#### 요약: 35s -> 22s -> 17.7s 데이터 순서는 아프리카, 유튜브, 치지직 순이였습니다.

## Only PlayWright

![스크린샷 2024-06-20 오후 11 05 30](https://github.com/Scanf-s/live_streaming_lists/assets/66784492/b1a06ca8-3cce-4d20-8881-2a2cc43774a2)

Playwright만 사용한 코드입니다. 병렬 프로그래밍은 하지 않았고, 단순하게 구현한 값입니다. **29.7s**

### PlayWright + BeautifulSoup

이번엔 PlayWright로 브라우저를 동작하고, HTML 분석은 BeautifulSoup으로 진행하였습니다.

![스크린샷 2024-06-21 오전 1 08 48](https://github.com/Scanf-s/live_streaming_lists/assets/66784492/ccc0d648-3c10-470e-a0a5-b7ef68a0e259)

병렬로 동작하게 하는 방식은 Selenium과 조금 다릅니다. Playwright에서는 크롬의 탭을 사용하여서 여러 url을 탭에 띄워 동작할 수 있습니다. 셀레니움보다 자원도 많이 쓰지않아 cpu 사용률이 그렇게 오르지는 않았습니다.

---

마지막으로, Only Playwright + 병렬 프로그래밍도 해서 테스트 해보았는데 사진찍는걸 까먹어서,, 못 올렸습니다. 하지만 결과는 Beautifulsoup을 같이 사용한거랑 거의 비슷하거나 혼합해서 사용한 방법보다 느렸고, 데이터를 많이 받는 경우(스크롤을 많이 내리는 경우)에는 혼합해서 사용하는 방식과 값이 차이가 점점 나는게 눈에 보여서 PlayWright 하나만 사용하는건 별로라고 생각하였습니다.

이번 비교를 통해서 셀레니움보다는 Playwright를 사용한 스크래핑이 더 효율적임을 알 수 있었고 해당 방식을 사용하지 싶습니다.

> 시간이된다면 그래프까지 만들어보겠습니다