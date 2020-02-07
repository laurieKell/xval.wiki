![](commons.png)  ![](fao.png)
# Conditioning Operating Models

The tuna Regional Fisheries Management Organisations (tRFMOs) are increasingly using Management Strategy Evaluation (MSE) to develop robust management advice. This requires the conditioning of Operating Models (OMs) that simulate resource dynamics and monitoring data in order to test the strategies used to set management regulations. This is done by simulating candidate Management Procedures (MPs) as feedback controllers and then choosing the MP that best meets management objectives. Where an MP is the combination of pre-defined data, together with an algorithm to which such data are input to provide a value for a control measure such as a Total Allowable Catch (TAC). Once the OMs and management objectives have been chosen then the "best" MP is an emergent property, the task is to find it. Therefore the procedures for proposing, validating, accepting and weighting OM scenarios is fundamental to the MSE process. 

There are many alternative ways to condition OMs which are used to represent the resource dynamics. One way is to use a stock assessment, this implies that the assessment is able to describe nature almost perfectly, however, if this is true why bother with MSE? Therefore, in this project we review current practice adopted when conditioning OMs in the tRFMOs, we then look at objective ways to chose and validate OM scenarios, and provide a worked example based on North Atlantic albacore. 
 
## [Review](Review)

The range of OM’s examined across tRFMOs were primarily based on the assessment models. In some cases these were developed for peculiarities of the species (IO SKJ/AO BFT), and may have explicit spatial structure. Issues of eliminating unrealistic scenarios need to be standardized, and should be clearly documented so one tRFMO can learn from another. Getting agreement on the scenarios examined should be discussed from the onset. In addition, robustness trials should be agreed on from the onset. Grid based OM’s dealing with structural uncertainty has primarily been the basis of most development work so far, though more processes dealing with sampling and time series approaches that account for non-stationarity of ecological processes should be examined in most cases. Data weighting and issues of which models are more plausible is an area for further work, as some management bodies (IWC) maybe a lot further along than others. Spatial issues in OM and multi-stock structures are additional areas where further work can be undertaken, and observation error models accounting for sampling biases are important to consider. The current approach using the assessment models as the basis for OM design is a good starting point, though further processes (observation error and time series processes) should be added as additional processes that should be accounted for in OM designs. 

## [Optimal Grid](Grid) Design in Operating Models: Work Smarter, Not Harder.

MSE's often use assessment models with complex structural uncertainty designs examining multi-way interactions. The paper examines different approaches to evaluate multi-way interactions and optimize grid design to capture the uncertainty in the system being modeled. The objective is not to make a perfect assessment model, but rather to capture the true dynamics of the system that encapsulates the underlying uncertainty so a reference set along with a robustness set of models could be examined to optimize a control rule that could be empirical or model based in nature.

## [Cross-validation I:](CaseStudy) Validation of Stock Assessment Models and Operating Models Conditioned on Stock Assessment Datasets

The provision of fisheries management advice requires fitting a model to data to assess stock status, predicting  the response of the stock to management, and checking that predictions are consistent with reality. The accuracy and precision of predictions depend on the quality of the model, the information in the data and the prediction horizon (i.e. how far ahead we wish to predict). Often small tweaks to the input data or assumptions, however, can result in substantial differences to advice (Collete, 2017). 

For models to be valid they must satisfy four prerequisites (Hodge, et al., 1992), the situation must be observable and measurable, exhibit constancy of structure in time, exhibit constancy across variations in conditions not specified in the model and it must be possible to collect ample data. Validation therefore examines if a model should be modified or extended, and is complementary to model selection and hypothesis testing. Model selection searches for the most suitable model within a family, whilst hypothesis testing examines if the model structure can be reduced. 

The aim of this study therefore is to develop a validation procedures for stock assessment model and scenarios that comprise alternative model structures and datasets. We do this for case studies based on tropical tuna for contrasting assessment methods, i.e. SS, SS-ASPM, Jabba-select and Jabba. Four different procedures were ran i.e.

  + Retrospective analysis for model outputs
  + Hindcast for observations, peeling back 1 year at a time for all time series
  + Hindcast for observations peeling back a single index at a time
  + Jackknife to estimate bias and prediction residuals

Retrospective analysis is in general use and is therefore a good introduction to hindcasting. We then show the benefits of model free hindcasting, which allows the identification of alternative model structures and data conflicts, whilst the jackknife helps to identify over fitting and bias.

The main diagnostics are runs tests for model and prediction residuals and the Mean Absolute Scaled Error (MASE) . If MASE >1 then a random walk is a better predictor than the model, while if the model residuals pass the runs test but the prediction residuals fail then the model is over fitted.

Collette, B. B. (2017). Bluefin tuna science remains vague. Science.

James S. Hodges and James A. Dewar. 1992. Is it you or your model talking? A framework for Model Validation. (1992).
 
## [Cross-validation II:](Simulation) Simulation

The paper aims at evaluating performance by Xval approaches (e.g. JK and HC) for selecting stock assessment models with different data and complexity through simulation. The rationale is that these approaches can be used for situations where  standard model selection criteria cannot be applied. Age-structured models conditioned on XXXX data were used for generating simulation data to fit several stock assessment models such as surplus production models, delay-difference models, statistical catch-at-age models (and stock synthesis models). The models were then compared by Jack-knifed or hindcasted metrics against observed abundance indices, mean weight of catch etc. Simulation results showed that the Xval approaches work well for enhancing contrast in fitting and predictability among stock assessment models. Results can be used for conditioning and screening of operating models used in the management strategy evaluation.

## [Observation Error Model Conditioning](albn) 

