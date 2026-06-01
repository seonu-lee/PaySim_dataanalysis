# PaySim 데이터 분석 노트북 요약

> 분석 대상: PaySim 금융 거래 시뮬레이션 데이터 (SQLite `paysim.db` / MySQL `paysim`)
> 작성일: 2026-06-01

---

## 목차

1. [EDA.ipynb](#1-edaipynb)
2. [EDA_시각화.ipynb](#2-eda_시각화ipynb)
3. [RFM.ipynb](#3-rfmipynb)
4. [AARRR.ipynb](#4-aarrripynb)
5. [Pathway.ipynb](#5-pathwayipynb)
6. [User segmentation.ipynb](#6-user-segmentationipynb)

---

## 1. EDA.ipynb

### 파일명 및 목적
SQL 기반 기초 탐색적 데이터 분석(EDA). CSV 파일을 SQLite DB로 변환한 뒤 `%%sql` 매직 커맨드로 데이터 구조·품질·핵심 수치를 체계적으로 파악.

### 주요 데이터셋
| 항목 | 내용 |
|------|------|
| 소스 | `PaySim.csv` → `paysim.db` (SQLite), 테이블명: `PaySim` |
| 행 수 | **114,957건** |
| 주요 컬럼 | `step`, `type`, `amount`, `nameOrig`, `nameDest`, `oldbalanceOrg`, `newbalanceOrig`, `oldbalanceDest`, `newbalanceDest`, `isFraud`, `isFlaggedFraud`, `signup_step`, `isActivation`, `isReferral` |
| 거래 유형 | CASH_IN, PAYMENT, TRANSFER, CASH_OUT, DEBIT (5종) |

### 핵심 분석 단계

**1단계 – DB 구축**
```python
df = pd.read_csv("../datasets/PaySim.csv")
engine = create_engine("sqlite:///paysim.db")
df.to_sql("PaySim", engine, if_exists="replace", index=False)
```

**2단계 – 기본 구조·품질 점검 (SQL)**
- 컬럼 스키마 확인(`PRAGMA table_info`), 결측치 집계(`SUM(CASE WHEN ... IS NULL)`), 중복 행 탐지(문자열 연결 키 방식)

**3단계 – Fraud 핵심 수치**
```sql
SELECT isFraud, COUNT(*) AS cnt,
       ROUND(COUNT(*) * 100.0 / (SELECT COUNT(*) FROM PaySim), 2) AS ratio
FROM PaySim GROUP BY isFraud;
```

**4단계 – 잔액 불일치 탐색 (이상치)**
```sql
-- 송신자 잔액 불일치
WHERE ABS((oldbalanceOrg - amount) - newbalanceOrig) > 0.01
-- 수신자 잔액 불일치
WHERE ABS((oldbalanceDest + amount) - newbalanceDest) > 0.01
```

**5단계 – 고위험 패턴 탐색**
- 잔액 0인데 대규모 거래(`oldbalanceOrg = 0 AND amount > 10000`)
- 가입 직후 사기 발생(`isActivation = 1 AND isFraud = 1`)

### 주요 결과 및 결론
| 지표 | 수치 |
|------|------|
| 전체 거래 | 114,957건 |
| 사기(isFraud=1) | **171건 (0.15%)** |
| 시스템 감지(isFlaggedFraud=1) | **단 1건** |
| 결측치·중복 | 없음 |
| 평균 거래액 | 180,775 |
| 최대 거래액 | 36,973,902 |
| 추천 가입 비율 | 약 5% (5,778/114,957) |
| 추천 유저 사기 비율 | 0.14% (일반 0.15%와 유사) |
| 가입 직후 즉시 사기 패턴 | TRANSFER 거래에 집중 |

- 잔액 불일치가 다수 존재 → 사기 탐지 시 잔액 컬럼 사용 주의 (사기 거래는 취소 처리되어 잔액에 반영되지 않음)
- `isFlaggedFraud`는 실질적으로 무용: 시스템이 171건 중 **단 1건만** 선제 탐지

### 개선 아이디어
- 잔액 불일치 건수를 정량화하여 "데이터 신뢰도" 섹션으로 별도 정리
- 고위험 패턴 쿼리를 조합해 규칙 기반(Rule-Based) 사기 필터 프로토타입 구성 가능
- `signup_step` vs `step` 차이를 이용해 Activation 속도 분포 SQL에서 바로 시각화 가능

---

## 2. EDA_시각화.ipynb

### 파일명 및 목적
금융 도메인 특성에 맞춰 데이터를 재해석하고 다각도로 시각화. 거래 유형별 금액 패턴, 사기 패턴, 사용자 행동(RFM 기초), AARRR 퍼널, 자금 세탁 거점, 세그먼트별 사기율, 시간대별 밀도 등 **8개 시각화** 수행.

### 주요 데이터셋
| 항목 | 내용 |
|------|------|
| 소스 | `paysim.db` (SQLite), 테이블: `PaySim` |
| 핵심 컬럼 | `type`, `amount`, `isFraud`, `step`, `nameOrig`, `nameDest` |
| 특이사항 | 사기 탐지 분석에서 잔액 컬럼(oldbalance/newbalance) 사용 제외 |

### 핵심 분석 단계

| 순서 | 분석 내용 | 시각화 유형 |
|------|-----------|-------------|
| 1 | 거래 유형별 평균 금액 비교 | Bar Chart |
| 2 | 사기 비율 | Pie Chart |
| 3 | 거래 유형 × 사기 여부 복합 비교 | Bar Chart (log scale) |
| 4 | TRANSFER·CASH_OUT 금액 분포 및 시간 흐름 | Boxplot + Line Chart |
| 5 | RFM 기반 고객 활동량 탐색 | Scatter Plot |
| 6 | TRANSFER → CASH_OUT 퍼널 전환율 | Bar Chart |
| 7 | 수신 계좌 집중도 (자금 세탁 거점 후보) | Bar Chart |
| 8 | 금액 구간별(Small/Medium/Large) 사기율 | Bar Chart |
| 9 | 시간대(hour)별 사기 vs 정상 밀도 비교 | KDE Plot |

**핵심 코드 – 시간대별 사기 밀도 분석**
```python
df_time['hour'] = df_time['step'] % 24  # step을 24h 주기로 변환
sns.kdeplot(data=df_time[df_time['isFraud'] == 0], x="hour", label="Normal", fill=True)
sns.kdeplot(data=df_time[df_time['isFraud'] == 1], x="hour", label="Fraud", fill=True)
```

**핵심 코드 – 금액 구간 세그멘테이션**
```sql
CASE 
    WHEN amount <= 100000 THEN 'Small'
    WHEN amount <= 1000000 THEN 'Medium'
    ELSE 'Large'
END AS amount_segment
```

### 주요 결과 및 결론
- 사기는 **TRANSFER, CASH_OUT** 유형에서만 발생
- **대형(Large) 거래일수록 사기율이 높음** → 고액 거래에 추가 보안 절차 필요
- 특정 수신 계좌로 자금이 반복 집중 → 자금 세탁 허브 의심 계좌 존재
- 시간대별 분석: 사기는 특정 시간대에 집중 경향

### 개선 아이디어
- 수신 계좌 집중도 시각화를 네트워크 그래프로 확장 (Pathway.ipynb와 연계)
- 시간대별 KDE 결과를 threshold로 활용한 실시간 경보 시스템 설계 가능
- 금액 구간 기준을 도메인 지식 기반으로 재정의하여 사기율을 더 세분화 가능

---

## 3. RFM.ipynb

### 파일명 및 목적
RFM(Recency·Frequency·Monetary) 분석으로 고객을 5개 등급으로 세분화하고, VIP 명단 추출 및 **비지도 학습 기반 이상치 탐지(Isolation Forest)** 를 통해 사기 위험 고객을 식별.

### 주요 데이터셋
| 항목 | 내용 |
|------|------|
| 소스 | `paysim.db` (SQLite), 테이블: `PaySim` |
| RFM 정의 | R: `현재 step - 마지막 거래 step`, F: 분석 기간 내 거래 횟수, M: 분석 기간 내 총 거래액 |
| 분석 기간 | 전체 744 step (약 1개월) |
| 산출물 | `rfm_sqlite_result.csv`, `vip_customers_list.csv`, `high_risk_users.csv` |

### 핵심 분석 단계

**1단계 – SQL 기반 RFM 지표 계산**
```python
query = text("""
    SELECT nameOrig,
        MAX(CAST(step AS INTEGER)) as last_step,
        COUNT(CASE WHEN CAST(step AS INTEGER) >= :p_start THEN 1 END) as Frequency,
        COALESCE(SUM(CASE WHEN CAST(step AS INTEGER) >= :p_start THEN CAST(amount AS FLOAT) END), 0) as MonetarySum
    FROM PaySim
    WHERE typeof(step) IN ('integer', 'real') OR (typeof(step) = 'text' AND step GLOB '[0-9]*')
    GROUP BY nameOrig
""")
rfm['Recency'] = current_step - rfm['last_step']
```

**2단계 – 사분위수(Quartile) 기반 RFM 스코어링**
```python
rfm['R_Score'] = pd.qcut(rfm['Recency'].rank(method='first'), 4, labels=[4,3,2,1])  # 낮을수록 좋음 → 역순
rfm['F_Score'] = pd.qcut(rfm['Frequency'].rank(method='first'), 4, labels=[1,2,3,4])
rfm['M_Score'] = pd.qcut(rfm['MonetarySum'].rank(method='first'), 4, labels=[1,2,3,4])
rfm['RFM_Total'] = rfm['R_Score'].astype(int) + rfm['F_Score'].astype(int) + rfm['M_Score'].astype(int)
```

**3단계 – 고객 등급 분류**
| 등급 | 점수 범위 | 의미 |
|------|-----------|------|
| Champions (VIP) | 11~12점 | 최근·자주·고액 |
| Loyal (충성) | 9~10점 | 우수 고객 |
| Potential (잠재) | 7~8점 | 성장 가능 |
| At Risk (이탈 위험) | 5~6점 | 활동 감소 |
| Lost (이탈/휴면) | 3~4점 | 거의 비활성 |

**4단계 – Isolation Forest 이상치 탐지**
```python
model = IsolationForest(n_estimators=100, contamination=0.01, random_state=42)
rfm_fraud['Anomaly_Score'] = model.fit_predict(X)  # -1: 이상, 1: 정상
```

**5단계 – 상습범 추적**
```sql
SELECT nameOrig, COUNT(*) as fraud_count, SUM(amount) as total_fraud_amount
FROM PaySim WHERE isFraud = 1
GROUP BY nameOrig HAVING fraud_count > 1 ORDER BY fraud_count DESC
```

### 주요 결과 및 결론
| 지표 | 수치 |
|------|------|
| 실제 사기 계정 수 | **126명** (거래 171건 → 재범 존재) |
| 최다 상습범 | 5회 (C2136238029, C1011665365) |
| 상습범 총 편취액 | 약 38,925,131 |
| **Champions 등급 사기율** | **0.44% (전 등급 중 1위)** |
| Isolation Forest 탐지 | 이상치 중 약 23명만 실제 사기 → 고액 거래자가 이상치로 분류되는 경향 |

- **핵심 인사이트**: "VIP = 안전하다"는 상식이 뒤집힘. Champions 등급의 사기율이 가장 높음 → **계정 탈취(Account Takeover)** 또는 **신용 축적 후 한탕(Long Con)** 가능성

### 개선 아이디어
- IsolationForest의 `contamination` 파라미터를 실제 사기 비율(0.15%)로 재보정하면 더 정밀한 탐지 가능
- R, F, M 외에 `type` 다양성, 거래 시간 표준편차 등 추가 피처로 스코어 고도화
- SHAP 값으로 이상치 탐지 이유를 설명 가능한 AI(XAI)로 발전 가능

---

## 4. AARRR.ipynb

### 파일명 및 목적
RFM으로 분류한 VIP vs 일반 고객을 **AARRR 프레임워크** (Acquisition→Activation→Retention→Revenue→Referral)에 대입하여 VIP가 어떤 경로로 유입되고, 얼마나 활발하게 수익을 창출하는지 분석. 전체 사용자 대상 AARRR 퍼널 수치도 함께 산출.

### 주요 데이터셋
| 항목 | 내용 |
|------|------|
| 소스 | `paysim.db` (SQLite), `vip_customers_list.csv` (RFM 분석 산출물) |
| 핵심 컬럼 | `isReferral`, `signup_step`, `isActivation`, `step`, `type`, `amount` |
| 분석 대상 | VIP (Champions) vs 일반 (General) |

### 핵심 분석 단계

**Part 1 – VIP vs 일반 비교 (AARRR 3개 가설 검증)**

| 단계 | 가설 | 검증 방법 |
|------|------|-----------|
| Acquisition | VIP는 추천 유입 비율이 더 높을까? | `isReferral` 그룹별 평균 |
| Activation | VIP는 가입 후 첫 거래까지 더 빠를까? | `step - signup_step` Boxplot |
| Revenue | VIP는 어떤 거래 유형을 선호하는가? | `type` 비율 비교 |

**Part 2 – 전체 AARRR 퍼널**
```python
val_acq = len(df)                              # 전체 가입자
val_act = df[df['is_active']==1].shape[0]     # 첫 거래 완료
val_ret = df[df['txn_count']>1].shape[0]      # 재거래(2회 이상)
val_rev = ret_users['total_amount'].sum()      # 재거래 고객의 총 거래액
```
퍼널 시각화: 이중 축 차트(왼쪽: 고객 수, 오른쪽: 매출액)

**Part 3 – 1회성 vs 재구매 매출 기여도**
```python
df['Status'] = df['txn_count'].apply(lambda x: 'Retained (재구매 O)' if x > 1 else 'Churned (1회성)')
rev_stat = df.groupby('Status')['total_amount'].sum()
```

### 주요 결과 및 결론

**VIP 페르소나**: "지인 추천으로 들어와, 가입 후 간을 좀 보다가, 한두 번의 송금으로 일반인보다 3.6배 많은 돈을 굵고 짧게 쓰고 나가는 큰손"

| 지표 | VIP | 일반 |
|------|-----|------|
| 추천 가입 비율 | **7.9%** | 5.4% |
| 평균 거래액(ARPPU) | **602,338** | 166,299 (3.6배 차이) |
| 활동 수명(중앙값) | 0 step (대부분 단기) | 0 step |
| 활동 수명(평균) | **19.2 step** | 1.9 step (10배 차이) |
| 주 거래 유형 | CASH_IN, CASH_OUT, TRANSFER | PAYMENT (소비 위주) |

- **Retention**: "2회 이상 거래하게 만드는 것"이 VIP 전환의 핵심 임계점
- **Revenue**: 재구매 고객이 전체 매출의 대부분을 담당하는 파레토 구조

### 개선 아이디어
- Referral 가입자를 실제로 초대한 사람(referrer)을 추적하면 진짜 "추천 → 수익" 연결 고리 분석 가능
- AARRR 전환율 목표치(Benchmark) 설정 후 실제 수치와 비교하는 대시보드 구성 가능
- 재구매 유도를 위한 2차 거래 트리거 시점(가입 후 몇 step) 분석 추가 권장

---

## 5. Pathway.ipynb

### 파일명 및 목적
거래 데이터를 **네트워크 그래프**로 표현하여 자금의 흐름 경로(Pathway)를 시각화. 사기 계좌 중심의 연결 구조, 순환 경로(자금 세탁 의심), PageRank 기반 거점 계좌 탐지, 특정 사기 계좌 3단계 경로 추적을 수행.

### 주요 데이터셋
| 항목 | 내용 |
|------|------|
| 소스 | `paysim.db` (SQLite), `paysim_data_mart.csv` |
| 그래프 구성 | 노드: `nameOrig`, `nameDest` (계좌), 엣지: `amount` (거래액), 방향: 유향 그래프(DiGraph) |
| 라이브러리 | `networkx`, `matplotlib` |

### 핵심 분석 단계

**1단계 – 전체 자금 흐름 네트워크 (상위 500건 고액 경로)**
```python
G_global = nx.from_pandas_edgelist(df_global, source='nameOrig', target='nameDest',
                                    edge_attr=['amount','isFraud'], create_using=nx.DiGraph())
pos = nx.spring_layout(G, k=0.2, iterations=50)
# 사기 경로: 빨간색, 정상 고액: 파란색; 선 두께 = 거래 금액 비례
```

**2단계 – 사기 계좌 중심 서브그래프**
```python
fraud_nodes = df_mart[df_mart['isFraud']==1]['nameOrig'].unique()[:50]
df_sub = df_mart[df_mart['nameOrig'].isin(fraud_nodes) | df_mart['nameDest'].isin(fraud_nodes)]
```

**3단계 – 순환 탐지 + PageRank 거점 분석**
```python
cycles = list(nx.simple_cycles(G))              # 자금 세탁 순환 경로
centrality = nx.pagerank(G, weight='amount')    # 자금 유입 집중 계좌 탐지
```

**4단계 – 특정 사기 계좌 3단계 심층 추적 (CTE 활용)**
```sql
WITH FirstStep AS (SELECT ... WHERE nameOrig = '{target_account}'),
     SecondStep AS (SELECT p.* FROM PaySim p JOIN FirstStep f ON p.nameOrig = f.nameDest),
     ThirdStep AS (SELECT p.* FROM PaySim p JOIN SecondStep s ON p.nameOrig = s.nameDest)
SELECT * FROM FirstStep UNION SELECT * FROM SecondStep UNION SELECT * FROM ThirdStep;
```

### 주요 결과 및 결론
- 네트워크가 복잡한 다단계 세탁 구조가 아닌 **단순 1:1 패턴**으로 극도로 파편화됨
- 사기꾼들이 계좌를 재사용하지 않고 **즉시 폐기(일회성 계좌)** 전략 사용
- **"TRANSFER → 즉시 CASH_OUT" 2단계 패턴** 선호 → 속도(Velocity)가 핵심 사기 탐지 지표
- PageRank 거점 계좌는 사기 자금이 특정 계좌로 집중되는 패턴 확인 가능

### 개선 아이디어
- `Velocity` 피처(거래 간격, 단위 시간당 거래량)를 추가하면 탐지 정확도 대폭 향상 예상
- 실제 사기 계좌와 정상 계좌의 degree(연결 수) 분포 비교 시각화 추가
- networkx의 `ego_graph`를 이용해 특정 계좌 중심 2홉 이내 모든 연결 빠르게 추출 가능

---

## 6. User segmentation.ipynb

### 파일명 및 목적
사전에 집계된 사용자 피처 테이블(`user_features`)을 기반으로 **KMeans 군집화** 수행, 각 클러스터의 행동 프로파일을 히트맵·박스플롯·PCA로 시각화하여 정상·고위험 사용자 집단을 정의.

### 주요 데이터셋
| 항목 | 내용 |
|------|------|
| 소스 | MySQL `paysim` DB, 테이블: `user_features` (사전 집계 뷰/테이블) |
| 피처 | `txn_count`, `total_amount`, `avg_amount`, `std_amount`, `type_count`, `fraud_ratio`, `flagged_ratio` (7개) |
| 전처리 | `StandardScaler` 정규화 |

### 핵심 분석 단계

**1단계 – 피처 스케일링 + KMeans**
```python
scaler = StandardScaler()
X_scaled = scaler.fit_transform(df[feature_cols])
kmeans = KMeans(n_clusters=4, random_state=42)
df['cluster'] = kmeans.fit_predict(X_scaled)
```

**2단계 – 클러스터 프로파일링 (히트맵)**
```python
cluster_profile = df.groupby('cluster')[feature_cols].mean().round(2)
sns.heatmap(df.groupby('cluster')[feature_cols].mean(), annot=True, cmap='RdYlGn')
```

**3단계 – 박스플롯 (클러스터별 피처 분포)**
- `total_amount`, `avg_amount`에 로그 스케일 적용 (편차가 크기 때문)

**4단계 – PCA 2D 시각화**
```python
pca = PCA(n_components=2)
coords = pca.fit_transform(X_scaled)
sns.scatterplot(x='pca_x', y='pca_y', hue='cluster', data=df, palette='viridis')
```

### 주요 결과 및 결론

| 클러스터 | 히트맵 특징 | 해석 | PCA 위치 |
|----------|------------|------|----------|
| **0번** | 모든 지표 낮음 | 비활성 일반 사용자 (다수) | 왼쪽 밀집 |
| **1번** | 중간 규모 + 사기율 약간 높음 | 위험 중간군 | 오른쪽으로 뻗음 |
| **2번** | 거래 빈도·금액 매우 높음 | 활발한 정상 고액 사용자 | 외딴 위치 |
| **3번** | 거래 횟수·유형 다양, 금액 작음 | 소액 다거래형 사용자 | 아래쪽 단독 위치 |

- 클러스터 3(PCA 아래 단독 위치)은 **극단적 이상치** → 신종 사기 패턴이거나 시스템 노이즈
- 클러스터 2(압도적 거래 규모)는 **헤비 유저** → 별도 리미트 정책 필요

### 개선 아이디어
- `n_clusters` 최적값을 Elbow Method + Silhouette Score로 객관적으로 결정
- 클러스터 레이블을 RFM 분석의 세그먼트(Champions, Loyal 등)와 교차 비교하면 일관성 검증 가능
- MySQL → SQLite로 DB 통일 시 다른 노트북과 파이프라인 연계 용이

---

## 분석 흐름 전체 요약

```
EDA.ipynb          → 데이터 기초 탐색 및 SQL 기반 품질 점검
    ↓
EDA_시각화.ipynb   → 금융 도메인 시각화 (패턴 탐색)
    ↓
RFM.ipynb          → 고객 등급 분류 + VIP 추출 (vip_customers_list.csv)
    ↓
AARRR.ipynb        → VIP vs 일반 행동 비교 + 전체 퍼널 분석
    ↓
Pathway.ipynb      → 사기 계좌 네트워크 추적 (거래 경로 시각화)
    ↓
User segmentation  → KMeans 군집화로 행동 유형 분류 및 리스크 프로파일
```

---

## 핵심 공통 인사이트

1. **사기 거래는 TRANSFER·CASH_OUT에만 발생** → 해당 유형에 집중적인 보안 강화 필요
2. **VIP(Champions) 등급의 사기율이 가장 높음 (0.44%)** → 고액 거래에 이중 인증 적용
3. **재구매 고객이 전체 매출의 대부분** → "1회 → 2회" 전환이 가장 중요한 비즈니스 목표
4. **사기 패턴은 단순함**: TRANSFER → 즉시 CASH_OUT, 일회성 계좌 사용 → **Velocity** 피처가 핵심 탐지 지표
5. **시스템 자동 탐지(isFlaggedFraud)는 사실상 무용**: 171건 중 단 1건만 탐지 → ML 기반 사기 탐지 모델 도입 시급
