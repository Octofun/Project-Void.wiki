 this is how training is done


* cd src ; ./compile.sh

*  ./denoise_training signal.raw noise.raw count > training.f32

   (note the matrix size and replace 500000 87 below)

*  cd training ; ./bin2hdf5.py ../src/training.f32 500000 87 training.h5

*  ./rnn_train.py

* ./dump_rnn.py weights.hdf5 ../src/rnn_data.c ../src/rnn_data.h

on the first command in wsl, remove the shebang operator<br>
on the second try<br>
it fails with this linking error<br>
`/usr/bin/ld: cannot find -lm`
`collect2: error: ld returned 1 exit status`
<br>
time to try out on gcloud
