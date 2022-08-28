# Benchmarking

Some people may be interested in the generation speed, vram usage of different settings (sampler, resolution, batch size)

This page details the start of a standardized benchmarking method and is subject to change

## Sampler test

Example run

> Hardware
  * CPU: Xeon E5-2630v2
  * RAM: 96GB DDR3
  * GPU: NVIDIA RTX 3060 12GB
> Software
  *  OS: Windows 10 LTSC 21H2

prompt:
```
anime girl holding a giant NVIDIA Tesla A100 GPU graphics card, Anime Blu-Ray boxart, super high detail
```

seed: 
```
hlky
```

settings:
```
height, width =  512
cfg scale = 7.5
batch count, batch size = 1
sampling steps = 50
```

```
k_lms
Took 13.58s total (13.58s per image) Peak memory usage: 7615 MiB / 12288 MiB / 61.964%
```
Output: 
![00373-50_k_lms_559845130_anime_girl_holding_a_giant_NVIDIA_Tesla_A100_GPU_graphics_card,_Anime_Blu-Ray_boxart,_super_high_detail](https://user-images.githubusercontent.com/106811348/187086748-be2d7bdf-5fcc-4913-9026-b72e123e122b.png)

--------

```
k_heun
Took 24.09s total (24.09s per image) Peak memory usage: 7667 MiB / 12288 MiB / 62.388%
```
Output: 
![00374-50_k_heun_559845130_anime_girl_holding_a_giant_NVIDIA_Tesla_A100_GPU_graphics_card,_Anime_Blu-Ray_boxart,_super_high_detai](https://user-images.githubusercontent.com/106811348/187086811-90598dc0-c7d6-4b7e-9369-f04477420d1f.png)

--------

```
k_euler
Took 12.35s total (12.35s per image) Peak memory usage: 7663 MiB / 12288 MiB / 62.357%
```
Output: 
![00375-50_k_euler_559845130_anime_girl_holding_a_giant_NVIDIA_Tesla_A100_GPU_graphics_card,_Anime_Blu-Ray_boxart,_super_high_deta](https://user-images.githubusercontent.com/106811348/187086815-da8e2eb2-9d57-496e-bd63-fb3ebec8d8c4.png)

--------

```
k_euler_a
Took 12.36s total (12.36s per image) Peak memory usage: 7665 MiB / 12288 MiB / 62.373%
```
Output: 
![00376-50_k_euler_a_559845130_anime_girl_holding_a_giant_NVIDIA_Tesla_A100_GPU_graphics_card,_Anime_Blu-Ray_boxart,_super_high_de](https://user-images.githubusercontent.com/106811348/187086821-d5e83f80-31b8-41d1-af1a-9cc294a5d9b4.png)

--------

```
k_dpm_2
Took 24.18s total (24.18s per image) Peak memory usage: 7655 MiB / 12288 MiB / 62.291%
```
Output: 
![00377-50_k_dpm_2_559845130_anime_girl_holding_a_giant_NVIDIA_Tesla_A100_GPU_graphics_card,_Anime_Blu-Ray_boxart,_super_high_deta](https://user-images.githubusercontent.com/106811348/187086835-1397448a-cdaa-42ec-9b09-791370569038.png)

--------

```
k_dpm_2_a
Took 24.16s total (24.16s per image) Peak memory usage: 7670 MiB / 12288 MiB / 62.417%
```
Output: 
![00378-50_k_dpm_2_a_559845130_anime_girl_holding_a_giant_NVIDIA_Tesla_A100_GPU_graphics_card,_Anime_Blu-Ray_boxart,_super_high_de](https://user-images.githubusercontent.com/106811348/187086838-9f8ded02-cc6a-4c7b-8aba-f9805cd076b5.png)

--------

```
PLMS
Took 13.01s total (13.01s per image) Peak memory usage: 7665 MiB / 12288 MiB / 62.371%
```
Output: 
![00379-50_PLMS_559845130_anime_girl_holding_a_giant_NVIDIA_Tesla_A100_GPU_graphics_card,_Anime_Blu-Ray_boxart,_super_high_detail](https://user-images.githubusercontent.com/106811348/187086849-652b63b6-0fe1-4017-a2a4-2e8274c74ea1.png)

--------

```
DDIM
Took 12.4s total (12.4s per image) Peak memory usage: 7668 MiB / 12288 MiB / 62.395%
```
Output: 
![00380-50_DDIM_559845130_anime_girl_holding_a_giant_NVIDIA_Tesla_A100_GPU_graphics_card,_Anime_Blu-Ray_boxart,_super_high_detail](https://user-images.githubusercontent.com/106811348/187086854-67f41740-4ab2-48be-a1b3-a4d1cf37e6e2.png)

--------

A template will be added and a Discussion opened to share results

