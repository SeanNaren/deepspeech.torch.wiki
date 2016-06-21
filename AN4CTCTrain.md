This class is the main script that handles the training of the network using the AN4 database. A number of parameters have been configured for the Network class in line with the AN4 database as described below.

```lua
local networkParams = {
    loadModel = false, -- Since this is training, we do not want to load the model
    saveModel = true, 
    modelName = 'DeepSpeechModel',
    backend = 'cudnn', -- switch to rnn to use CPU
    nGPU = 1, -- Number of GPUs, set -1 to use CPU
    trainingSetLMDBPath = './prepare_an4/train/', -- Path to the training LMDB set
    validationSetLMDBPath = './prepare_an4/test/', -- Path to the test LMDB set
    logsTrainPath = './logs/TrainingLoss/', -- Where we store the logs of training
    logsValidationPath = './logs/ValidationScores/', -- Where we store the validation scores of training
    modelTrainingPath = './models/', -- Where our models will be stored
    fileName = 'CTCNetwork.t7',
    dictionaryPath = './dictionary',
    batchSize = 20, -- Batch sizes suitable for AN4
    validationBatchSize = 1,
    validationIterations = 20,
    saveModelInTraining = false,
    saveModelIterations = 50
}
```