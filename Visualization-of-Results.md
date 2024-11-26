# Guide to visualize results from time-GAL

## results data in structure

The output of the time-GAL toolbox consists of a MATLAB structure where all matrices and settings are saved. Visualization may diverse based on user needs. In general, all rsults roots on two matrices, the GAL and the correlation one. Later, connectivity plots, topography and temporal dynamics can be explored from them.
Here, we provide a single function easy to use to explore the main results by ploting results information.

## Displaying decoding results with the visualizationTimeGAL() function

The time-GAL() function represents the core of the toolbox and it computes all the decoding steps. The Processing steps are:

1) Calculation of the Generalization Across Location (GAL) matrices (Backward model).
2) Calcualtion of the Correlation matrices (Forward model).
3) Statistical analysis.
4) Combination of the time-GAL and topography across trial.

## Parameters

The timeGAL() function requires the data matrix of conditions A and B followed by the list of subjects ID order.

    ```
    [timeGALoutput] = timeGAL(conditionA, conditionB, listA, listB)
    ```

After this, several parameters can be added into the function input to modify the computation.

    ```
     'ParallelComputing' = true/false.
     'ParallelComputingCores' = number of workers/cores to create parpool.
     'Channels' = vector that indicates the computation of only certain channels
     'Time' = vector that indicates the temporal windows of analysis.
     'FileName' = file name where save output of the TimeGAL toolbox.
     'AlphaGAL' = threshold for statistical analysis of GAL matrices (default = 0.05), corrected by Bonferroni.
     'AlphaCorrelation' = threshold for statistical analysis of Correlation matrices (default = 0.01)

    ```

## Why Parallel Computing?

The time-GAL toolbox needs to perform a huge amount of multi-variate analysis, specifically training linear discriminant analysis (LDA) classifiers. This process needs a lot of time to compute. Therefore, the toolbox can take advantage of the parallel computing toolbox (built-in) to parallelize the CPU processing. 
However, user must be aware that parallelization of the process takes RAM, so it could end up slowing the machine or stopping MATLAB. Therefore, an appropriate number of cores should be established (parameter 'ParallelComputingCores'). 
Also, note that a valid parallel computing toolbox license is required for the use of this feature of the toolbox. Otherwise, the time-GAL toolbox can independently compute the decoding process, but showing slower latencies than using parallelization.

## Output

Once the time-GAL toolbox finish, the output of the function consists of a structure that contains all the important information divided in:

        GeneralizationMatrix.GAL = GAL matrices (subject by channel by channel).
        GeneralizationMatrix.Topography = Diagonal of GAL.
        GeneralizationMatrix.GALmask = Mask of statistical significant GAL.
        GeneralizationMatrix.GALmaskPos =  Mask of direct statisticallly significant GAL.
        GeneralizationMatrix.GALmaskNeg = Mask of inverse statistically significant GAL.
        
        CorrelationMatrix.CorrelationR = Pearson's correlation (channel by time).
        CorrelationMatrix.CorrelationP = P-value of correlation (channel by time).
        CorrelationMatrix.CorrelationMask = Mask of statistically significant correlations.
        
        TimeGAL.TimeGAL = Time-GAL decoding (channel by channel by time).
        TimeGAL.TimeTopography = Topography across time (channel by time).
        
        Parameters.alphaGAL
        Parameters.alphaCorrelation
        Parameters.Parallel 
        Parameters.ParallelCores
        Parameters.Channels
        Parameters.Time
        Parameters.FileName
        Parameters.ListOfSubjects = List of which subjects where included.
        Parameters.InputAverage = [{mean(condition1,3)},{mean(condition2,3)}],


This data allows to visualize all the results and explore the decoding matrices. Importantly, GeneralizationMatrix saves the GAL results, i.e. the decoding computations that took most of the time.

## (!) Saving data

The time-GAL toolbox takes a long time (from minutes to hours depending on length of time domain, number of trials, and number of subjects). Therefore, it is important to save the toolbox output in order to avoid losing the information. To this end, the parameter 'FileName' allows the user to add a name for a file to be saved the timeGALoutput at the end of the function. Its usage is highly recomended to avoid repeating heavily computational efforts.