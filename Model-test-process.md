1. train.py에서 모델을 업데이트하고
2. eval.py에서 업데이트한 모델에서 새로운 데이터를 생성하고
3. 생성된 데이터와 학습 데이터 간 score를 계산

명령문 예시
1. python train.py --path ./few-shot-image-datasets\few-shot-images\100-shot-obama\img --name ./100-shot-obama --batch_size=2
2. cd ./train_results/100-shot-obama
(eval.py의 start_iter와 end_iter가 train.py시 n_iter 사이의 값이어야 함을 유의)
3. python eval.py --n_sample 100
(TODO 3번 command 추가)