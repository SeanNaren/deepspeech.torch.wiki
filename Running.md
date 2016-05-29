### Training

Once setup is complete, You can now start training using [AN4CTCTrain.lua](https://github.com/SeanNaren/CTCSpeechRecognition/wiki/AN4CTCTrain).

```
cd CTCSpeechRecognition
th AN4CTCTrain.lua
```

The scripts contain default values that can be modified if so chosen. Once the model has been fully trained you will find it in the specified folder (default is models). 

### Evaluation

To run evaluation, either pass in the file path of the network such as below:

```
th AN4CTCTest.lua /file/path/to/model.t7
```

or specify the file path of the model in the [AN4CTCTest.lua](https://github.com/SeanNaren/CTCSpeechRecognition/wiki/AN4CTCTest) script.

Both scripts contain configurable settings found at [AN4CTCTrain](https://github.com/SeanNaren/CTCSpeechRecognition/wiki/AN4CTCTrain) and [AN4CTCTest](https://github.com/SeanNaren/CTCSpeechRecognition/wiki/AN4CTCTest).


