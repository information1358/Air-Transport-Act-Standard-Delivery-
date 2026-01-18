# Air-Transport-Act-Standard-Delivery-

공중교통 표준 v1
본 표준은 저고도 공중에서 반복적으로 운행되는 물류 이동을 위한 최소 운용 기준을 정의한다.
본 표준은 비행체의 성능, 안전을 보증하지 않으며,
운영 주체 간 책임 분리와 사고 분석을 가능하게 하는 기준 제공을 목적으로 한다.

1. 적용 범위

본 표준은 다음 조건을 만족하는 경우에만 적용된다.

사람 탑승 ❌

물품 운송 ⭕

도심·단지·캠퍼스·산업단지 내부

반복 운행 또는 호출 기반 운행

2. 고도 레이어 정의 (Altitude Layer)
레이어	고도 범위	용도
L1	5–10m	단지 내부 저속 순환
L2	10–20m	창고–단지 연결
L3	20–30m	외곽 연결 (선택)

레이어 선택은 운영 주체의 책임

본 표준은 레이어 수와 경계만 정의한다

3. 운행 유형 정의 (Operation Mode)

본 표준은 아래 운행 유형만을 인정한다.

3.1 순환형 (Loop)

사전 정의된 경로 반복

시간표 기반

3.2 왕복형 (Point-to-Point)

고정 거점 간 이동

경로 사전 승인 필요

3.3 호출형 (On-Demand)

호출 시스템에 의해 배정

실시간 경로 계산 가능

❌ 자유 비행
❌ 임의 경로 변경

4. 시간대 구분 (Time Window)
시간대	기준	비고
새벽	04:00–07:00	초저소음 권장
주간	07:00–22:00	기본 운행
야간	22:00–04:00	제한 운행

시간대별 운행 여부는 지역 운영 정책에 따름

본 표준은 구분 기준만 제공

5. 운행 중단 조건 (Abort Condition)

운영 중 아래 조건 중 하나라도 발생 시 즉시 운행 중단 또는 복귀해야 한다.

풍속 기준 초과

시야 확보 실패

통신 끊김

비행체 상태 이상 로그 발생

바구니 상태 이상

중단 여부 판단과 책임은 운영 주체에 있다

6. 로그 필수 항목 (Mandatory Log)

모든 운행은 아래 로그를 반드시 기록해야 한다.

운행 시작·종료 시각

위치 좌표

고도 레이어

운행 유형

중단 여부 및 사유

상태 코드

본 표준은 로그 형식과 해석을 규정하지 않는다.

7. 책임 분리 원칙 (Responsibility Separation)

본 표준에 따른 책임 원칙은 다음과 같다.

비행체 하드웨어 → 제조·운영 주체 책임

운행 결정 → 운영 주체 책임

물품 및 적재 → 물류 주체 책임

본 표준 제공자 → 책임 없음

본 표준은 판단 기준을 제공할 뿐, 판단을 대신하지 않는다.

8. 표준의 확장 (Versioning)

본 표준은 사고·운영 사례 분석을 통해 개정될 수 있다

개정은 기존 조항을 대체하지 않고 추가 방식으로 진행한다

사고는 표준의 실패가 아니라
표준을 강화하는 입력값이다

9. 명시적 비보증 조항 (Disclaimer)

본 표준은 다음을 보증하지 않는다.

사고 미발생

비행체 안전성

물품 손상 방지

법적 승인 자동 획득

본 표준의 채택 및 운영에 따른 책임은 전적으로 적용 주체에 있다.


License Notice

This repository is provided under a **Standard Use License**.

- Reading, review, and discussion are permitted.
- Adoption for operational or commercial use requires a separate agreement.
- This standard does not imply any operational responsibility or safety guarantee
  by the standard provider.
