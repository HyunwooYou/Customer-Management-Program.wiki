# Introduction
### Design Concept 
1. 엘레베이터 -> 물방울 
2. 사용자 -> Waiting List를 통한 대기 인원 확인
3. 배경 -> 바다를 배경으로한 이미지(시간을 두고 이미지 변경) 

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDVfMTE3/MDAxNTAxOTA4Nzg4NDUz.tioW1LcmszS1Qjp3HQEQRB4E8Gfs5LUYObmYQoHzg34g.J3twQK7-BCTlk1pdnplRx4akoCrWERHyfSNxLGe0rwwg.JPEG.gusdn1460/K-001.jpg?type=w740)

### Why is This Elevator Efficient?
1. 사용자 측면 
    - 출근, 퇴근 상황에 따른 별개의 엘레베이터 Default 위치 설정 
    - 출발, 도착 층에 따라 단시간에 도착하는 일반, 홀수, 짝수, 고층 엘레베이터 선택 
2. 개발적 측면 
    - Java 8을 적용한 직관적 프로그래밍 
    - Stream을 이용한 자유로운 Type 변환 
    - Single Thread로 동작 
    - Class 세분화 
    - Model, View, Control 분할 개발 

### FUNCTIONS
1. 상황에 따른 세가지 모드 
    - Normal : 일반적인 상황  
    - Seabed : 출근 상황 
    - Coast : 퇴근 상황 
2. 엘레베이터 상태 확인
    - 현재 위치 
    - 인원 수  
    - 이동 방향 
3. 사용자 Waiting List 확인 
4. 랜덤하게 출발, 도착 층 설정 
5. 사용자 임의로 출발, 도착 층 설정 




