Tensile can be installed via:

1. Install directly from repo using pip:

  ```
  pip install git+https://github.com/RadeonOpenCompute/Tensile.git@develop
  tensile config.yaml benchmark_path
  ```


2. Download repo and install manually: 
(## OUT OF DATE )

  ```
  git clone https://github.com/RadeonOpenCompute/Tensile.git
  cd Tensile
  sudo python setup.py install
  tensile config.yaml benchmark_path
  ```

3. Download repo and don't install; install [[PyYAML dependency|Dependencies]] manually and call python scripts manually: 
((## OUT OF DATE ))

  ```
  git clone https://github.com/RadeonOpenCompute/Tensile.git
  python Tensile/Tensile/Tensile.py config.yaml benchmark_path
  ```

