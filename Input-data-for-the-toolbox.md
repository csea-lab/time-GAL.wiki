# Guide to Formating Data into the Time-GAL Toolbox

## Prepare Your Data

Input data for the toolbox must be a 3-dimensional matrix containing the neural response for all channels, time, and trials. This must be the format always fed to the toolbox to properly compute GAL decoding. This matrix shape must be for the condition A and also for the condition B, independently for each condition to compare. In other words, the toolbox needs 2 matrices channel, time, trials.

Also, the toolbox needs to know from all the trials contained in these matrices, which one belongs to each subject. Thus, one vector must be provided for each condition indicating the number of the subject in each position of the third dimension of the matrices.


## Use the groupCondition() function

If you have EEGlab shape mat files or your data similar to our examples with channel,time,trials format, you may use the groupCondition() function 

    ```

    [conditionA, listA] = groupCondition(path, condition)
    [conditionA, listA] = groupCondition(path, condition)

    ```

## Why all in single matrices?

The time-GAL toolbox needs to perform multi-variate analysis and it needs all data loaded in the RAM anytime. This ensures that all calculations can be done in time, and does not require to load data every time. This feature allows the decoder to work at the single-trial level and in a leave-one-out cross validation (LOOCV) fashion to ensure the usage of all the neural information.

## RAM issues?

Since the toolbox needs to allocate all the information to analysis in the computer's RAM space, it can run out in low-resources units or when struggling with huge amounts of trials or subjects. Regarding this issue, two options are possible:
1) Reduce the quantity of time points, i.e. down-sampling the data. This reduction results in smaller data matrices for conditions A and B, thus allowing the toolbox to require less RAM and also speeding up the computations.
In this regard, the function groupCondition() have the parameter "Downsample" to reduce the frequency sampling (Fs) of input data.
2) Sometimes, researchers are not interest in exploring all the time window length. Thus, time-GAL toolbox can be used in shorter time windows computing each time the decoding processes. For example, in a cognitive task where there are more than one trigger and paradigm step, splitting data and time-GAL analysis can be useful both in computational resources and research purposes.

## (!) Unbalanced data

The time-GAL toolbox relies on linear discriminant analysis (LDA) classifier models. Usually, classifier model algorithms are highly sensitive to the unbalance of data in terms of number of observations. If one of the conditions presents significantly more trials than the other, the classifier may bias by learning the unbalance itself and not the neural patterns underling the true differences between conditions. As result, the decoding rates will be overestimated showing fictitious high accuracy levels. 