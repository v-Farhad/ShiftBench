# ShiftBench

ShiftBench is a benchmark for evaluating the robustness of industrial visual anomaly detection
under distribution shift. It contains 25,158 test images generated from the MVTec AD test set,
covering 16 distribution shifts (changes in illumination, optics, image processing, background
context and product appearance), five severity levels and 15 industrial categories. Defects are
left unchanged, so the original MVTec AD ground-truth masks apply; the dataset's `metadata/` folder links each
image to its source image, category, shift type, severity level and generation prompt.

The dataset is available on Hugging Face: https://huggingface.co/datasets/vFarhad/ShiftBench

## License

ShiftBench is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike
4.0 International License (CC BY-NC-SA 4.0). See [LICENSE](LICENSE).

## Citation

If you use ShiftBench, please cite:

```bibtex
@article{nouri2026shiftbench,
  title   = {ShiftBench: A Robustness Benchmark for Industrial Visual Anomaly Detection under Distribution Shift},
  author  = {Nouri, Farhad and Alipour Talemi, Niloufar and Afghah, Fatemeh and Camp, Joseph and Kashiani, Hossein},
  journal = {arXiv preprint arXiv:2612.00491},
  year    = {2026}
}
```

## Attribution

ShiftBench images are adapted from the MVTec Anomaly Detection dataset (MVTec AD),
© MVTec Software GmbH (https://www.mvtec.com/company/research/datasets/mvtec-ad),
which is licensed under CC BY-NC-SA 4.0. The original images were modified using an
image-generation model to introduce distribution shifts, such as changes in lighting,
color, blur, or background. ShiftBench images are distributed under CC BY-NC-SA 4.0;
see [LICENSE](LICENSE).

If you use ShiftBench, please also cite MVTec AD:

P. Bergmann, M. Fauser, D. Sattlegger, and C. Steger, "MVTec AD: A Comprehensive
Real-World Dataset for Unsupervised Anomaly Detection," in *Proceedings of the IEEE/CVF
Conference on Computer Vision and Pattern Recognition (CVPR)*, 2019.
