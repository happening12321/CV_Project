# 피트니스 운동 종류 이미지 분류
metadata.csv 한 행 = 이미지 한 장. image_path는 이 폴더 기준 상대 경로입니다.
입력은 RGB 이미지, 정답은 target_id입니다. exercise/equipment/pose/state_code 등은 입력 특징으로 넣지 마세요.
이미지 폴더에 클래스별 하위 폴더는 없으므로 CSV 기반 Dataset을 사용하세요.

동일 분할로 ResNet18 Scratch와 ImageNet 사전학습 Transfer Learning을 비교합니다.
Macro F1, Accuracy, 클래스별 Recall, Train/Validation loss, 학습 시간, GPU 환경을 기록하세요.
이미지는 비율 유지 축소 JPEG입니다. 학습 시 Padding 등을 사용해 224×224로 맞출 수 있습니다.
증강은 Train만 적용하며, Test는 최종 모델 확정 뒤 평가에 사용하세요.
metadata_train_25pct/50pct/100pct.csv는 같은 이미지 폴더를 참조합니다.
Train은 클래스/사람별로 겹쳐 포함되는 부분집합이며 Val/Test는 동일합니다.

원본 AI Hub Validation에서 새로 나눈 교육용 분할로 공식 벤치마크와 다릅니다.
사람 코드를 기준으로 분리했으며 사람 코드의 실제 신원 일관성은 운영자 확인이 필요합니다.
같은 사람의 모든 선택 운동과 카메라는 같은 분할에 있습니다.
원본 해상도는 보존하지 않고 축소했습니다. 원본 TAR은 운영자가 별도로 보관합니다.
분류 목표는 운동 종류이며 올바른 자세/부상 위험 판정이 아닙니다.
원본: AI Hub 피트니스 자세 이미지. 이용 및 재배포는 원본 데이터 이용 조건을 따르세요.
