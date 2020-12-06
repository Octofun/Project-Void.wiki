 this is how training is done


* cd src ; ./compile.sh

*  ./denoise_training signal.raw noise.raw count > training.f32

   (note the matrix size and replace 500000 87 below)

*  cd training ; ./bin2hdf5.py ../src/training.f32 500000 87 training.h5

*  ./rnn_train.py

* ./dump_rnn.py weights.hdf5 ../src/rnn_data.c ../src/rnn_data.h<br>


While cloning on Windows devices and executing the script in wsl, you might <br>
/bin/bash^M: bad interpreter: No such file or directory<br>
open the file in vim and run  the following cmd<br>
:set ff=unix<br>


training would need a GPU which supports CUDA<br>
please try on Linux devices <br>

Do not try on WSL<br>
`2020-12-06 17:08:34.297745: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcudart.so.10.1'; dlerror: libcudart.so.10.1: cannot open shared object file: No such file or directory`
`2020-12-06 17:08:34.297836: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.`
`Build model...`
`2020-12-06 17:08:36.079906: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcuda.so.1'; dlerror: libcuda.so.1: cannot open shared object file: No such file or directory`
`2020-12-06 17:08:36.080013: W tensorflow/stream_executor/cuda/cuda_driver.cc:312] failed call to cuInit: UNKNOWN ERROR (303)`
`2020-12-06 17:08:36.089110: I tensorflow/stream_executor/cuda/cuda_diagnostics.cc:156] kernel driver does not appear to be running on this host (OmJelo): /proc/driver/nvidia/version does not exist`
`2020-12-06 17:08:36.108807: I tensorflow/core/platform/profile_utils/cpu_utils.cc:104] CPU Frequency: 2494335000 Hz`
`2020-12-06 17:08:36.109656: I tensorflow/compiler/xla/service/service.cc:168] XLA service 0x48f6be0 initialized for platform Host (this does not guarantee that XLA will be used). Devices:`
`2020-12-06 17:08:36.109759: I tensorflow/compiler/xla/service/service.cc:176]   StreamExecutor device (0): Host, Default Version`
`Loading data...`
`done.`
`0  sequences`
`0 train sequences. x shape = (0, 2000, 42) y shape =  (0, 2000, 22)`
`Train...`
`Traceback (most recent call last):`
  `File "./rnn_train.py", line 110, in <module>`
    `model.fit(x_train, [y_train, vad_train],`
  `File "/home/omjelo/.local/lib/python3.8/site-packages/tensorflow/python/keras/engine/training.py", line 108, in _method_wrapper`
    `return method(self, *args, **kwargs)`
  `File "/home/omjelo/.local/lib/python3.8/site-packages/tensorflow/python/keras/engine/training.py", line 1039, in fit`
    `data_adapter.train_validation_split(`
  `File "/home/omjelo/.local/lib/python3.8/site-packages/tensorflow/python/keras/engine/data_adapter.py", line 1392, in train_validation_split`
    `raise ValueError(`
`ValueError: Training data contains 0 samples, which is not sufficient to split it into a validation and training set as specified by `validation_split=0.1`. Either provide more data, or a different value for the `validation_split` argument.`


okay, now the samples were orchestrated. These two datasets were used
* [Microsoft Scalable Noisy Speech Dataset (MS-SNSD)](https://github.com/microsoft/MS-SNSD)<br>
* [Xiph own dataset](https://media.xiph.org/rnnoise/rnnoise_contributions.tar.gz)<br>
This kinda didn't reflect the real-world usage. We have to generate our own dataset(Drastic measure) or find a suitable dataset

