# RehearseVLA: Simulated Post-Training for VLAs with Physically-Consistent World Model

Official implementation of CVPR 2026 paper [RehearseVLA: Simulated Post-Training for VLAs with Physically-Consistent World Model](https://arxiv.org/abs/2509.24948).

![](./imgs/overview.png)

[Paper](https://arxiv.org/abs/2509.24948) | [Project page](https://isee-laboratory.github.io/world-env.github.io/)

##  Getting Started

###  Installation

Follow the instructions in [INSTALL.md](INSTALL.md).

###  Paths
Replace paths in `config/paths.yaml`
### Checkpoints
Download our pretrained models from [here](https://www.modelscope.cn/models/junjxiao/world-env)
## Evaluation
Replace ```algo.checkpoint_path, algo.header_checkpoint, algo.lora_adaptor_ckpt``` to your path, then run
```
sh scripts/openvla_oft/eval/libero_goal.sh $NUM_GPUS
```

##  Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{xiao2026rehearse,
      title={RehearseVLA: Simulated Post-Training for VLAs with Physically-Consistent World Model}, 
      author={Junjin Xiao and Yandan Yang and Xinyuan Chang and Ronghan Chen and Feng Xiong and Mu Xu and Wei-Shi Zheng and Qing Zhang},
      year={2026},
      booktitle = {CVPR}, 
}
```


##  Acknowledgement

World-Env builds on open-source efforts of:

* [RIPT-VLA (Tan et al., 2025)](https://github.com/Ariostgx/ript-vla)
* [OpenVLA-OFT (Kim et al., 2025)](https://github.com/moojink/openvla-oft/)
* [LIBERO Benchmark (Liu et al., 2023)](https://libero-project.github.io/)

We sincerely thank the authors of the above projects for their open-source contributions.
