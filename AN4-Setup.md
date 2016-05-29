#AN4 Audio Database

[AN4](http://www.speech.cs.cmu.edu/databases/an4/) is a small audio dataset that is used as an example to show how a dataset can be implemented.

##Setup

Scripts to install the AN4 dataset are located in the prepare_an4 directory found in the repository. The scripts convert the raw files into a [LMDB](https://en.wikipedia.org/wiki/Lightning_Memory-Mapped_Database) dataset with transcriptions/labels used in online training and data-loading.

### (Optional) Configuring audio window size and stride

For our spectrogram data, at this point if you wish to change the default window size and stride for the AN4 dataset this can be done in the generateLMDB.lua script before proceeding.

To prepare the dataset:

```
cd prepare_an4
chmod +x prepare.sh
./prepare.sh
```

You can now start training using [AN4CTCTrain](https://github.com/SeanNaren/CTCSpeechRecognition/wiki/AN4CTCTrain) then evaluation using [AN4CTCTest](https://github.com/SeanNaren/CTCSpeechRecognition/wiki/AN4CTCTest).
Implementation of the dataset and how to attach a new dataset is explained [here](https://github.com/SeanNaren/CTCSpeechRecognition/wiki/Dataset).