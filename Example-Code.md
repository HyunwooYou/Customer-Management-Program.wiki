## Methods involved in elevator movement

### 1. The method used to move the elevator

	/**
	 * 탄 사람의 목적 층에 맞게 이동 int로 하면 층수만 표현
	 * 엘레베이터 이동 속도를 조정하는 method 
	 * >> this.floor += speed. 
	 */
	public float moving() {
  
	  	if (persons.size() > 0 && this.floor % 10 == 0) { // 각 층에 도착하면
			
			// 내리는 사람이 있는지 판단. 
			Boolean leavingPerson = persons.stream()
					.filter(p->p.getToFloor() == this.floor)
					.findFirst().isPresent();
			
			if(leavingPerson){
				leavePersons(); // 승객 내림	
			}									
			
			
			if (!persons.stream().anyMatch(p -> p.getPurpose() == this.state)) {
				// 지금 진행 중인 방향에 가는 사람이 아무도 없으면 다음 방향 설정함
				this.state = getDirection();
			}
		}

		// 가던 방향으로 계속 감
		if (State.UP == this.state) {
			if (this.floor >= ElevatorEngine.MAX_FLOOR) // 최대층 처리
				this.setState(State.STOP);
			else
				this.floor += speed;
		} else if (State.DOWN == this.state){
			if (this.floor <= ElevatorEngine.MIN_FLOOR) // 최소층 처리
				this.setState(State.STOP);
			else
				this.floor -= speed;
		}

		return this.floor;
  	}

***
### 2. Single-thread elevator engine

	private List<Elevator> elevators;	// 엘레베이터 집합 
	private List<Person> waitingPersons;	// 기다리고 있는 사람들  
	private ExecutorService executorService;

	/*
	 * 실제 기동 처리 메소드
	 * 서버상에서 엘레베이터의 속도를 조정할 수있다.  
	 */
	private void run() {
		executorService.submit(() -> {
			// 0.1초마다 갱신
			while (true) {
				EmptyElevatorStop();
				elevatorMovingAndAddPerson();
				callStateStopElevator();
			
				TimeUnit.MILLISECONDS.sleep(1000);
								
			}
		});
	}

