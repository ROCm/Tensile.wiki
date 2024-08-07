> This page is deprecated as of 2024-08-07. New documentation is being created to replace it.

Tensile can be installed via:

1. Download repo and don't install; install [[PyYAML dependency|Dependencies]] manually and call python scripts manually: 

  ```
  git clone https://github.com/ROCmSoftwarePlatform/Tensile.git
  cd Tensile
  ./Tensile/bin/Tensile your_custom_config.yaml your_output_dir
  ```

2. Install develop branch directly from repo using pip:

  ```
  pip install git+https://github.com/ROCmSoftwarePlatform/Tensile.git@develop
  tensile your_custom_config.yaml your_output_dir
  ```
