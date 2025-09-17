These figure are produced for the final epoch when intermediate_figures is set to False, and for all epochs when it is set to True.  

The main LiCSAlert figure shows the recovered ICs (left column), and their cumulative use through time (line graphs).  Lines of best fit are learned in the baseline stage, and these are extrapolated through the monitoring stage.  When the cumulative use of an IC varies from the line of best fit (i.e. expected behaviour), it is flagged in warmer colours, which indicates that it is being used unusually.  

The residual of fitting each incremental interferogram is also plotted, with this increasing if the ICs cannot be used to fit the signals (i.e. strong and novel atmopshere, or new deformation).  

In this case, the deformation signals changes in rate (accelerations and decelerations), which are flagged with warm colours.  

<img  alt="LiCSAlert_figure_on_20210819" src="https://github.com/user-attachments/assets/d71f7e4f-ab52-4077-96ba-2260c753c444" />


