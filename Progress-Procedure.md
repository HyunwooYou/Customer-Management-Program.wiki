

## Enter the Departure Floor, Arrival Floor 

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDhfNTAg/MDAxNTAyMTYzNzA1MDgy.NCddlRuhZAHyFX-rSFljZT_843E0_-QDXyxXej3Yrb0g.4RzRWwReS7oBZOtl-U6piVOi6T3tijmSTBH9nOEyPY4g.JPEG.gusdn1460/K-001.jpg?type=w740)
Coast(퇴근) 모드인 상태에서의 출발 층, 도착 층 입력 상황입니다. 출발 층은 1, 도착 층은 6입니다. Enter 버튼을 클릭함과 동시에
5개의 엘리베이터(물방울) 중에서 어떤 엘리베이터가 움직일지 서버에서 판단하게 됩니다. 
<br><br><br>

## Elevator Movement 

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDhfODcg/MDAxNTAyMTYzNzA1MzA1.3Yq9kLaegpNVR6uisL0e02Sr6aolgAk0KOtZAiguVpQg.iqD_mfe0fkv5TzdsP1ZmxWLYxYQI9VmwZS4D_3FRdFcg.JPEG.gusdn1460/K-002.jpg?type=w740)
출발 층, 도착 층을 고려하여 Normal Type 엘리베이터가 1층을 향합니다. 두개의 Normal 엘리베이터가 움직이는데, 두번째 Normal 엘리베이터는 첫번째 엘리베이터가 더 일찍 도착하는 것을 파악하여, 아래층으로 이동 중에 멈추게 됩니다. 첫번째 Normal 엘리베이터는 승객을 태우게 됩니다. 이때 우측 하단에 있는 Wait list에서 대기하던 승객이 리스트에서 제거됩니다. 
<br><br><br>

## Move to the Arrival Floor 

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDhfOTEg/MDAxNTAyMTYzNzA1NDQy.w-i4APEECendLbZ3g1qQHSXB4HuHHOlVMQjCFT5Zrq8g.Zk7crGl3z9DxgXujQKFiHKqPmnFWTVAq3DxHtZD8rYog.JPEG.gusdn1460/K-003.jpg?type=w740)
1층부터 6층까지 엘리베이터가 움직입니다. 이때 다른 요청이 발생되면, 대기하고 있던 엘리베이터가 사용자가 있는 출발 층으로 이동합니다. 
<br><br><br>

## Move to the Elevator Default Position 

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDhfMTc0/MDAxNTAyMTYzNzA1NTg1.i8L_5CPByvoZZVJFtogLSfWBFLaL-NB6nHvqMoECAtog.4wwxBa4y75cjNoUa2qPjIi9a_pBtzUdJAmvIrSPJ0QQg.JPEG.gusdn1460/K-004.jpg?type=w740)
현재 모드는 Coast(퇴근)임으로 6층에 승객을 내린 뒤에 5층으로 엘리베이터가 이동합니다. Coast 모드에서는 Normal 엘리베이터가 승객을 내린 뒤에 5층으로 움직입니다. Seabed(출근) 모드에서는 Normal 엘리베이터의 Default 위치가 1층으로 변경됩니다. 
<br><br><br>
