O score를 계산할 때 FID, prdc, lpips를 계산해서 wandb로 업데이트하도록 개발
  - 기존 generative_score_model.py의 density map 등 metric 포함하도록 유의.
  - LPIPS 계산 시 https://github.com/clovaai/stargan-v2/blob/aae8bd560a8fac7be22ab42228ab704e77e1cb00/metrics/lpips.py#L86 참고.
train.py에서 save된 weight 다시 load시 error 발생. 개선하기
  - 개선 포인트는 적용했고, 테스트하여 이슈 없으면 push 필요.

