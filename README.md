# ShiftBench

ShiftBench is a benchmark for evaluating the robustness of industrial visual anomaly detection
under distribution shift. It contains 25,158 test images generated from the MVTec AD test set,
covering 16 distribution shifts (changes in illumination, optics, image processing, background
context and product appearance), five severity levels and 15 industrial categories. Defects are
left unchanged, so the original MVTec AD ground-truth masks apply; the dataset's `metadata/` folder links each
image to its source image, category, shift type, severity level and generation prompt.

The dataset is available on Hugging Face: https://huggingface.co/datasets/vFarhad/ShiftBench

## Examples

Each plate shows five examples of one shift, drawn from different MVTec AD categories and defect types
and ordered by increasing severity. The top row is the original clean image and the bottom row is the
corresponding ShiftBench image; the severity level is printed beneath each column.

**Additive Noise.** Examples shown: transistor (mild), screw (intense), wood (intense), cable (intense), hazelnut (intense).

![Additive Noise](samples/plate_additive_noise.jpg)

**Background Swap.** Examples shown: pill (subtle), toothbrush (moderate), screw (moderate), zipper (intense), bottle (extreme).

![Background Swap](samples/plate_background_swap.jpg)

**Brightness.** Examples shown: toothbrush (subtle), screw (mild), cable (moderate), grid (intense), carpet (intense).

![Brightness](samples/plate_brightness.jpg)

**Chromatic Aberration.** Examples shown: zipper (mild), capsule (intense), metal nut (extreme), grid (extreme), bottle (extreme).

![Chromatic Aberration](samples/plate_chromatic.jpg)

**Color Temperature.** Examples shown: metal nut (mild), capsule (moderate), transistor (intense), wood (extreme), grid (extreme).

![Color Temperature](samples/plate_color_temperature.jpg)

**Contrast.** Examples shown: toothbrush (subtle), tile (mild), grid (moderate), zipper (moderate), capsule (intense).

![Contrast](samples/plate_contrast.jpg)

**Defocus Blur.** Examples shown: pill (subtle), bottle (mild), toothbrush (moderate), cable (moderate), leather (moderate).

![Defocus Blur](samples/plate_defocus_blur.jpg)

**Directional Lighting.** Examples shown: toothbrush (subtle), screw (moderate), bottle (moderate), transistor (intense), hazelnut (intense).

![Directional Lighting](samples/plate_directional_lighting.jpg)

**Gamma Correction.** Examples shown: cable (subtle), capsule (mild), carpet (moderate), metal nut (intense), toothbrush (intense).

![Gamma Correction](samples/plate_gamma.jpg)

**Image Compression.** Examples shown: pill (moderate), cable (moderate), grid (intense), toothbrush (extreme), carpet (extreme).

![Image Compression](samples/plate_image_compression.jpg)

**Motion Blur.** Examples shown: bottle (subtle), metal nut (moderate), toothbrush (intense), capsule (intense), hazelnut (extreme).

![Motion Blur](samples/plate_motion_blur.jpg)

**Packaging Print.** Examples shown: metal nut (mild), hazelnut (moderate), pill (intense), toothbrush (intense), cable (intense).

![Packaging Print](samples/plate_packaging_print.jpg)

**Specular Intensity.** Examples shown: transistor (subtle), leather (moderate), hazelnut (intense), pill (extreme), metal nut (extreme).

![Specular Intensity](samples/plate_specular_intensity.jpg)

**Tint Cast.** Examples shown: metal nut (mild), transistor (moderate), toothbrush (moderate), pill (moderate), grid (extreme).

![Tint Cast](samples/plate_tint_cast.jpg)

**Varnish Appearance.** Examples shown: pill (moderate), leather (moderate), tile (extreme), wood (extreme), capsule (extreme).

![Varnish Appearance](samples/plate_varnish_appearance.jpg)

**Vignetting.** Examples shown: screw (subtle), zipper (mild), capsule (intense), grid (intense), cable (intense).

![Vignetting](samples/plate_vignetting.jpg)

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
