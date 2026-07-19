# 7주차: 데이터 준비와 전처리

## 내용 요약

- Olist 이커머스의 주문·상품·결제·리뷰·고객·판매자 데이터를 키 기준으로 병합합니다.
- 결측치 비율을 계산하고 기준에 따라 열 또는 행을 제거합니다.
- IQR 기반 가격 이상치와 배송·리뷰 시점의 논리적 이상치를 확인합니다.
- `StandardScaler`와 `MinMaxScaler`로 표준화와 정규화를 비교합니다.
- 배송 지연일, 배송 소요일, 주문별 무게·배송비를 만들고 상관관계를 분석합니다.
- 평균 구매 금액, 구매 빈도, 고객 유지 기간을 이용해 고객 생애 가치(CLV)를 계산합니다.
- 별도 CRISP-DM 노트북에서 `inner`, `left`, `right`, `outer` 조인과 `concat`을 연습합니다.

## 자료 구성

| 파일 | 설명 |
| --- | --- |
| `[방학 2주차]데이터준비.ipynb` | 데이터 병합·정제·변환·파생 변수 생성을 직접 완성하는 실습 |
| `[방학 2주차]데이터 준비_정답.ipynb` | 데이터 준비 실습의 예시 정답 |
| `[방학2주차]CRISPDM.ipynb` | 작은 예제와 Olist 데이터로 조인·결합을 연습하는 빈칸 노트북 |
| `assets/` | 추가 보조 자료를 배치하기 위한 폴더 |

## 필요한 원본 데이터

노트북은 아래 Olist CSV를 같은 폴더에서 읽도록 작성되어 있습니다.

- `olist_order_items_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_orders_dataset.csv`
- `olist_products_dataset.csv`
- `olist_sellers_dataset.csv`
- `olist_order_payments_dataset.csv`
- `olist_customers_dataset.csv`
- 선택 자료: `olist_geolocation_dataset.csv`, `product_category_name_translation.csv`

## 실행 환경

- Python 3
- Pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## 수정사항

### 현재 확인된 사항

- 필요한 Olist CSV가 현재 주차 폴더에 없어 노트북을 그대로 실행할 수 없습니다.
- 실습 노트북과 정답 노트북은 동일한 원본 파일명을 기대하므로, 데이터 제공 위치와 출처 안내가 필요합니다.
- CRISP-DM 노트북은 조인 방식과 파일 로드 부분을 학습자가 채우는 자료이며 별도 정답이 없습니다.

### 변경 기록

- 2026-07-19: 세 노트북을 대조하고 학습 흐름, 필요한 원본 데이터, 실행 차단 요인을 정리했습니다.
