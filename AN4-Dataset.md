The main branch uses the AN4 dataset which is roughly 50 minutes of training data. In contrast in Baidus' DeepSpeech2 paper, they used roughly 8000 hours of training data. The dataset provides a good sample to achieve deterministic results to scale up with larger datasets.

The input data is spectrogram information that is transformed using [Soumith's audio library](https://github.com/soumith/lua---audio). We use a window size and stride to modify the overlap of the spectrogram. The window size and stride in the project were chosen based on observations and testing however are subject to change. 

The training dataset and validation dataset both follow the same pattern. Required from the dataset is the truth labels, the truth transcription and the audio spectrogram data to feed into the network. Since the prediction are from the English alphabet the truth labels are between 0 to 27 where 0 is a [CTC Blank](https://github.com/baidu-research/warp-ctc/blob/master/torch_binding/TUTORIAL.md) and 27 is a space character. The truth transcription is used for evaluation or validation. An example is below.

```lua
audio input: 128 x 500 Tensor -- the audio data (frequency x time)
truth text: 'deep speech is cool' -- The truth text used in evaluations/validation
truth label: {4,5,5,16,27,19,16,5,5,3,8,27,9,19,27,3,15,15,12} -- The label used in training
```

To allow online loading, the project uses [LMDB](https://en.wikipedia.org/wiki/Lightning_Memory-Mapped_Database). This allows the training data to be quickly accessed in parallel for multi-gpu support as well as for large datasets bigger than memory size. Information how to add custom datasets using LMDB can be read [here](https://github.com/SeanNaren/CTCSpeechRecognition/wiki/Adding-Custom-Datasets).