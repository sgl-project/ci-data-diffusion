# SGLang-Diffusion Nightly Performance Dashboard

*Generated: Dec 09 | Commit: `f0707d2`*

*Methodology `client-e2e-v1`: client-side latency through each framework's public API, from submit until the output is downloaded; 1 identical client warmup request(s) per case, discarded. First request = the first request after the server reports ready. Server perf dumps are telemetry only.*

*Excluded 27 historical run(s) from baselines and trends because their benchmark ref, measurement methodology or warmup count differs. Missing metadata is not treated as matching explicit metadata.*

## SGLang-Diffusion Performance

| Model | Risk | Client samples | Server samples | First request (s) | sglang median (s) |
|-------|------|----------------|----------------|-------------------|---------|
| Anima-Base-v1.0-Diffusers | ✅ | 3 | 3/3 | 2.38 | **2.36** |
| flux-3-image-klein-base | ✅ | 3 | 3/3 | 6.82 | **6.77** |
| flux-3-image-klein | ✅ | 3 | 3/3 | 1.25 | **1.19** |
| Qwen-Image-2512 | ✅ | 3 | 3/3 | 7.48 | **7.50** |
| Qwen-Image-Edit-2511 | ✅ | 3 | 3/3 | 13.91 | **13.94** |
| Z-Image-Turbo | ✅ | 3 | 3/3 | 0.56 | **0.52** |
| Wan2.2-T2V-A14B-Diffusers | ✅ | 3 | 3/3 | 199.82 | **199.76** |
| Wan2.2-TI2V-5B-Diffusers | ✅ | 3 | 3/3 | 50.53 | **50.62** |
| LTX-2.3 | ✅ | 3 | 3/3 | 14.79 | **9.02** |
| ideogram-4-fp8 | ✅ | 3 | 3/3 | 3.75 | **3.74** |
| Cosmos3-Super | ✅ | 3 | 3/3 | 118.75 | **118.31** |
| Wan2.2-I2V-A14B-Diffusers | ✅ | 3 | 3/3 | 193.14 | **193.25** |
| MiniMax-H3 | ✅ | 3 | 3/3 | 71.68 | **71.96** |

## SGLang Server-Side Breakdown

| Model | Server total (s) | Text encode (s) | Denoise (s) | Decode (s) | Median denoise step (ms) |
|-------|------------------|-----------------|--------------|------------|---------------------------|
| Anima-Base-v1.0-Diffusers | 2.35 | 0.00 | 2.12 | 0.21 | 71.22 |
| flux-3-image-klein-base | 6.69 | N/A | N/A | N/A | N/A |
| flux-3-image-klein | 1.11 | N/A | N/A | N/A | N/A |
| Qwen-Image-2512 | 7.41 | 0.02 | 7.37 | 0.01 | 148.11 |
| Qwen-Image-Edit-2511 | 13.79 | N/A | 13.58 | 0.02 | 341.92 |
| Z-Image-Turbo | 0.43 | 0.01 | 0.41 | 0.01 | 51.27 |
| Wan2.2-T2V-A14B-Diffusers | 199.71 | 0.13 | 197.88 | 1.51 | 4950.16 |
| Wan2.2-TI2V-5B-Diffusers | 50.57 | 0.02 | 44.26 | 6.28 | 893.48 |
| LTX-2.3 | 9.00 | 0.40 | 6.78 | 0.57 | 225.70 |
| ideogram-4-fp8 | 3.58 | 0.13 | 3.42 | 0.03 | 173.88 |
| Cosmos3-Super | 118.23 | 0.00 | 115.94 | 1.74 | N/A |
| Wan2.2-I2V-A14B-Diffusers | 193.15 | 0.13 | 189.28 | 1.46 | 4726.50 |
| MiniMax-H3 | 71.94 | 0.05 | 69.70 | 1.26 | 1411.62 |

### Latency Trend: anima_base_t2i_1024

![Latency Trend anima_base_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_anima_base_t2i_1024.png)


### Latency Trend: flux3_base_t2i_1024

![Latency Trend flux3_base_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_flux3_base_t2i_1024.png)


### Latency Trend: flux3_distilled_t2i_1024

![Latency Trend flux3_distilled_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_flux3_distilled_t2i_1024.png)


### Latency Trend: qwen_image_2512_t2i_1024

![Latency Trend qwen_image_2512_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_qwen_image_2512_t2i_1024.png)


### Latency Trend: qwen_image_edit_2511

![Latency Trend qwen_image_edit_2511](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_qwen_image_edit_2511.png)


### Latency Trend: zimage_turbo_t2i_1024

![Latency Trend zimage_turbo_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_zimage_turbo_t2i_1024.png)


### Latency Trend: wan22_t2v_a14b_720p

![Latency Trend wan22_t2v_a14b_720p](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_wan22_t2v_a14b_720p.png)


### Latency Trend: wan22_ti2v_5b_720p

![Latency Trend wan22_ti2v_5b_720p](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_wan22_ti2v_5b_720p.png)


### Latency Trend: ltx2.3_twostage_ti2v_2gpus

![Latency Trend ltx2.3_twostage_ti2v_2gpus](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_ltx2.3_twostage_ti2v_2gpus.png)


### Latency Trend: ideogram4_fp8_t2i_2gpu

![Latency Trend ideogram4_fp8_t2i_2gpu](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_ideogram4_fp8_t2i_2gpu.png)


### Latency Trend: cosmos3_super_t2v_2gpu

![Latency Trend cosmos3_super_t2v_2gpu](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_cosmos3_super_t2v_2gpu.png)


### Latency Trend: wan22_i2v_a14b_720p

![Latency Trend wan22_i2v_a14b_720p](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_wan22_i2v_a14b_720p.png)


### Latency Trend: minimax_h3_t2va_5s

![Latency Trend minimax_h3_t2va_5s](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_minimax_h3_t2va_5s.png)


## SGLang Performance Trend (Last 3 Runs)

| Date | Commit | anima_base_t2i_1024 (s) | flux3_base_t2i_1024 (s) | flux3_distilled_t2i_1024 (s) | qwen_image_2512_t2i_1024 (s) | qwen_image_edit_2511 (s) | zimage_turbo_t2i_1024 (s) | wan22_t2v_a14b_720p (s) | wan22_ti2v_5b_720p (s) | ltx2.3_twostage_ti2v_2gpus (s) | ideogram4_fp8_t2i_2gpu (s) | cosmos3_super_t2v_2gpu (s) | wan22_i2v_a14b_720p (s) | minimax_h3_t2va_5s (s) | Trend |
|------|--------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|-------|
| Dec 09 | `f0707d2` | 2.36 | 6.77 | 1.19 | 7.50 | 13.94 | 0.52 | 199.76 | 50.62 | 9.02 | 3.74 | 118.31 | 193.25 | 71.96 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 07 | `bdb329b` | 2.35 | 6.79 | 1.20 | 7.65 | 13.92 | 0.53 | 199.25 | 50.64 | 9.32 | 3.73 | 118.01 | 193.19 | 71.89 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 05 | `4d2b0ae` | 2.35 | 6.77 | 1.20 | 7.67 | 13.93 | 0.53 | 199.64 | 50.63 | 9.43 | 3.74 | 118.27 | 193.09 | 71.98 | -- |

---
*Generated by `generate_diffusion_dashboard.py` in SGLang nightly CI.*
