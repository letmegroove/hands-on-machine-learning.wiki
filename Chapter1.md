## 일반적 ML 종류

### Supervised Learning(지도학습)

- Lable(답) 이 포함된 Training Data 로 학습
- 가장 일반적인 ML 알고리즘
- **Classification(분류)** 가 가장 전형적인 지도학습
- Predictor variable(예측변수) 라 부르는 Feature(특성..주행거리, 연식 등) 을 사용해 중고차 가격 같은 Target 을 예측하는 것에도 많이 쓰임 -> 이런 방식을 **Regression(회귀)** 라 부른다
- 주요 알고리즘 . K-Nearest Neighbors (K 최근접 이웃) . Linear Regression (선형회귀) . Logistic Regression (로지스틱회귀) . Support Vector Machine (SVM) . Decision Tree 와 Random Forest . Neural Network (신경망)

### Unsupervised Learning(비지도학습)

- Lable 이 없는 Training Data 로 학습
- **Clustering**, **시각화**, **차원축소** 이나 **연관도/경향도**를 보여주는데 주로 사용
- NLP, Word2Vec 등에서 각 단어간의 관계를 학습하기 위해 종종 쓰입니다.(K-Means)
- 신용카드 이상사용 징후 탐지 시에도 쓰인다네요.
- 주요 알고리즘
Clustering(군집화) . K-Means(K-평균) . Hierarchical Cluster Analysis(HCA 계층군집) . Expectation Maximization(기댓값최대화)
Visualization(시각화), Dimensionality reduction(차원축소) . Principal Component Analysis(PCA 주성분분석) . Kernal PCA . Locally-Linear Embedding (LLE 지역적 선형 임베딩) . t-distiributed Stochastic Neighbor Embedding(t-SNE)
Association rule learning(연관규칙학습) . Apriori . Eclat

### Semisupervised Learning(준지도학습)

- 일부만 Lable 이 있는 Training Data로 학습
- 통상적으로 SL 과 UL 의 조합으로 이루어짐
- 구글 포토 호스팅 서비스처럼 가족사진을 올리면 사람A가 어느 사진에 있는지를 인식하는데 이게 UL 이고 사람A가 누구인지를 인식하는게 SL임
- 주요 알고리즘 . Deep Belief Network(DBN 심층 신뢰신경망) . Restricted Boltzmann Machine(RBM 제한된 볼츠만 머신)

### Reinforcement Learning(강화학습)

- Agent라 부르는 학습 시스템이 Environment(환경) 을 관찰해서 Action(행동)하고 그결과로 Reward(보상) or Penalty(벌점) 을 받게됨 시간이 지나면서 가장 큰 보상을 얻기 위한 Policy(정책) 이라 부르는 최상의 전략을 스스로 학습
- 알파고가 이녀석임

## 사례기반 학습 vs 모델기반 학습

### 사례기반 학습

- 스팸메일과 유사한 메일에 대해 Similarity(유사도) 를 측정하고 유사도에 부합되는 메일은 스팸메일로 분류

### 모델기반 학습

- 샘플로부터 일반화시키기 위한 모델을 만들어 예측
=> 위 두 학습들에 대한 Sample

## Overfitting vs Underfitting
### Overfitting
- 모델이 너무 복잡 / 과도한 일반화의 오류 => 파라메터를 줄이거나 훈련데이터 noise를 제거하거나 하이퍼파라메터 늘림
### Underfitting
- 모델이 너무 단순 => 파라메터를 늘리고 더 좋은 특성을 제공하거나 하이퍼파라메터 줄임