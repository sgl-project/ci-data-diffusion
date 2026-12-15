# SGLang-Diffusion Nightly Performance Dashboard

*Generated: Dec 15 | Commit: `5cd87a1`*

*Methodology `client-e2e-v1`: client-side latency through each framework's public API, from submit until the output is downloaded; 1 identical client warmup request(s) per case, discarded. First request = the first request after the server reports ready. Server perf dumps are telemetry only.*

*Excluded 24 historical run(s) from baselines and trends because their benchmark ref, measurement methodology or warmup count differs. Missing metadata is not treated as matching explicit metadata.*

## SGLang-Diffusion Performance

| Model | Risk | Client samples | Server samples | First request (s) | sglang median (s) |
|-------|------|----------------|----------------|-------------------|---------|
| Anima-Base-v1.0-Diffusers | ✅ | 3 | 3/3 | 2.52 | **2.36** |
| flux-3-image-klein-base | ✅ | 3 | 3/3 | 6.74 | **6.71** |
| flux-3-image-klein | ✅ | 3 | 3/3 | 1.25 | **1.18** |
| Qwen-Image-2512 | ✅ | 3 | 3/3 | 7.44 | **7.45** |
| Qwen-Image-Edit-2511 | ✅ | 3 | 3/3 | 13.80 | **13.88** |
| Z-Image-Turbo | ✅ | 3 | 3/3 | 0.57 | **0.52** |
| Wan2.2-T2V-A14B-Diffusers | ✅ | 3 | 3/3 | 198.84 | **198.49** |
| Wan2.2-TI2V-5B-Diffusers | ✅ | 3 | 3/3 | 50.04 | **50.03** |
| LTX-2.3 | ✅ | 3 | 3/3 | 16.11 | **9.43** |
| ideogram-4-fp8 | ✅ | 3 | 3/3 | 3.67 | **3.67** |
| Cosmos3-Super | ✅ | 3 | 3/3 | 119.19 | **117.99** |
| Wan2.2-I2V-A14B-Diffusers | ✅ | 3 | 3/3 | 195.07 | **195.19** |
| MiniMax-H3 | ✅ | 3 | 3/3 | 71.43 | **71.71** |

## SGLang Server-Side Breakdown

| Model | Server total (s) | Text encode (s) | Denoise (s) | Decode (s) | Median denoise step (ms) |
|-------|------------------|-----------------|--------------|------------|---------------------------|
| Anima-Base-v1.0-Diffusers | 2.35 | 0.00 | 2.10 | 0.23 | 70.63 |
| flux-3-image-klein-base | 6.63 | N/A | N/A | N/A | N/A |
| flux-3-image-klein | 1.10 | N/A | N/A | N/A | N/A |
| Qwen-Image-2512 | 7.34 | 0.02 | 7.30 | 0.01 | 146.61 |
| Qwen-Image-Edit-2511 | 13.73 | N/A | 13.50 | 0.02 | 340.16 |
| Z-Image-Turbo | 0.43 | 0.01 | 0.40 | 0.01 | 50.83 |
| Wan2.2-T2V-A14B-Diffusers | 198.43 | 0.13 | 196.59 | 1.51 | 4915.43 |
| Wan2.2-TI2V-5B-Diffusers | 49.98 | 0.02 | 43.74 | 6.20 | 882.83 |
| LTX-2.3 | 9.37 | 0.40 | 7.15 | 0.57 | 237.36 |
| ideogram-4-fp8 | 3.55 | 0.13 | 3.39 | 0.03 | 172.58 |
| Cosmos3-Super | 117.92 | 0.00 | 115.61 | 1.74 | N/A |
| Wan2.2-I2V-A14B-Diffusers | 195.11 | 0.13 | 191.28 | 1.45 | 4781.23 |
| MiniMax-H3 | 71.66 | 0.05 | 69.41 | 1.27 | 1404.32 |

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


## SGLang Performance Trend (Last 6 Runs)

| Date | Commit | anima_base_t2i_1024 (s) | flux3_base_t2i_1024 (s) | flux3_distilled_t2i_1024 (s) | qwen_image_2512_t2i_1024 (s) | qwen_image_edit_2511 (s) | zimage_turbo_t2i_1024 (s) | wan22_t2v_a14b_720p (s) | wan22_ti2v_5b_720p (s) | ltx2.3_twostage_ti2v_2gpus (s) | ideogram4_fp8_t2i_2gpu (s) | cosmos3_super_t2v_2gpu (s) | wan22_i2v_a14b_720p (s) | minimax_h3_t2va_5s (s) | Trend |
|------|--------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|-------|
| Dec 15 | `5cd87a1` | 2.36 | 6.71 | 1.18 | 7.45 | 13.88 | 0.52 | 198.49 | 50.03 | 9.43 | 3.67 | 117.99 | 195.19 | 71.71 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :arrow_down: |
| Dec 13 | `ab05fea` | 2.37 | 6.74 | 1.20 | 7.47 | 13.96 | 0.53 | 783.54 | 50.67 | 10.16 | 3.70 | 119.36 | 767.21 | 436.56 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :arrow_up: |
| Dec 11 | `a9e4548` | 2.38 | 6.75 | 1.19 | 7.49 | 13.96 | 0.52 | 198.91 | 50.62 | 9.60 | 3.70 | 118.97 | 195.11 | 71.68 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 09 | `f0707d2` | 2.36 | 6.77 | 1.19 | 7.50 | 13.94 | 0.52 | 199.76 | 50.62 | 9.02 | 3.74 | 118.31 | 193.25 | 71.96 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 07 | `bdb329b` | 2.35 | 6.79 | 1.20 | 7.65 | 13.92 | 0.53 | 199.25 | 50.64 | 9.32 | 3.73 | 118.01 | 193.19 | 71.89 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 05 | `4d2b0ae` | 2.35 | 6.77 | 1.20 | 7.67 | 13.93 | 0.53 | 199.64 | 50.63 | 9.43 | 3.74 | 118.27 | 193.09 | 71.98 | -- |

---
*Generated by `generate_diffusion_dashboard.py` in SGLang nightly CI.*
