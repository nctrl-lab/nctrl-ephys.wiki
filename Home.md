# nctrl-ephys
## 설치
```bash
pip install git+https://github.com/nctrl-lab/nctrl-ephys.git
```

- 혹은 다운로드 후 직접 설치:
```bash
git clone https://github.com/nctrl-lab/nctrl-ephys
cd nctrl-ephys
pip install .
```

## 요구 사항
- [SpikeGLX](https://billkarsh.github.io/SpikeGLX/)
- [CatGT](https://billkarsh.github.io/SpikeGLX/#catgt)
- [Kilosort4](https://github.com/Mouseland/Kilosort)
- [phy](https://github.com/cortex-lab/phy)

## Pipiline
### 1. CatGT
- CatGT로 노이즈 제거 및 파일 병합
```bash
ephys catgt
```
- 처음 실행할 때 CatGT가 설치된 위치를 물어봄
- 현재는 같은 폴더 이름 (xxx_g0_t0, xxx_g0_t1, ... xxx_g1_t0, ...)만 결합 가능
- CatGT에 Supercat 기능이 있으므로 서로 다른 이름의 데이터도 결합은 가능함

### 2. Kilosort
```bash
ephys runks
```
- TODO: Kilosort에서 기본적으로 'good', 'mua', 'noise'로 분류해주나, manual sorting에 크게 도움이 되지 않음. L-ratio, isolation distance, waveform shape 등의 quality metric으로 Kilosort grouping을 덮어쓰는 기능 추가 필요.

### 3. Phy로 manual clustering
- [phy documentation](https://phy.readthedocs.io/en/latest/sorting_user_guide/)을 숙지

### 4. Mat 파일로 Kilosort/Phy data, raw waveform, SYNC, NIDQ data를 저장
```bash
ephys saveks
```

### 5. Behavioral data 저장
```bash
ephys savetask
```

### 6. 통합된 sesssion data 분석 (ephys.spike)

## API
### ephys.catgt
- run_catgt(path=None)
```python
from ephys.catgt import run_catgt
run_catgt(path)
```

### ephys.spikeglx
- read_analog(filename, dtype, channel_idx, sample_range)
- read_digital(filename, dtype)
- plot_analog(filename, channel_idx, initial_sample_range)
- read_meta(filename)
- plot_chanmap(filename)

### ephys.ks
- run_ks4(path=None, settings=None)
```python
from ephys.ks import run_ks4
run_ks4(path)
```

- Kilosort(path=None)
    - Kilosort.load_meta
    - Kilosort.load_meta
    - Kilosort.load_meta