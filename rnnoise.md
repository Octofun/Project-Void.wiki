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
please try on a Linux devices<br>


okay, now the samples were orchestrated. These two datasets were used
* [Microsoft Scalable Noisy Speech Dataset (MS-SNSD)](https://github.com/microsoft/MS-SNSD)<br>
* [Xiph own dataset](https://media.xiph.org/rnnoise/rnnoise_contributions.tar.gz)<br>
This kinda didn't reflect the real-world usage. We have to generate our own dataset(Drastic measure) or find a suitable dataset

