Tensile can be installed via:

1. Download repo and don't install; install [[PyYAML dependency|Dependencies]] manually and call python scripts manually: 

  ```
  git clone https://github.com/ROCmSoftwarePlatform/Tensile.git
  python Tensile/Tensile/Tensile.py your_custom_config.yaml your_benchmark_path
  ```

2. Install develop branch directly from repo using pip:

  ```
  pip install git+https://github.com/ROCmSoftwarePlatform/Tensile.git@develop
  tensile your_custom_config.yaml your_benchmark_path
  ```

3. Download repo and install manually: (deprecated)

  ```
  git clone https://github.com/ROCmSoftwarePlatform/Tensile.git
  cd Tensile
  sudo python setup.py install
  tensile your_custom_config.yaml your_benchmark_path
  ```

