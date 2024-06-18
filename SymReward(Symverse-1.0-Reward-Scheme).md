
개요
====
Symverse 블록체인은 블록체인 운영의 경제적인 관점에서 사용자 중심의 보상 정책을
갖고 있다. 보상 받는 주체는 노드를 운영하는데 기여하는 생산자와 거래를 통해
블록체인에 기여하게 되는 소비자로 구분할 수 있다. Symverse 블록체인은 생산자와
소비자의 기여도에 따라 사용된 gas와 신규 발행 코인을 더하여 각 사용자에게
분배하는 메커니즘을 내장하고 있으며 이를 SymReward라 한다.

SymReward는 아래와 같은 기능을 갖는다.

-   일정 기간(1일) transaction으로부터 기여 데이터 수집
-   계정별, 노드 종류별로 gas 사용량, 거래 건수, 거래량, 지분 데이터 저장
-   Gas 사용량 통계에 따른 신규 코인 발행 및 발행량 조절
-   소모 gas 및 신규 코인 발행량을 기여도 평가에 따라 계정별로 분배
-   보상 내역을 state에 반영


기여도 평가 및 보상
=================

## 대상

기여도 평가 및 보상을 받는 대상은 아래와 같다.

-   Wallet: Transaction을 발행한 계정(transaction의 from 계정)
-   워크노드: Transaction을 wallet으로부터 받아 중계한 노드(transaction의 WorkNodes 계정)
-   보증노드: 블록을 합의한 노드(보증 블록에 기록된 보증노드들)
-   CA: Transaction을 발행한 계정의 SymID를 발급해 준 CA 계정
-   Oraclizer: Oraclizer 계정

## 기여도 항목

각 대상별로 기여도를 평가하는데 사용하는 항목은 블록에 기록된 transaction으로부터 산출하며, 항목은 아래와 같다.

-   Wallet 기여도: gas 사용량, 거래 건수, 지분(balance)
-   워크노드 기여도: 거래 건수, 지분(balance)
-   보증노드 기여도: 생성 블록수, 지분(deposit)
-   CA 기여도: 거래 건수, 지분(deposit)
-   Oraclizer 기여도: 지분(deposit)

## 보상 기준

SymReward에서 보상 기준은 사용자 계정 종류에 따라 다르게 적용되고, Oracle
파라미터를 적용하여 결정되며, 현재 최소 기준은 아래와 같다.

-   Wallet: 최소 1SYM 이상 보유, 1일 동안 3건 이상 거래
-   워크노드: 최소 1SYM 이상 보유
-   보증노드(A 그룹): 최소 1,000,000SYM 이상 예치금, 1일 중 보증노드로 활동
-   보증노드(B 그룹): 최소 100,000SYM 이상 예치금, 1일 중 보증노드로 활동
-   CA: 최소 100,000SYM 이상 예치금
-   Oraclizer: 최소 1,000,000SYM 이상 예치금
-   기타(Wallet random 보상): 최소 1SYM 이상 보유, 1일 동안 3건 미만 거래한
    계정들 중 10개 계정을 random하게 선택하여 약간의 보상을 줌.

기준값은 main-net genesis 기준으로 추후 Oracle 파라미터로 변경될 수 있다.

SymReward
=========

![reward1](https://github.com/symverse-lab/Document/wiki/document/image/reward1.png)

SymReward는 1일 동안 거래 내역을 수집하여 기여도 데이터를 저장하는 기여도
수집부, 보상 분배를 위해 사용되는 파라미터와 함수가 포함된 메커니즘, gas 사용량
통계에 따라 신규 코인을 발행하고 기여도를 평가하여 메커니즘에 따라 보상을
처리하는 보상 처리부로 구성된다.

## 기여도 수집

기여도 수집부는 transaction으로부터 계정 종류별로 기여도를 얻어내고, 누적
기여도를 계산하여 SymID와 함께 저장한다. 각 계정 종류별로 저장하는 기여도
데이터는 아래와 같다.

-   Wallet 기여도: SymID, gas 사용량, 거래 건수, 지분(balance)
-   워크노드 기여도: SymID, 거래 건수, 지분(balance)
-   보증노드 기여도: SymID, 생성 블록수, 지분(deposit)
-   CA 기여도: SymID, 거래 건수, 지분(deposit)
-   Oraclizer 기여도: SymID, 지분(deposit)
-   Total 기여도
    -   각 종류별 기여도 중 지분을 제외한 항목의 누적 총량
    -   Total Gas Fee(gas x price): 1일간 누적 gas 사용량

## 메커니즘

메커니즘은 기여도 계산 및 보상을 위한 파라미터, 보상 내역 계산을 위한 분배
메커니즘, 그리고 신규 코인 발행량을 조절하는 Stabilizer로 구성된다.

파라미터는 블록체인 외부 데이터를 받아와서 Oracle 블록에 기록한 파라미터로써
신규 코인 발행 및 보상 분배시 적용되는 인자이다.

| **Parameter**            | **Description**                                                       | **Initial Value** | **Unit** | **Remark**                            |
|--------------------------|-----------------------------------------------------------------------|-------------------|----------|---------------------------------------|
| Ora_SYM_Price            | SYM Price from outside Oracle Service (Domain)                        | 0.1               | \$       |                                       |
| Ora_Cost_Node_A          | Reference A node cost per month                                       | 1000              | \$       |                                       |
| Ora_Cost_Node_B          | Reference B node cost per month                                       | 1000              | \$       |                                       |
| Ora_Cost_Node_CA         | Reference CA node cost per month                                      | 1000              | \$       |                                       |
| Ora_Cost_Node_Ora        | Reference Oraclizer node cost per month                               | 1000              | \$       |                                       |
| Ora_Num_Node_A           | Number of Reference A node                                            | 9                 | number   |                                       |
| Ora_Num_Node_B           | Number of Reference B node                                            | 16                | number   |                                       |
| Ora_Num_Node_CA          | Number of Reference CA node                                           | 2                 | number   |                                       |
| Ora_Num_Node_Ora         | Number of Reference Oraclizer node                                    | 1                 | number   |                                       |
| Qual_dApp_Gas            | Minimum collateral for gas discount                                   | 1000              | SYM      |                                       |
| Qual_A_Node              | Minimum collateral for Warrant A node                                 | 1000000           | SYM      |                                       |
| Qual_B_Node              | Minimum collateral for Warrant B node                                 | 100000            | SYM      |                                       |
| Qual_CA_Node             | Minimum collateral for CA node                                        | 100000            | SYM      |                                       |
| Qual_Oraclizer           | Minimum collateral for Oraclizer node                                 | 1000000           | SYM      |                                       |
| Qual_Reward_Gas          | Minimum account balance for reward                                    | 1                 | SYM      |                                       |
| Num_Reward_Gas           | Number of reward receivers who'd used gas one more per day = M        | 10                | number   |                                       |
| TotalSupply              | Total new coin creation amount of supply function                     | 100000000         | SYM      | 100 milion SYM                        |
| DegreeOfFreedom          | degree of freedom, the factor of supply function                      | 38                | \-       |                                       |
| MinLimitOfTxContribution | Minimum transaction count for calculating the contribution of account | 3                 | number   |                                       |
| MaxGasDiscountRate       | Maximum discount rate of gas in gas discount function                 | 0.7               | \-       |                                       |
| NormPrice                | Normalized SYM price for initial value                                | 0.5               | \-       | ratio of sym_price for base_sym_price |

분배 메커니즘은 기여도에 따른 보상 내역을 계산하는 함수들을 총칭하며, 생산자와
소비자 보상량 계산, 각 노드 종류별로 보상량 계산, 노드 종류별 보상을 기여도를
평가하여 각 계정별로 보상을 분배하는 함수 등이 포함된다. 이는 Symverse 백서에
포함된 보상 방식을 수식화 한 것이다.

Stabilizer는 통계 함수에 의해 계산된 신규 코인 발행량 결정하고 이전에 기록된 gas
총사용량을 바탕으로 발행량을 조절하여 블록체인의 통화 안정성을 유지하는 기능을
한다.

## 보상 처리

보상 처리는 분배 메커니즘을 이용하여 보상 내역을 계산하고, 그 결과를 각 계정별로
보상 pool에 저장하는 과정이다. 보상 pool에 저장된 보상 내역은 블록 생성 모듈에서
처리하여 최종적으로 블록체인의 state에 반영하게 된다.

보상 처리시 보상 pool에 내역을 저장할 때는 보상을 블록체인에 반영할 때 부하를
분산시키기 위해서 해당 계정의 보상을 반영할 블록 번호를 정해진 수식에 따라 미리
계산하여 함께 저장한다.

## SymReward 동작

![reward2](https://github.com/symverse-lab/Document/wiki/document/image/reward2.png)

※ Reward 반영 block 계산식

    RewardBlkNum = (group+1)\*GroupSize + offset + sub_idx

※ Factors

    - Group size(기여도 수집/ 보상 주기): 1 day
    - Sub-group size: TBD
    - Node type 별 보상 반영 offset: TBD

기여도를 평가하여 보상 계산은 1일마다 수행하고, 계산된 각 계정별 보상은 보상
pool에 넣을 때 보상을 반영할 블록을 계산하여 함께 저장한다. 이는 보상을 반영할
블록을 분산함으로써 보상을 state에 반영할 때 노드의 부하를 줄이기 위함이다.

보상을 적용할 블록을 계산하는 방법은 보상 계산 주기(그룹)를 여러 개의
서브그룹으로 나누고, 특정 계정이 1일중 최초 기여가 발생했을 때를 기준으로 반영할
블록을 계산하며, 계산식은 아래와 같다.

    보상 블록 번호 = (group+1)\*group_size + offset + sub_group_index

블록 생성 모듈에서는 보상 pool에서 현재 블록에 반영할 보상 내역이 있는지
조회하여 블록에 반영할 보상 내역이 있으면 계정별 보상 내역을 조회하여 블록체인의
state에 반영한다.
