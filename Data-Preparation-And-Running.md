## AN4 Audio Database

[AN4](http://www.speech.cs.cmu.edu/databases/an4/) is a small audio dataset that is used as an example to show how a dataset can be implemented.

The main branch uses the AN4 dataset which is roughly 50 minutes of training data. In contrast in Baidus' DeepSpeech2 paper, they used roughly 8000 hours of training data. The dataset provides a good sample to achieve deterministic results to scale up with larger datasets.

The input data is spectrogram information that is transformed using [Soumith's audio library](https://github.com/soumith/lua---audio) which can accept multiple audio formats. We use a window size and stride to modify the overlap of the spectrogram. The window size and stride in the project were chosen based on observations and testing however are subject to change. 

The training dataset and validation dataset both follow the same pattern. Required from the dataset is the truth labels, the truth transcription and the audio spectrogram data to feed into the network. Since the prediction are from the English alphabet the truth labels are between 0 to 27 where 0 is a [CTC Blank](https://github.com/baidu-research/warp-ctc/blob/master/torch_binding/TUTORIAL.md) and 27 is a space character. The truth transcription is used for evaluation or validation. An example is below.

```lua
audio input: 128 x 500 Tensor -- the audio data (frequency x time)
truth text: 'deep speech is cool' -- The truth text used in evaluations/validation
truth label: {4,5,5,16,27,19,16,5,5,3,8,27,9,19,3,15,12} -- The label used in training
```

To allow online loading, the project uses [LMDB](https://en.wikipedia.org/wiki/Lightning_Memory-Mapped_Database). This allows the training data to be quickly accessed in parallel for multi-gpu support as well as for large datasets bigger than memory size.

### AN4 Setup

We assume you will be using 16khz and a window size of 0.02s and stride of 0.01s for the spectrograms. This can be configured and is shown below.

```
cd prepare_datasets
wget http://www.speech.cs.cmu.edu/databases/an4/an4_sphere.tar.gz # download the dataset
tar -xzvf an4_sphere.tar.gz
th FormatAN4.lua -rootPath an4 -newPath an4_dataset # puts an4 into the correct format under folder 'dataset'
cd ..
th MakeLMDB.lua -rootPath prepare_datasets/an4_dataset -lmdbPath prepare_datasets/an4_lmdb -windowSize 0.02 -stride 0.01 -sampleRate 16000
```

To run use the following command (based on the above paths):

```
th Train.lua
```
## LibriSpeech Setup

We assume you will be using 16khz and a window size of 0.02s and stride of 0.01s for the spectrograms. This can be configured and is shown below.

There are multiple tar files of data available. Get all the tar files you require from [here](http://www.openslr.org/12/). In our example we only use dev-clean and test-clean. You can download as many as you want and add them to the train and test folders as described below for our train and test folders.

```
cd prepare_datasets
wget http://www.openslr.org/resources/12/dev-clean.tar.gz # download the dataset
wget http://www.openslr.org/resources/12/test-clean.tar.gz
tar -xzvf dev-clean.tar.gz
tar -xzvf test-clean.tar.gz
mkdir LibriSpeech
cd LibriSpeech
mkdir train
mkdir test
mv dev-clean train/
mv test-clean test/
cd ..
th FormatLibriSpeech.lua -rootPath LibriSpeech -newPath libri_dataset -threads 8
cd ..
th MakeLMDB.lua -rootPath prepare_datasets/libri_dataset -lmdbPath prepare_datasets/libri_lmdb -windowSize 0.02 -stride 0.01 -sampleRate 16000 -processes $(nproc) -audioExtension flac
```

You can configure the number of concurrent processes and threads as above.

**Warning** the `-move` flag will move the audio files to the correct place if you don't want to copy when we format the dataset. The default will copy.

### Running

To execute (based on the parameters above, you may need to change it for your run paths, GPUs etc) on LibriSpeech, there are two commands, one for a lightweight model which is easier to train, and one for a pure DeepSpeech model:

**Lightweight**
```
th Train.lua -hiddenSize 600 -LSTM -nbOfHiddenLayers 5 -epochSave -learningRateAnnealing 1.1 -trainingSetLMDBPath prepare_datasets/libri_lmdb/train/ -validationSetLMDBPath prepare_datasets/libri_lmdb/test/
```

**DeepSpeech**
```
th Train.lua -epochSave -learningRateAnnealing 1.1 -trainingSetLMDBPath prepare_datasets/libri_lmdb/train/ -validationSetLMDBPath prepare_datasets/libri_lmdb/test/
```

## Adding new dataset

Any dataset has to be formatted into a specific folder structure described below:

`<root><train/test><datasetname><filename.wav/filename.txt>`

An example would be:

`dataset/train/an4/fash.wav` and `dataset/train/an4/fash.txt` for the audio file and transcript file.

The transcript file has one line representing the transcript said in the audio file.

To format the data you can modify the FormatAN4.lua script to handle your own dataset.

Once this is done, use the MakeLMDB script like above to create the LMDB dataset. This can be now used in training.

## Predictions

Once a model is trained, you can use the `Predict.lua` script to make predictions on audio files like below:

```
th Predict.lua -modelPath /path/to/model.t7 -audioPath /path/to/audio.wav -dictionaryPath ./dictionary opt.nGPU 1
```

Note that:
* If you trained the model on the GPU, there is no CPU support available since this uses cuDNN.
* Make sure the sample rate of the audio is 16khz, or whatever you set this to. If you have changed values such as the spectrogram window size and stride, you must add them as parameters to the predict script. A sample way to change your sample rate on audio is:

```
sox input.wav output.wav -sample_rate 16000 -channels 1
```