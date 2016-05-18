## Car Classifier Abstract
#### 1. Extract feature with R-CNN
모델에 상관 없이 [Issue#6](https://github.com/sanha/CarClassifier/issues/6)에서 정의한 part별 이미지를 모은 후, 이를 R-CNN에 적용하여 차 사진 안의 각 part를 추출할 수 있도록 한다.

#### 2. Construct feature DB
1.의 R-CNN을 이용하여 model DB의 사진으로부터 model별로 라벨링 된 part DB를 얻는다.

#### 3. Construct part classifier CNN
2.의 DB를 이용하여 각 part별 분류기를 학습시킨다.

#### 4. Test
Test image에 대해 1.의 과정을 거쳐 생성한 feature 사진 각 부분을 part classifier에 적용하고, 이 결과를 순수 AlexNet 분류 결과와 종합하여 점수를 매겨 분류한다.